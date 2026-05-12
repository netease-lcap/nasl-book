# 权限管理与资源相关逻辑

> 本文档为 KE04-example-permission--auth-and-rbac.md 的拆分，包含权限表格、权限资源、LcapGetUserResources（鉴权等）Logic 示例。

## 权限管理逻辑

#### 加载权限管理表格视图数据 LcapLoadPermissionManagementTableView

> **服务端逻辑**：查询功能权限列表；Permission LEFT_JOIN RolePerMapping LEFT_JOIN Role 后**按权限 name 分组**（`ListGroupBy(..., item => item.lcapPermission.name)`），再分页并组装为匿名结构 `{ permission, roleList }`。取角色列表时用 `MapGet(perAndRoleMap, item.lcapPermission.name)`。

<attention-block>
- **分组 key 必须用权限 name，禁止用 id**：用 id 分组/查找时，若 id 为空或类型不一致会导致 MapGet 取不到、表格「权限角色」列或操作列异常。
- **禁止链式调用**：不可在 `ListTransform`、`MapGet` 等返回值上再调用 `.filter()`、`.map()` 等（运行时报「不支持连续调用」）。取角色列表直接写 `nasl.util.ListTransform(nasl.util.MapGet(perAndRoleMap, item.lcapPermission.name), item1 => item1.lcapRole)`；按 name 分组且分页条件一致时 MapGet 必有 key，无需兜底或过滤。
- **空结果（else 分支）**：当 `!nasl.util.HasValue(search)` 时，**必须与下方示例完全一致**，写 `result = nasl.util.CreateListPage([{ permission: new app.dataSources.defaultDS.entities.LcapPermission(), roleList: [new app.dataSources.defaultDS.entities.LcapRole()] }], 0);`。禁止写 `nasl.util.NewList<...>([])` 或仅 `CreateListPage([], 0)`。
</attention-block>

<file path="app.logics.LcapLoadPermissionManagementTableView.ts">
$Logic({
    title: '查询权限列表',
    description: '查询功能权限列表',
    directory: 'permission_center(权限中心)',
    returnDescription: '分页权限列表，每条包含权限实体及其关联的角色列表',
})
export function LcapLoadPermissionManagementTableView(
    /** 查询过滤条件（支持权限名称模糊查询） */
    filter: app.dataSources.defaultDS.entities.LcapPermission,
    /** 当前页码 */
    page: Integer,
    /** 每页条数 */
    size: Integer,
): {
    /** 权限列表，每条包含权限信息及关联角色列表 */
    list: List<{
        /** 权限基本信息 */
        permission: app.dataSources.defaultDS.entities.LcapPermission;
        /** 该权限关联的角色列表 */
        roleList: List<app.dataSources.defaultDS.entities.LcapRole>;
    }>;
    /** 符合条件的总记录数 */
    total: Integer;
} {
    let search: List<{ lcapPermission: app.dataSources.defaultDS.entities.LcapPermission, lcapRolePerMapping: app.dataSources.defaultDS.entities.LcapRolePerMapping, lcapRole: app.dataSources.defaultDS.entities.LcapRole }>;
    let perAndRoleMap: Map<String, List<{ lcapPermission: app.dataSources.defaultDS.entities.LcapPermission, lcapRolePerMapping: app.dataSources.defaultDS.entities.LcapRolePerMapping, lcapRole: app.dataSources.defaultDS.entities.LcapRole }>>;
    let permissionList: { list: List<{ lcapPermission: app.dataSources.defaultDS.entities.LcapPermission }>, total: Integer };
    let result;
    search = FROM(app.dataSources.defaultDS.entities.LcapPermissionEntity, LcapPermission => $()
    .LEFT_JOIN(app.dataSources.defaultDS.entities.LcapRolePerMappingEntity, LcapRolePerMapping => ON(LcapPermission.id == LcapRolePerMapping.permissionId)
    .LEFT_JOIN(app.dataSources.defaultDS.entities.LcapRoleEntity, LcapRole => ON(LcapRolePerMapping.roleId == LcapRole.id)
    .WHERE(LIKE(LcapPermission.name, filter.name))
    .SELECT({
        lcapPermission: LcapPermission,
        lcapRolePerMapping: LcapRolePerMapping,
        lcapRole: LcapRole,
    }))));
    if (nasl.util.HasValue(search)) {
        perAndRoleMap = nasl.util.ListGroupBy(search, (item: { lcapPermission: app.dataSources.defaultDS.entities.LcapPermission, lcapRolePerMapping: app.dataSources.defaultDS.entities.LcapRolePerMapping, lcapRole: app.dataSources.defaultDS.entities.LcapRole }) => item.lcapPermission.name);
        permissionList = PAGINATE(FROM(app.dataSources.defaultDS.entities.LcapPermissionEntity, LcapPermission => $()
        .WHERE(LIKE(LcapPermission.name, filter.name))
        .SELECT({
            lcapPermission: LcapPermission,
        })), page, size)
;
        result = nasl.util.CreateListPage(nasl.util.ListTransform(permissionList.list, (item: { lcapPermission: app.dataSources.defaultDS.entities.LcapPermission }) => ({ permission: item.lcapPermission, roleList: nasl.util.ListTransform(nasl.util.MapGet(perAndRoleMap, item.lcapPermission.name), (item1: { lcapPermission: app.dataSources.defaultDS.entities.LcapPermission, lcapRolePerMapping: app.dataSources.defaultDS.entities.LcapRolePerMapping, lcapRole: app.dataSources.defaultDS.entities.LcapRole }) => item1.lcapRole) })), permissionList.total);
    } else {
        result = nasl.util.CreateListPage([{ permission: new app.dataSources.defaultDS.entities.LcapPermission(), roleList: [new app.dataSources.defaultDS.entities.LcapRole()] }], 0);
    }
    return result;
}
</file>

