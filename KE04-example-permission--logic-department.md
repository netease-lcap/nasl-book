# 部门管理相关逻辑

> 本文档为 KE04-example-permission--auth-and-rbac.md 的拆分，包含部门 CRUD、成员、主管等 Logic 示例。多处调用：LcapGetDeptList（树、选择器、LcapCreateNormalUser 等）、LcapGetDept（编辑级联、删除后重选等）。

## 部门管理逻辑

#### 获取部门列表 LcapGetDeptList

<file path="app.logics.LcapGetDeptList.ts">
$Logic({
    title: '获取部门列表',
    description: '获取所有部门列表',
    directory: 'permission_center(权限中心)',
    returnDescription: '按创建时间升序排列的全量部门列表',
})
export function LcapGetDeptList(): List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }> {
    let result;
    result = FROM(app.dataSources.defaultDS.entities.LcapDepartmentEntity, LcapDepartment => $()
        .SELECT({ lcapDepartment: LcapDepartment })
        .ORDER_BY((resultItem) => [[LcapDepartment.createdTime, 'ASC'], [LcapDepartment.id, 'ASC']]));
    return result;
}
</file>

#### 获取部门表格视图数据 LcapGetDepartmentTableView

> **服务端逻辑**：部门管理页若采用表格（非树形）展示时使用；分页、排序、按部门名称模糊筛选，返回带父部门名称的列表。树形展示时使用 `LcapGetDeptList`。

<file path="app.logics.LcapGetDepartmentTableView.ts">
$Logic({
    title: '部门表格视图',
    description: '获取部门管理页面所需的分页表格视图数据，支持按部门名称进行模糊搜索查询',
    directory: 'permission_center(权限中心)',
    returnDescription: '分页部门列表，每条包含部门信息和父部门名称',
})
export function LcapGetDepartmentTableView(
    /** 当前页码 */
    page: Integer,
    /** 每页条数 */
    size: Integer,
    /** 排序字段名 */
    sort: String,
    /** 排序方向（ASC/DESC） */
    order: String,
    /** 部门名称模糊搜索关键词 */
    nameFilter: String,
): {
    /** 部门列表，每条包含部门信息及父部门名称 */
    list: List<{
        /** 部门基本信息 */
        department: app.dataSources.defaultDS.entities.LcapDepartment;
        /** 父部门名称，无父部门时为空字符串 */
        parentName: String;
    }>;
    /** 符合条件的总记录数 */
    total: Integer;
} {
    let search: { list: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>, total: Integer };
    let result: { list: List<{ department: app.dataSources.defaultDS.entities.LcapDepartment, parentName: String }>, total: Integer };
    search = PAGINATE(FROM(app.dataSources.defaultDS.entities.LcapDepartmentEntity, LcapDepartment => $()
        .WHERE(LIKE(LcapDepartment.name, nameFilter))
        .SELECT({ lcapDepartment: LcapDepartment })
        .ORDER_BY((resultItem) => [[resultItem[sort], order]])), page, size);
    result = nasl.util.CreateListPage(
        nasl.util.ListTransform(search.list, (item: { lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }) => ({
            department: item.lcapDepartment,
            parentName: nasl.util.HasValue(item.lcapDepartment.parentDeptId) ? app.logics.LcapGetDept(item.lcapDepartment.parentDeptId).name : ''
        })),
        search.total
    );
    return result;
}
</file>

#### 创建部门 LcapCreateDepartment

<file path="app.logics.LcapCreateDepartment.ts">
$Logic({
    title: '创建部门',
    description: '创建新部门并指定上级部门关系',
    directory: 'permission_center(权限中心)',
    returnDescription: '新创建的部门实体对象',
})
export function LcapCreateDepartment(
    /** 要创建的部门信息（Entity 对象） */
    department: app.dataSources.defaultDS.entities.LcapDepartment,
): app.dataSources.defaultDS.entities.LcapDepartment {
    let result;
    if (!nasl.util.HasValue(department.id)) {
        result = app.dataSources.defaultDS.entities.LcapDepartmentEntity.create(department);
    }
    return result;
}
</file>

#### 根据部门标识获取部门 LcapGetDept

> **服务端逻辑**：根据 deptId 查询单条部门，编辑部门级联、删除后重选部门等场景依赖此逻辑

<file path="app.logics.LcapGetDept.ts">
$Logic({
    title: '获取部门信息',
    description: '根据部门标识获取部门完整信息',
    directory: 'permission_center(权限中心)',
    returnDescription: '对应 deptId 的部门实体对象，未找到时返回 undefined',
})
export function LcapGetDept(
    /** 部门唯一标识（deptId） */
    deptId: String,
): app.dataSources.defaultDS.entities.LcapDepartment {
    let searchList: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
    let result;
    if (nasl.util.HasValue(deptId)) {
        searchList = FROM(app.dataSources.defaultDS.entities.LcapDepartmentEntity, LcapDepartment => $()
        .WHERE(LcapDepartment.deptId == deptId)
        .SELECT({
            lcapDepartment: LcapDepartment,
        }));
        if (searchList.length > 0) {
            result = nasl.util.ListHead(searchList).lcapDepartment;
        } else {
        }
    } else {
    }
    return result;
}
</file>

#### 获取部门及其所有子部门列表 LcapGetDepts

> **服务端逻辑**：递归获取指定部门及其所有后代部门（用于编辑部门时检测循环引用）

<file path="app.logics.LcapGetDepts.ts">
$Logic({
    title: '递归获取子部门',
    description: '递归获取所有子部门列表',
    directory: 'permission_center(权限中心)',
    returnDescription: '指定部门及其所有后代部门的分页列表',
})
export function LcapGetDepts(
    /** 起始部门标识列表，递归查找其所有子部门 */
    deptIds: List<String>,
): {
    /** 所有后代部门实体列表 */
    list: List<app.dataSources.defaultDS.entities.LcapDepartment>;
    /** 总记录数 */
    total: Integer;
} {
    let childDeptList: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
    let addList: List<app.dataSources.defaultDS.entities.LcapDepartment>;
    let result: { list: List<app.dataSources.defaultDS.entities.LcapDepartment>, total: Integer };
    if (nasl.util.HasValue(deptIds)) {
        childDeptList = FROM(app.dataSources.defaultDS.entities.LcapDepartmentEntity, LcapDepartment => $()
        .WHERE(IN(LcapDepartment.parentDeptId, deptIds))
        .SELECT({
            lcapDepartment: LcapDepartment,
        })
        .ORDER_BY((resultItem) => [[LcapDepartment.id, 'ASC']]));
        if (childDeptList.length > 0) {
            nasl.util.AddAll(addList, nasl.util.ListTransform(childDeptList, (item: { lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }) => item.lcapDepartment));
            nasl.util.AddAll(addList, app.logics.LcapGetDepts(nasl.util.ListTransform(childDeptList, (item: { lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }) => item.lcapDepartment.deptId)).list);
            result = nasl.util.CreateListPage(addList, addList.length);
        } else {
        }
    } else {
    }
    return result;
}
</file>

#### 获取直接子部门列表 LcapGetChildDepts

<file path="app.logics.LcapGetChildDepts.ts">
$Logic({
    title: '获取子部门',
    description: '获取下一级子部门列表',
    directory: 'permission_center(权限中心)',
    returnDescription: '指定部门的直接子部门分页列表',
})
export function LcapGetChildDepts(
    /** 父部门唯一标识（deptId） */
    deptId: String,
): {
    /** 直接子部门实体列表 */
    list: List<app.dataSources.defaultDS.entities.LcapDepartment>;
    /** 总记录数 */
    total: Integer;
} {
    let childDeptList: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
    let result;
    if (nasl.util.HasValue(deptId)) {
        childDeptList = FROM(app.dataSources.defaultDS.entities.LcapDepartmentEntity, LcapDepartment => $()
        .WHERE(LcapDepartment.parentDeptId == deptId)
        .SELECT({
            lcapDepartment: LcapDepartment,
        })
        .ORDER_BY((resultItem) => [[LcapDepartment.id, 'ASC']]));
        if (childDeptList.length > 0) {
            result = nasl.util.CreateListPage(nasl.util.ListTransform(childDeptList, (item: { lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }) => item.lcapDepartment), childDeptList.length);
        } else {
        }
    } else {
    }
    return result;
}
</file>

#### 获取第二级父部门 LcapGetSecondParentDept

> **服务端逻辑**：递归从旧部门向上查找，返回「父部门为 oldDeptId」的那一级部门，用于编辑部门时打破循环引用

<file path="app.logics.LcapGetSecondParentDept.ts">
$Logic({
    title: '获取第二级父部门',
    description: '递归获取旧部门开始的第二级部门',
    directory: 'permission_center(权限中心)',
    returnDescription: '从 deptId 向上追溯，父部门为 oldDeptId 的那一级部门实体',
})
export function LcapGetSecondParentDept(
    /** 起始部门的唯一标识，从此向上递归查找 */
    deptId: String,
    /** 目标祖先部门的唯一标识，作为递归终止条件 */
    oldDeptId: String,
): app.dataSources.defaultDS.entities.LcapDepartment {
    let searchList: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
    let dept: app.dataSources.defaultDS.entities.LcapDepartment;
    let result: app.dataSources.defaultDS.entities.LcapDepartment;
    if (nasl.util.HasValue(deptId)) {
        searchList = FROM(app.dataSources.defaultDS.entities.LcapDepartmentEntity, LcapDepartment => $()
        .WHERE(LcapDepartment.deptId == deptId)
        .SELECT({
            lcapDepartment: LcapDepartment,
        }));
        if (searchList.length > 0) {
            dept = nasl.util.ListHead(searchList).lcapDepartment;
            while (dept.parentDeptId != oldDeptId) {
                dept = app.logics.LcapGetSecondParentDept(dept.parentDeptId, oldDeptId);
            }

            result = dept;
        } else {
        }
    } else {
    }
    return result;
}
</file>