#### 获取权限名称列表 LcapGetPermissionNameList

<file path="app.logics.LcapGetPermissionNameList.ts">
$Logic({
    title: '获取所有权限名称',
    description: '获取去重后的权限名列表，用于新增/编辑时的重复校验',
    directory: 'permission_center(权限中心)',
    returnDescription: '去重后的权限名称列表（小写），编辑场景时包含当前权限名原值',
})
export function LcapGetPermissionNameList(
    /** 编辑场景时传入当前权限名，用于将原值加入结果以通过唯一性校验 */
    permissionName: String,
): List<String> {
    let search: List<{ lcapPermission: app.dataSources.defaultDS.entities.LcapPermission }>;
    let result;
    search = FROM(app.dataSources.defaultDS.entities.LcapPermissionEntity, LcapPermission => $()
    .SELECT({
        lcapPermission: LcapPermission,
    }));
    if (nasl.util.HasValue(search)) {
        result = nasl.util.ListTransform(search, (item: { lcapPermission: app.dataSources.defaultDS.entities.LcapPermission }) => item.lcapPermission.name);
    } else {
        result = nasl.util.New<List<String>>();
    }
    result = nasl.util.ListTransform(result, (item: String) => nasl.util.ToLower(item));
    if (nasl.util.HasValue(permissionName)) {
        if (nasl.util.Contains(result, nasl.util.ToLower(permissionName))) {
            nasl.util.Add(result, permissionName);
        } else {
        }
    } else {
    }
    nasl.util.ListDistinct(result);
    return result;
}
</file>

#### 获取未关联的权限资源列表 LcapGetPermissionResourseNotRelated

> **服务端逻辑**：获取权限未关联的资源；先调用 LcapGetPermissionResourceRelated 得到当前权限已关联 ID，再查资源表排除后返回，text 为「描述（名称）」。
>
> **关键语义（必须保持）**：当 `permissionId = null` 时，`LcapGetPermissionResourceRelated(null)` 返回空列表，因此本逻辑返回全部资源（不是“全局未关联资源”）。

<file path="app.logics.LcapGetPermissionResourseNotRelated.ts">
$Logic({
    title: '获取未关联资源',
    description: '获取权限未关联的资源',
    directory: 'permission_center(权限中心)',
    returnDescription: '未与指定权限关联的资源选项列表，每项包含显示文本（描述+名称）和资源 ID',
})
export function LcapGetPermissionResourseNotRelated(
    /** 权限主键 ID；传 null 时不排除任何资源，返回全部资源 */
    permissionId: Integer,
): List<app.structures.LcapPermissionAndResource> {
    let relatedResourceId: List<Integer>;
    let notRelatedResource: List<{ lcapResource: { id: Integer, name: String, description: String } }>;
    let relatedResource: List<app.structures.LcapPermissionAndResource>;
    let result;
    relatedResource = app.logics.LcapGetPermissionResourceRelated(permissionId);
    if (nasl.util.HasValue(relatedResource)) {
        relatedResourceId = nasl.util.ListTransform(relatedResource, (item: app.structures.LcapPermissionAndResource) => item.value);
    } else {
        relatedResourceId = nasl.util.New<List<Integer>>();
    }
    notRelatedResource = FROM(app.dataSources.defaultDS.entities.LcapResourceEntity, LcapResource => $()
    .WHERE(!(IN(LcapResource.id, relatedResourceId)))
    .SELECT({
        lcapResource: {
            id: LcapResource.id,
            name: LcapResource.name,
            description: LcapResource.description,
        },
    }));
    result = nasl.util.ListTransform(notRelatedResource, (item: { lcapResource: { id: Integer, name: String, description: String } }) => new app.structures.LcapPermissionAndResource({ text: `${item.lcapResource.description}（${item.lcapResource.name}）`, value: item.lcapResource.id }));
    return result;
}
</file>

#### 获取权限已关联资源列表 LcapGetPermissionResourceRelated