#### 获取部门用户列表 LcapGetDeptUsers

> **服务端逻辑**：部门管理页右侧成员表格数据源，支持分页；编辑部门级联时也会调用（INNER_JOIN + 主管优先排序）

<file path="app.logics.LcapGetDeptUsers.ts">
$Logic({
    title: '获取部门成员',
    description: '获取指定部门下的成员列表，支持分页',
    directory: 'permission_center(权限中心)',
    returnDescription: '部门成员分页列表，每条包含用户部门映射和用户信息',
})
export function LcapGetDeptUsers(
    /** 要查询的部门标识列表 */
    deptIds: List<String>,
    /** 当前页码 */
    page: Integer,
    /** 每页条数 */
    size: Integer,
): {
    /** 成员列表，每条包含用户部门映射和用户基本信息 */
    list: List<{
        /** 用户与部门的映射关系（含 isDeptLeader 字段） */
        lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping;
        /** 用户基本信息 */
        lcapUser: app.dataSources.defaultDS.entities.LcapUser;
    }>;
    /** 符合条件的总记录数 */
    total: Integer;
} {
    let result;
    if (nasl.util.HasValue(deptIds)) {
        result = PAGINATE(FROM(app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity, LcapUserDeptMapping => $()
        .INNER_JOIN(app.dataSources.defaultDS.entities.LcapUserEntity, LcapUser => ON(LcapUserDeptMapping.userId == LcapUser.userId)
        .WHERE(IN(LcapUserDeptMapping.deptId, deptIds))
        .SELECT({
            lcapUserDeptMapping: LcapUserDeptMapping,
            lcapUser: LcapUser,
        })
        .ORDER_BY((resultItem) => [[LcapUserDeptMapping.isDeptLeader, 'DESC'], [LcapUser.id, 'ASC']]))), page, size)
;
    } else {
    }
    return result;
}
</file>

#### 创建根部门 LcapCreateRootDept

> **服务端逻辑**：初始化系统时创建根部门，并将所有用户关联到根部门。

<attention-block>
- **根部门字段必须正确设置**：必须显式设置 `createDept.name = '根部门'`、`createDept.deptId = '根部门'`；deptId 未设置会导致用户归入根部门与树识别异常。
- **parentDeptId 不设置**。
</attention-block>

<file path="app.logics.LcapCreateRootDept.ts">
$Logic({
    title: '创建根部门',
    description: '创建顶级部门（无上级部门）',
    directory: 'permission_center(权限中心)',
    returnDescription: '新创建的根部门实体对象',
})
export function LcapCreateRootDept(): app.dataSources.defaultDS.entities.LcapDepartment {
    let createDept: app.dataSources.defaultDS.entities.LcapDepartment;
    let searchList: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
    let userList: List<{ lcapUser: app.dataSources.defaultDS.entities.LcapUser }>;
    let userDeptList: List<app.dataSources.defaultDS.entities.LcapUserDeptMapping>;
    let result;
    searchList = FROM(app.dataSources.defaultDS.entities.LcapDepartmentEntity, LcapDepartment => $()
    .SELECT({
        lcapDepartment: LcapDepartment,
    }));
    if (!(nasl.util.HasValue(searchList))) {
        {
            createDept.name = '根部门';
            createDept.deptId = '根部门';
        };
        createDept = app.dataSources.defaultDS.entities.LcapDepartmentEntity.create(createDept);
        userList = FROM(app.dataSources.defaultDS.entities.LcapUserEntity, LcapUser => $()
        .SELECT({
            lcapUser: LcapUser,
        }));
        if (nasl.util.HasValue(userList)) {
            app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity.deleteBy((_: app.dataSources.defaultDS.entities.LcapUserDeptMapping): Boolean => (1 == 1));
            userDeptList = nasl.util.ListTransform(userList, (item: { lcapUser: app.dataSources.defaultDS.entities.LcapUser }) => new app.dataSources.defaultDS.entities.LcapUserDeptMapping({ id: undefined, createdTime: undefined, updatedTime: undefined, createdBy: undefined, updatedBy: undefined, userId: item.lcapUser.userId, deptId: createDept.deptId, isDeptLeader: 0 }));
            app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity.batchCreate(userDeptList);
        } else {
        }
    } else {
    }
    result = createDept;
    return result;
}
</file>

#### 编辑部门 LcapUpdateDepartment

> **服务端逻辑**：演示级联更新子部门和用户映射

<file path="app.logics.LcapUpdateDepartment.ts">
$Logic({
    title: '编辑部门',
    description: '编辑部门 - 处理部门标识变更时的级联更新',
    directory: 'permission_center(权限中心)',
})
export function LcapUpdateDepartment(
    /** 更新后的部门信息（Entity 对象） */
    department: app.dataSources.defaultDS.entities.LcapDepartment,
    /** 编辑前的原部门唯一标识，用于级联更新子部门和用户映射 */
    oldDeptId: String,
    /** 编辑前的原父部门唯一标识，用于防止循环引用检测 */
    oldParentDeptId: String,
) {
    let childDepts: List<app.dataSources.defaultDS.entities.LcapDepartment>;
    let mappingList: List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping, lcapUser: app.dataSources.defaultDS.entities.LcapUser }>;
    let updateMapping: List<app.dataSources.defaultDS.entities.LcapUserDeptMapping>;
    let preDept: app.dataSources.defaultDS.entities.LcapDepartment;
    let updatePreDept: app.dataSources.defaultDS.entities.LcapDepartment;
    let childAllList: List<app.dataSources.defaultDS.entities.LcapDepartment>;
    let childAllDeptId: List<String>;

    if (nasl.util.HasValue(department.id)) {
        // 防止循环引用
        if (oldDeptId == department.parentDeptId) {
            department.parentDeptId = oldParentDeptId;
        }

        preDept = app.logics.LcapGetDept(department.parentDeptId);
        childAllList = app.logics.LcapGetDepts([oldDeptId]).list;
        if (nasl.util.HasValue(childAllList)) {
            childAllDeptId = nasl.util.ListTransform(childAllList, (item) => item.deptId);
        }

        // 检查是否形成循环
        if (nasl.util.Contains(childAllDeptId, preDept.deptId)) {
            updatePreDept = app.logics.LcapGetSecondParentDept(preDept.deptId, oldDeptId);
            updatePreDept.parentDeptId = oldParentDeptId;
            app.dataSources.defaultDS.entities.LcapDepartmentEntity.update(updatePreDept, (item) => [item.id, item.parentDeptId]);
        }

        app.dataSources.defaultDS.entities.LcapDepartmentEntity.update(department);

        if (oldDeptId == department.deptId) {
            return;
        } else {
        }

        // 级联更新子部门
        childDepts = app.logics.LcapGetChildDepts(oldDeptId).list;
        if (nasl.util.HasValue(childDepts)) {
            for (const [index, item] of ListEntries(childDepts, 0)) {
                item.parentDeptId = department.deptId;
            }
            app.dataSources.defaultDS.entities.LcapDepartmentEntity.batchUpdate(childDepts, (item) => [item.id, item.parentDeptId]);
        } else {
        }

        // 级联更新用户-部门映射
        mappingList = app.logics.LcapGetDeptUsers([oldDeptId], 1, 999999999).list;
        if (nasl.util.HasValue(mappingList)) {
            updateMapping = nasl.util.ListTransform(mappingList, (item) => item.lcapUserDeptMapping);
            for (const [index, item] of ListEntries(updateMapping, 0)) {
                item.deptId = department.deptId;
            }
            app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity.batchUpdate(updateMapping, (item) => [item.id, item.deptId]);
        } else {
        }
    } else {
    }
    return;
}
</file>

#### 部门成员搜索 LcapSearchDeptUsers

<file path="app.logics.LcapSearchDeptUsers.ts">
$Logic({
    title: '部门成员搜索',
    description: '按关键字搜索部门成员，用于添加成员时的候选列表',
    directory: 'permission_center(权限中心)',
    returnDescription: '按用户名模糊匹配的部门成员分页列表，每条包含用户部门映射和用户信息',
})
export function LcapSearchDeptUsers(
    /** 用户名模糊搜索关键词 */
    name: String,
): {
    /** 成员列表，每条包含用户部门映射和用户基本信息 */
    list: List<{
        /** 用户与部门的映射关系 */
        lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping;
        /** 用户基本信息 */
        lcapUser: app.dataSources.defaultDS.entities.LcapUser;
    }>;
    /** 总记录数 */
    total: Integer;
} {
    let searchList: List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping, lcapUser: app.dataSources.defaultDS.entities.LcapUser }>;
    let result;

    searchList = FROM(app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity, LcapUserDeptMapping => $()
        .LEFT_JOIN(app.dataSources.defaultDS.entities.LcapUserEntity, LcapUser =>
            ON(LcapUserDeptMapping.userId == LcapUser.userId)
        .WHERE(LIKE(LcapUser.userName, name))
        .SELECT({ lcapUserDeptMapping: LcapUserDeptMapping, lcapUser: LcapUser })
        .ORDER_BY((resultItem) => [[LcapUser.id, 'ASC']])));

    if (searchList.length > 0) {
        result = nasl.util.CreateListPage(
            nasl.util.ListDistinctBy(searchList, [(item) => item.lcapUser.id]),
            searchList.length
        );
    }
    return result;
}
</file>