<file path="app.logics.LcapGetPermissionResourceRelated.ts">
$Logic({
    title: '获取已关联资源',
    description: '获取权限关联的资源',
    directory: 'permission_center(权限中心)',
    returnDescription: '已与指定权限关联的资源选项列表，每项包含显示文本（描述+名称）和资源 ID',
})
export function LcapGetPermissionResourceRelated(
    /** 权限主键 ID */
    permissionId: Integer,
): List<app.structures.LcapPermissionAndResource> {
    let search: List<{ lcapPerResMapping: app.dataSources.defaultDS.entities.LcapPerResMapping, lcapResource: app.dataSources.defaultDS.entities.LcapResource }>;
    let result: List<app.structures.LcapPermissionAndResource>;
    if (nasl.util.HasValue(permissionId)) {
        search = FROM(app.dataSources.defaultDS.entities.LcapPerResMappingEntity, LcapPerResMapping => $()
        .LEFT_JOIN(app.dataSources.defaultDS.entities.LcapResourceEntity, LcapResource => ON(LcapPerResMapping.resourceId == LcapResource.id)
        .WHERE(LcapPerResMapping.permissionId == permissionId)
        .SELECT({
            lcapPerResMapping: LcapPerResMapping,
            lcapResource: LcapResource,
        })));
        result = nasl.util.ListTransform(search, (item: { lcapPerResMapping: app.dataSources.defaultDS.entities.LcapPerResMapping, lcapResource: app.dataSources.defaultDS.entities.LcapResource }) => new app.structures.LcapPermissionAndResource({ text: `${item.lcapResource.description}（${item.lcapResource.name}）`, value: item.lcapResource.id }));
    } else {
        result = nasl.util.New<List<app.structures.LcapPermissionAndResource>>();
    }
    return result;
}
</file>

#### 根据权限ID获取权限资源映射列表 LcapGetPerResMappingByPermissionId

<file path="app.logics.LcapGetPerResMappingByPermissionId.ts">
$Logic({
    title: '查询关联表资源',
    description: '根据权限ID查询已添加的关联表资源',
    directory: 'permission_center(权限中心)',
    returnDescription: '与指定权限关联的权限资源映射记录列表',
})
export function LcapGetPerResMappingByPermissionId(
    /** 权限主键 ID */
    permissionId: Integer,
): List<{ lcapPerResMapping: app.dataSources.defaultDS.entities.LcapPerResMapping }> {
    let result;
    result = FROM(app.dataSources.defaultDS.entities.LcapPerResMappingEntity, LcapPerResMapping => $()
    .WHERE(LcapPerResMapping.permissionId == permissionId)
    .SELECT({
        lcapPerResMapping: LcapPerResMapping,
    }));
    return result;
}
</file>

### 权限资源逻辑

#### 获取用户资源 LcapGetUserResources

> **服务端逻辑**：演示四表联查获取用户权限资源

<file path="app.logics.LcapGetUserResources.ts">
$Logic({
    title: '获取用户资源',
    description: '获取用户资源 - 四表联查',
    directory: 'permission_center(权限中心)',
    returnDescription: '用户通过角色-权限-资源四表联查得到的去重资源列表',
})
export function LcapGetUserResources(
    /** 用户唯一标识 */
    userId: String,
): List<app.structures.LcapGetResourceResult> {
    let search: List<{
        lcapUserRoleMapping: app.dataSources.defaultDS.entities.LcapUserRoleMapping,
        lcapRolePerMapping: app.dataSources.defaultDS.entities.LcapRolePerMapping,
        lcapPerResMapping: app.dataSources.defaultDS.entities.LcapPerResMapping,
        lcapResource: app.dataSources.defaultDS.entities.LcapResource
    }>;
    let result: List<app.structures.LcapGetResourceResult>;

    if (nasl.util.HasValue(userId)) {
        // 用户 → 角色 → 权限 → 资源 四表联查
        search = FROM(app.dataSources.defaultDS.entities.LcapUserRoleMappingEntity, LcapUserRoleMapping => $()
            .INNER_JOIN(app.dataSources.defaultDS.entities.LcapRolePerMappingEntity, LcapRolePerMapping =>
                ON(LcapUserRoleMapping.roleId == LcapRolePerMapping.roleId)
            .INNER_JOIN(app.dataSources.defaultDS.entities.LcapPerResMappingEntity, LcapPerResMapping =>
                ON(LcapRolePerMapping.permissionId == LcapPerResMapping.permissionId)
            .INNER_JOIN(app.dataSources.defaultDS.entities.LcapResourceEntity, LcapResource =>
                ON(LcapPerResMapping.resourceId == LcapResource.id)
            .WHERE(LcapUserRoleMapping.userId == userId)
            .SELECT({
                lcapUserRoleMapping: LcapUserRoleMapping,
                lcapRolePerMapping: LcapRolePerMapping,
                lcapPerResMapping: LcapPerResMapping,
                lcapResource: LcapResource
            })))));

        result = nasl.util.ListTransform(search, (item) =>
            new app.structures.LcapGetResourceResult({
                resourceValue: item.lcapResource.name,
                resourceType: item.lcapResource.type
            })
        );
        // 去重
        result = nasl.util.ListDistinctBy(result, [(item) => item.resourceValue]);
    } else {
        result = nasl.util.New<List<app.structures.LcapGetResourceResult>>();
    }
    return result;
}
</file>