#### 批量删除部门 LcapBatchDeleteDepartment

> **服务端逻辑**：安全删除一个或多个部门，校验无子部门、无关联用户后执行删除；成功返回 `'200'`，失败返回错误提示

<file path="app.logics.LcapBatchDeleteDepartment.ts">
$Logic({
    title: '批量删除部门',
    description: '批量删除选中的部门及其关联数据',
    directory: 'permission_center(权限中心)',
    returnDescription: '删除成功返回 "200"，部门有关联用户返回提示，有子部门返回提示，参数为空返回 "500"',
})
export function LcapBatchDeleteDepartment(
    /** 要删除的部门主键 ID 列表 */
    ids: List<Integer>,
): String {
    let deptList: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
    let deptIdList: List<String>;
    let userList: List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping }>;
    let result;
    if (nasl.util.HasValue(ids)) {
        deptIdList = FROM(app.dataSources.defaultDS.entities.LcapDepartmentEntity, LcapDepartment => $()
        .WHERE(IN(LcapDepartment.id, ids))
        .GROUP_BY(LcapDepartment.deptId)
        .SELECT({
            deptId: LcapDepartment.deptId,
        }));
        userList = FROM(app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity, LcapUserDeptMapping => $()
        .WHERE(IN(LcapUserDeptMapping.deptId, deptIdList))
        .SELECT({
            lcapUserDeptMapping: LcapUserDeptMapping,
        }));
        if (userList.length > 0) {
            result = '请先移除该部门下用户';
        } else {
            deptList = FROM(app.dataSources.defaultDS.entities.LcapDepartmentEntity, LcapDepartment => $()
            .WHERE(IN(LcapDepartment.parentDeptId, deptIdList))
            .SELECT({
                lcapDepartment: LcapDepartment,
            }));
            if (deptList.length > 0) {
                result = '请先删除子部门';
            } else {
                app.dataSources.defaultDS.entities.LcapDepartmentEntity.batchDelete(ids);
                result = '200';
            }
        }
    } else {
        result = '500';
    }
    return result;
}
</file>

#### 部门名称搜索 LcapSearchDepts

<file path="app.logics.LcapSearchDepts.ts">
$Logic({
    title: '部门名称搜索',
    description: '按关键字模糊搜索部门名称，用于部门选择器',
    directory: 'permission_center(权限中心)',
    returnDescription: '按部门名称模糊匹配的部门分页列表',
})
export function LcapSearchDepts(
    /** 部门名称模糊搜索关键词 */
    name: String,
): {
    /** 部门实体列表 */
    list: List<app.dataSources.defaultDS.entities.LcapDepartment>;
    /** 总记录数 */
    total: Integer;
} {
    let searchList: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
    let result;

    searchList = FROM(app.dataSources.defaultDS.entities.LcapDepartmentEntity, LcapDepartment => $()
        .WHERE(LIKE(LcapDepartment.name, name))
        .SELECT({ lcapDepartment: LcapDepartment })
        .ORDER_BY((resultItem) => [[LcapDepartment.id, 'ASC']]));

    if (searchList.length > 0) {
        result = nasl.util.CreateListPage(
            nasl.util.ListTransform(searchList, (item) => item.lcapDepartment),
            searchList.length
        );
    }
    return result;
}
</file>

#### 批量添加部门成员 LcapBatchAddDeptUser

<file path="app.logics.LcapBatchAddDeptUser.ts">
$Logic({
    title: '批量添加部门成员',
    description: '将多个用户批量添加到指定部门',
    directory: 'permission_center(权限中心)',
})
export function LcapBatchAddDeptUser(
    /** 要添加的用户唯一标识列表 */
    userIds: List<String>,
    /** 目标部门唯一标识（deptId） */
    deptId: String,
) {
    let userDeptMapList: List<app.dataSources.defaultDS.entities.LcapUserDeptMapping>;

    if (nasl.util.HasValue(deptId, userIds)) {
        // 先删除用户的旧部门关联
        app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity.deleteBy(
            (_) => IN(_.userId, userIds)
        );
        // 批量创建新的部门关联
        userDeptMapList = nasl.util.ListTransform(userIds, (item) =>
            new app.dataSources.defaultDS.entities.LcapUserDeptMapping({
                userId: item,
                deptId: deptId,
                isDeptLeader: 0
            })
        );
        app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity.batchCreate(userDeptMapList);
    }
}
</file>

#### 批量移除部门成员 LcapBatchRemoveDeptUser

> **服务端逻辑**：移除时自动回归根部门

<file path="app.logics.LcapBatchRemoveDeptUser.ts">
$Logic({
    title: '批量移除部门成员',
    description: '批量从部门移除成员 - 移除后自动回归根部门',
    directory: 'permission_center(权限中心)',
    returnDescription: '操作成功返回 undefined；成员不存在时返回错误提示信息',
})
export function LcapBatchRemoveDeptUser(
    /** 要移除的用户唯一标识列表 */
    userIds: List<String>,
    /** 来源部门唯一标识（deptId） */
    deptId: String,
): String {
    let removeMap: List<app.dataSources.defaultDS.entities.LcapUserDeptMapping>;
    let temp: List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping }>;
    let rootDeptId: String;
    let temp2: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
    let userRootList: List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping }>;
    let addEntity: List<app.dataSources.defaultDS.entities.LcapUserDeptMapping>;
    let removeDeptMap: List<Integer>;
    let userIdList: List<String>;
    let userResult: List<String>;
    let result;

    if (nasl.util.HasValue(userIds, deptId)) {
        temp = FROM(app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity, LcapUserDeptMapping => $()
            .WHERE((LcapUserDeptMapping.deptId == deptId) && (IN(LcapUserDeptMapping.userId, userIds)))
            .SELECT({ lcapUserDeptMapping: LcapUserDeptMapping }));

        if (nasl.util.HasValue(temp)) {
            removeMap = nasl.util.ListTransform(temp, (item) => item.lcapUserDeptMapping);
            temp2 = app.logics.LcapGetDeptList();

            if (nasl.util.HasValue(temp2)) {
                rootDeptId = nasl.util.ListHead(temp2).lcapDepartment.deptId;
                userIdList = nasl.util.ListTransform(removeMap, (item) => item.userId);

                // 检查用户是否已在根部门
                userRootList = FROM(app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity, LcapUserDeptMapping => $()
                    .WHERE((IN(LcapUserDeptMapping.userId, userIdList)) && (LcapUserDeptMapping.deptId == rootDeptId))
                    .SELECT({ lcapUserDeptMapping: LcapUserDeptMapping }));

                if (nasl.util.HasValue(userRootList)) {
                    userResult = nasl.util.ListTransform(userRootList, (item) => item.lcapUserDeptMapping.userId);
                }

                for (const [index, item] of ListEntries(removeMap, 0)) {
                    if (nasl.util.Contains(userResult, item.userId)) {
                        // 已在根部门，直接删除当前部门关联
                        if (deptId != rootDeptId) {
                            nasl.util.Add(removeDeptMap, nasl.util.Clone(item.id));
                        }
                    } else {
                        // 不在根部门，移动到根部门
                        item.deptId = rootDeptId;
                        item.isDeptLeader = 0;
                        nasl.util.Add(addEntity, nasl.util.Clone(item));
                    }
                }

                if (nasl.util.HasValue(addEntity)) {
                    app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity.batchUpdate(addEntity, (item) => [item.id, item.deptId, item.isDeptLeader]);
                }
                if (nasl.util.HasValue(removeDeptMap)) {
                    app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity.batchDelete(removeDeptMap);
                }
            }
        } else {
            result = '本部门所选用户已不存在';
        }
    }
    return result;
}
</file>

#### 批量更新用户部门 LcapBatchUpdateDeptUser

> **服务端逻辑**：将一批用户从源部门（oldDeptId）调整到目标部门（deptId）；若用户已在目标部门则仅删源部门映射，否则更新映射

<file path="app.logics.LcapBatchUpdateDeptUser.ts">
$Logic({
    title: '批量调整部门成员',
    description: '将多个用户从当前部门批量调整到目标部门',
    directory: 'permission_center(权限中心)',
    returnDescription: '操作成功返回 undefined；成员不存在时返回错误提示信息',
})
export function LcapBatchUpdateDeptUser(
    /** 要调整的用户唯一标识列表 */
    userIds: List<String>,
    /** 目标部门唯一标识（deptId） */
    deptId: String,
    /** 来源部门唯一标识（deptId） */
    oldDeptId: String,
): String {
    let userDeptMapList: List<app.dataSources.defaultDS.entities.LcapUserDeptMapping>;
    let userDeptMapListTemp: List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping }>;
    let newUserDeptMapList: List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping }>;
    let updateMapList: List<app.dataSources.defaultDS.entities.LcapUserDeptMapping>;
    let removeDeptMap: List<Integer>;
    let userIdList: List<String>;
    let userResult: List<String>;
    let result;
    if (nasl.util.HasValue(userIds, deptId, oldDeptId)) {
        userDeptMapListTemp = FROM(app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity, LcapUserDeptMapping => $()
        .WHERE((LcapUserDeptMapping.deptId == oldDeptId) && (IN(LcapUserDeptMapping.userId, userIds)))
        .SELECT({
            lcapUserDeptMapping: LcapUserDeptMapping,
        }));
        if (nasl.util.HasValue(userDeptMapListTemp)) {
            userDeptMapList = nasl.util.ListTransform(userDeptMapListTemp, (item: { lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping }) => item.lcapUserDeptMapping);
            userIdList = nasl.util.ListTransform(userDeptMapList, (item: app.dataSources.defaultDS.entities.LcapUserDeptMapping) => item.userId);
            newUserDeptMapList = FROM(app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity, LcapUserDeptMapping => $()
            .WHERE((IN(LcapUserDeptMapping.userId, userIdList)) && (LcapUserDeptMapping.deptId == deptId))
            .SELECT({
                lcapUserDeptMapping: LcapUserDeptMapping,
            }));
            if (nasl.util.HasValue(newUserDeptMapList)) {
                userResult = nasl.util.ListTransform(newUserDeptMapList, (item: { lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping }) => item.lcapUserDeptMapping.userId);
            } else {
            }
            for (const [index, item] of ListEntries(userDeptMapList, 0)) {
                if (nasl.util.Contains(userResult, item.userId)) {
                    if (deptId != oldDeptId) {
                        nasl.util.Add(removeDeptMap, nasl.util.Clone(item.id));
                    } else {
                    }
                } else {
                    item.deptId = deptId;
                    item.isDeptLeader = 0;
                    nasl.util.Add(updateMapList, nasl.util.Clone(item));
                }
            }

            if (nasl.util.HasValue(updateMapList)) {
                app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity.batchUpdate(updateMapList, (item: app.dataSources.defaultDS.entities.LcapUserDeptMapping) => [item.id, item.deptId, item.isDeptLeader]);
            } else {
            }
            if (nasl.util.HasValue(removeDeptMap)) {
                app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity.batchDelete(removeDeptMap);
            } else {
            }
        } else {
            result = '本部门所选用户已不存在';
        }
    } else {
    }
    return result;
}
</file>

#### 加载部门设置主管选择列表 LcapLoadDeptSetLeaderSelect

<file path="app.logics.LcapLoadDeptSetLeaderSelect.ts">
$Logic({
    title: '设置主管选择器',
    description: '设置部门主管下拉选择器数据',
    directory: 'permission_center(权限中心)',
    returnDescription: '符合筛选条件的部门成员列表，用于主管候选下拉选择',
})
export function LcapLoadDeptSetLeaderSelect(
    /** 目标部门唯一标识（deptId） */
    deptId: String,
    /** 用户名模糊搜索关键词 */
    filter: String,
): List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping, lcapUser: app.dataSources.defaultDS.entities.LcapUser }> {
    let result;
    result = FROM(app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity, LcapUserDeptMapping => $()
    .INNER_JOIN(app.dataSources.defaultDS.entities.LcapUserEntity, LcapUser => ON(LcapUserDeptMapping.userId == LcapUser.userId)
    .WHERE(((LcapUserDeptMapping.deptId == deptId) && (LcapUserDeptMapping.isDeptLeader == 0)) && (LIKE(LcapUser.userName, filter)))
    .SELECT({
        lcapUserDeptMapping: LcapUserDeptMapping,
        lcapUser: LcapUser,
    })
    .ORDER_BY((resultItem) => [[LcapUser.id, 'ASC']])));
    return result;
}
</file>

#### 加载部门添加用户选择列表 LcapLoadDeptAddUserSelect

> **服务端逻辑**：添加成员数据为不在本部门的成员选择器数据，RIGHT_JOIN 用户表与映射表并按名称筛选后分页

<file path="app.logics.LcapLoadDeptAddUserSelect.ts">
$Logic({
    title: '添加成员选择器',
    description: '添加成员数据为不在本部门的成员选择器数据',
    directory: 'permission_center(权限中心)',
    returnDescription: '不在指定部门中的用户分页列表，用于添加成员时的候选选择',
})
export function LcapLoadDeptAddUserSelect(
    /** 当前页码 */
    page: Integer,
    /** 每页条数 */
    size: Integer,
    /** 目标部门唯一标识（deptId），用于排除已在此部门的成员 */
    deptId: String,
    /** 用户名模糊搜索关键词 */
    search: String,
): {
    /** 用户列表 */
    list: List<{
        /** 用户基本信息 */
        lcapUser: app.dataSources.defaultDS.entities.LcapUser;
    }>;
    /** 总记录数 */
    total: Integer;
} {
    let searchList: List<{ lcapUser: app.dataSources.defaultDS.entities.LcapUser }>;
    let result;
    searchList = FROM(app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity, LcapUserDeptMapping => $()
    .RIGHT_JOIN(app.dataSources.defaultDS.entities.LcapUserEntity, LcapUser => ON(LcapUserDeptMapping.userId == LcapUser.userId)
    .WHERE(((!((LcapUserDeptMapping.deptId == deptId))) || (((LcapUserDeptMapping.deptId) === null))) && (LIKE(LcapUser.userName, search)))
    .SELECT({
        lcapUser: LcapUser,
    })
    .ORDER_BY((resultItem) => [[LcapUser.id, 'ASC']])));
    if (nasl.util.HasValue(searchList)) {
        result = PAGINATE(nasl.util.ListDistinctBy(searchList, [(item: { lcapUser: app.dataSources.defaultDS.entities.LcapUser }) => item.lcapUser.id]), page, size)
;
    } else {
    }
    return result;
}
</file>

#### 设置部门主管 LcapSetDeptLeader

> **服务端逻辑**：将指定用户设为部门主管，先将该部门下原主管全部置为 0，再置当前用户为 1

<file path="app.logics.LcapSetDeptLeader.ts">
$Logic({
    title: '设置部门主管',
    description: '将指定用户设置为部门主管',
    directory: 'permission_center(权限中心)',
})
export function LcapSetDeptLeader(
    /** 目标部门唯一标识（deptId） */
    deptId: String,
    /** 要设为主管的用户唯一标识 */
    userId: String,
) {
    let userList: List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping }>;
    let updateMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping;
    if (nasl.util.HasValue(deptId, userId)) {
        userList = FROM(app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity, LcapUserDeptMapping => $()
        .WHERE(LcapUserDeptMapping.deptId == deptId)
        .SELECT({
            lcapUserDeptMapping: LcapUserDeptMapping,
        }));
        for (const [index, item] of ListEntries(userList, 0)) {
            if (item.lcapUserDeptMapping.isDeptLeader == 1) {
                item.lcapUserDeptMapping.isDeptLeader = 0;
            } else {
            }
        }
        if (nasl.util.HasValue(userList)) {
            app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity.batchUpdate(nasl.util.ListTransform(userList, (item: { lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping }) => item.lcapUserDeptMapping), (item: app.dataSources.defaultDS.entities.LcapUserDeptMapping) => [item.id, item.isDeptLeader]);
            updateMapping = nasl.util.ListFind(userList, (item: { lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping }) => item.lcapUserDeptMapping.userId == userId).lcapUserDeptMapping;
            updateMapping.isDeptLeader = 1;
            if (nasl.util.HasValue(updateMapping.id)) {
                app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity.update(updateMapping, (item: app.dataSources.defaultDS.entities.LcapUserDeptMapping) => [item.id, item.isDeptLeader]);
            } else {
            }
        } else {
        }
    } else {
    }
    return;
}
</file>

#### 取消部门负责人 LcapCancelDeptLeader

<file path="app.logics.LcapCancelDeptLeader.ts">
$Logic({
    title: '取消部门主管',
    description: '取消指定用户的部门主管身份',
    directory: 'permission_center(权限中心)',
})
export function LcapCancelDeptLeader(
    /** 目标部门唯一标识（deptId） */
    deptId: String,
    /** 要取消主管身份的用户唯一标识 */
    userId: String,
) {
    let userList: List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping }>;
    let updateMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping;
    if (nasl.util.HasValue(deptId, userId)) {
        userList = FROM(app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity, LcapUserDeptMapping => $()
        .WHERE((LcapUserDeptMapping.deptId == deptId) && (LcapUserDeptMapping.userId == userId))
        .SELECT({
            lcapUserDeptMapping: LcapUserDeptMapping,
        }));
        if (nasl.util.HasValue(userList)) {
            updateMapping = nasl.util.ListHead(userList).lcapUserDeptMapping;
            updateMapping.isDeptLeader = 0;
            app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity.update(updateMapping, (item: app.dataSources.defaultDS.entities.LcapUserDeptMapping) => [item.id, item.isDeptLeader]);
        } else {
        }
    } else {
    }
    return;
}
</file>
