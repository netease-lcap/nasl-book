# 认证与用户相关逻辑

> 本文档为 KE04-example-permission--auth-and-rbac.md 的拆分，包含登录、用户管理相关 Logic 示例。多处调用：LcapGetUserNameByUserId（用户表格、主管展示等）、LcapGetUserByUserIds（角色管理添加成员等）。

<attention-block>
**权限中心逻辑命名**：文件名与导出函数名均以大写 `Lcap` 开头，与运行时解析一致。

| 规则 | 要求 |
|------|------|
| 必须 | 文件名如 `app.logics.LcapCreateRootDept.ts`，导出函数名如 `LcapCreateRootDept` |
| 禁止 | 小写 `lcap` 开头（如 `app.logics.lcapCreateRootDept.ts`），会导致运行时 ENOENT |
</attention-block>

### 用户登录 LcapLoginNormal

> **服务端逻辑**：演示 `nasl.auth.validatePassword` 和 `extensions.lcap_auth.logics.createToken`

<attention-block>
**密码校验必须使用内置方法**：登录密码校验必须使用 `nasl.auth.validatePassword(plainText, hashedText)` 方法，该方法内置了加解密逻辑，**不允许**使用简单对比密码明文是否一致的方式（如 `passWord == loginUser.password`）。
</attention-block>

<file path="app.logics.LcapLoginNormal.ts">
$Logic({
    title: '普通用户登录',
    description: '校验用户名密码并生成登录凭证，返回登录结果',
    directory: 'permission_center(权限中心)',
    returnDescription: '返回登录结果，包含状态码和提示信息',
})
export function LcapLoginNormal(
    /** 登录用户名 */
    userName: String,
    /** 登录密码（明文，将使用内置方法校验） */
    passWord: String,
): {
    /** HTTP 状态码，200 表示成功，400/403 表示失败 */
    code: Integer;
    /** 结果描述信息 */
    msg: String;
} {
    let searchUsers: List<{ lcapUser: app.dataSources.defaultDS.entities.LcapUser }>;
    let loginUser: app.dataSources.defaultDS.entities.LcapUser;
    let sessionUser: extensions.lcap_auth.structures.LCAPUser;
    let result: { code: Integer, msg: String };

    if (nasl.util.HasValue(userName, passWord)) {
        searchUsers = FROM(app.dataSources.defaultDS.entities.LcapUserEntity, LcapUser => $()
            .WHERE((LcapUser.userName == userName) && (LcapUser.source == app.enums.UserSourceEnum['Normal']))
            .SELECT({ lcapUser: LcapUser }));

        if (nasl.util.HasValue(searchUsers)) {
            loginUser = nasl.util.ListHead(searchUsers).lcapUser;
            if (loginUser.status == app.enums.UserStatusEnum['Normal']) {
                // [服务端 API] 密码校验 - 必须使用内置方法，内置了加解密逻辑
                if (nasl.auth.validatePassword(passWord, loginUser.password)) {
                    loginUser.updatedTime = nasl.util.CurrDateTime('global');
                    app.dataSources.defaultDS.entities.LcapUserEntity.update(loginUser, (item: app.dataSources.defaultDS.entities.LcapUser) => [item.id, item.updatedTime]);
                    {
                        sessionUser.userId = loginUser.userId;
                        sessionUser.userName = loginUser.userName;
                        sessionUser.displayName = loginUser.displayName;
                    };
                    // [lcap_auth API] 创建 Token
                    extensions.lcap_auth.logics.createToken(sessionUser);
                    {
                        result.code = 200;
                        result.msg = '登录成功';
                    };
                } else {
                    {
                        result.code = 403;
                        result.msg = '账号或密码错误';
                    };
                }
            } else {
                {
                    result.code = 403;
                    result.msg = '用户已被禁用';
                };
            }
        } else {
            {
                result.code = 403;
                result.msg = '账号或密码错误';
            };
        }
    } else {
        {
            result.code = 400;
            result.msg = '账号或密码为空';
        };
    }
    return result;
}
</file>

### 创建用户 LcapCreateNormalUser

> **服务端逻辑**：演示 `nasl.auth.generateUserId` 和 `nasl.auth.encryptPassword`

<file path="app.logics.LcapCreateNormalUser.ts">
$Logic({
    title: '创建普通用户',
    description: '创建普通用户账号，包含密码加密和默认角色分配',
    directory: 'permission_center(权限中心)',
    returnDescription: '创建成功返回 true',
})
export function LcapCreateNormalUser(
    /** 要创建的用户信息（Entity 对象） */
    user: app.dataSources.defaultDS.entities.LcapUser,
): Boolean {
    let deptList: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
    let rootDeptId: String;
    let mapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping;

    // [服务端 API] 生成用户唯一标识
    if (!nasl.util.HasValue(user.userId)) {
        user.userId = nasl.auth.generateUserId(user.userName, nasl.util.EnumItemToText(user.source));
    }
    // [服务端 API] 密码加密
    if (nasl.util.HasValue(user.password)) {
        user.password = nasl.auth.encryptPassword(user.password);
    }

    user = app.dataSources.defaultDS.entities.LcapUserEntity.create(user);

    // 自动分配到根部门
    deptList = app.logics.LcapGetDeptList();
    if (nasl.util.HasValue(deptList, user.id, user.userId)) {
        rootDeptId = nasl.util.ListHead(deptList).lcapDepartment.deptId;
        mapping.userId = user.userId;
        mapping.deptId = rootDeptId;
        mapping.isDeptLeader = 0;
        app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity.create(mapping);
    }
    return true;
}
</file>

### 更新用户 LcapUpdateNormalUser

> **服务端逻辑**：双场景——`isUpdate=true` 仅更新基本信息（不含密码）；`isUpdate=false` 且密码长度 8–12 时仅更新密码（须先 `nasl.auth.encryptPassword`）。用户管理页编辑弹窗传 `true`，修改密码独立对话框传 `false`。

<file path="app.logics.LcapUpdateNormalUser.ts">
$Logic({
    title: '修改普通用户信息',
    description: '修改用户基本信息，支持管理员和用户自身两种场景',
    directory: 'permission_center(权限中心)',
    returnDescription: '修改成功返回 true',
})
export function LcapUpdateNormalUser(
    /** 待更新的用户信息（Entity 对象） */
    user: app.dataSources.defaultDS.entities.LcapUser,
    /** 是否仅更新密码：false 时更新密码，true 时更新基本信息（不含密码） */
    isUpdate: Boolean,
): Boolean {
    // isUpdate=false 且密码长度 8-12 时，更新密码
    (function match(_value) {
        if (_value === true) {
            // [服务端 API] 密码加密
            user.password = nasl.auth.encryptPassword(user.password);
            app.dataSources.defaultDS.entities.LcapUserEntity.update(user, (item) => [item.id, item.password]);
        } else if (_value === false) {
            // 更新基本信息（不含密码）
            app.dataSources.defaultDS.entities.LcapUserEntity.update(user, (item) => [item.id, item.userName, item.phone, item.email, item.displayName, item.status, item.source, item.directLeaderId]);
        }
    })((!isUpdate) && (nasl.util.Length(user.password) <= 12) && (nasl.util.Length(user.password) >= 8));
    return true;
}
</file>

### 用户表格数据 LcapGetUserTableView

> **服务端逻辑**：多表联查 + 分页 + 敏感字段脱敏
<file path="app.logics.LcapGetUserTableView.ts">
$Logic({
    title: '用户数据表格',
    description: '用户管理页面数据表格数据源',
    directory: 'permission_center(权限中心)',
    returnDescription: '分页用户列表，每条包含用户信息、部门映射、部门信息及直属主管姓名',
})
export function LcapGetUserTableView(
    /** 当前页码 */
    page: Integer,
    /** 每页条数 */
    size: Integer,
    /** 查询过滤条件（支持用户名和手机号模糊查询） */
    filter: app.dataSources.defaultDS.entities.LcapUser,
): {
    /** 用户列表，每条包含用户、部门映射、部门及直属主管姓名 */
    list: List<{
        /** 用户基本信息（密码字段已脱敏为 null） */
        user: app.dataSources.defaultDS.entities.LcapUser;
        /** 用户与部门的映射关系 */
        userDept: app.dataSources.defaultDS.entities.LcapUserDeptMapping;
        /** 所在部门信息 */
        dept: app.dataSources.defaultDS.entities.LcapDepartment;
        /** 直属主管姓名 */
        deptUser: String;
    }>;
    /** 符合条件的总记录数 */
    total: Integer;
} {
    let search = PAGINATE(FROM(app.dataSources.defaultDS.entities.LcapUserEntity, LcapUser => $()
        .LEFT_JOIN(app.dataSources.defaultDS.entities.LcapUserDeptMappingEntity, LcapUserDeptMapping =>
            ON(LcapUser.userId == LcapUserDeptMapping.userId)
        .LEFT_JOIN(app.dataSources.defaultDS.entities.LcapDepartmentEntity, LcapDepartment =>
            ON(LcapUserDeptMapping.deptId == LcapDepartment.deptId)
        .WHERE(((LIKE(LcapUser.userName, filter.userName)) || (LIKE(LcapUser.displayName, filter.userName)))
               && ((LIKE(LcapUser.phone, filter.phone)) || (filter.phone == '')))
        .SELECT({ lcapUserDeptMapping: LcapUserDeptMapping, lcapDepartment: LcapDepartment, lcapUser: LcapUser })
        .ORDER_BY((resultItem) => [[LcapUser.id, 'ASC']])))), page, size);

    // 转换数据，密码字段设为 null
    return nasl.util.CreateListPage(nasl.util.ListTransform(search.list, (item) => ({
            user: new app.dataSources.defaultDS.entities.LcapUser({
                id: item.lcapUser.id,
                createdTime: item.lcapUser.createdTime,
                updatedTime: item.lcapUser.updatedTime,
                userId: item.lcapUser.userId,
                userName: item.lcapUser.userName,
                phone: item.lcapUser.phone,
                email: item.lcapUser.email,
                displayName: item.lcapUser.displayName,
                status: item.lcapUser.status,
                source: item.lcapUser.source,
                directLeaderId: item.lcapUser.directLeaderId,
                password: null
            }),
            userDept: item.lcapUserDeptMapping,
            dept: item.lcapDepartment,
            deptUser: app.logics.LcapGetUserNameByUserId(item.lcapUser.directLeaderId)
        })), search.total);
}
</file>

### 根据用户ID获取用户名 LcapGetUserNameByUserId

> **服务端逻辑**：根据用户ID查询用户名，常用于获取直属主管姓名等场景

<file path="app.logics.LcapGetUserNameByUserId.ts">
$Logic({
    title: '查询用户名',
    description: '根据用户ID查询用户名',
    directory: 'permission_center(权限中心)',
    returnDescription: '对应的用户名，未找到时返回空字符串',
})
export function LcapGetUserNameByUserId(
    /** 要查询的用户唯一标识 */
    userId: String,
): String {
    let search: List<{ lcapUser: app.dataSources.defaultDS.entities.LcapUser }>;
    let result: String = '';

    if (nasl.util.HasValue(userId)) {
        search = FROM(app.dataSources.defaultDS.entities.LcapUserEntity, LcapUser => $()
            .WHERE(LcapUser.userId == userId)
            .SELECT({ lcapUser: LcapUser }));

        if (nasl.util.HasValue(search)) {
            result = nasl.util.ListHead(search).lcapUser.userName;
        }
    }

    return result;
}
</file>

> **使用场景**：
> - 根据用户ID获取用户名（如获取直属主管姓名：`app.logics.LcapGetUserNameByUserId(item.lcapUser.directLeaderId)`）
> - 在用户列表等场景中显示关联用户的姓名

#### 获取用户名列表 LcapGetUserNameList

> **服务端逻辑**：获取所有用户名称并转小写，若传入 userName 且已在列表中则加入原值（编辑场景），去重后用于唯一性校验

<file path="app.logics.LcapGetUserNameList.ts">
$Logic({
    title: '获取所有用户名称',
    description: '获取去重后的用户名列表，编辑场景时包含当前用户名原值',
    directory: 'permission_center(权限中心)',
    returnDescription: '去重后的用户名列表（小写），编辑场景时包含当前用户名原值',
})
export function LcapGetUserNameList(
    /** 编辑场景时传入当前用户名，用于将原值加入结果以通过唯一性校验 */
    userName: String,
): List<String> {
    let search: List<{ lcapUser: app.dataSources.defaultDS.entities.LcapUser }>;
    let result;
    search = FROM(app.dataSources.defaultDS.entities.LcapUserEntity, LcapUser => $()
    .SELECT({
        lcapUser: LcapUser,
    }));
    if (nasl.util.HasValue(search)) {
        result = nasl.util.ListTransform(search, (item: { lcapUser: app.dataSources.defaultDS.entities.LcapUser }) => item.lcapUser.userName);
    } else {
        result = nasl.util.New<List<String>>();
    }
    result = nasl.util.ListTransform(result, (item: String) => nasl.util.ToLower(item));
    if (nasl.util.HasValue(userName)) {
        if (nasl.util.Contains(result, nasl.util.ToLower(userName))) {
            nasl.util.Add(result, userName);
        } else {
        }
    } else {
    }
    nasl.util.ListDistinct(result);
    return result;
}
</file>

#### 加载用户管理直属主管选择列表 LcapLoadUserManagementSelect

> **服务端逻辑**：用户管理直属领导选择器数据；有 userId 时排除当前用户并按 name 模糊筛选，否则按 name 筛选

<file path="app.logics.LcapLoadUserManagementSelect.ts">
$Logic({
    title: '直属领导选择器',
    description: '用户管理直属领导选择器数据',
    directory: 'permission_center(权限中心)',
    returnDescription: '符合筛选条件的用户列表，用于直属主管下拉选择',
})
export function LcapLoadUserManagementSelect(
    /** 当前编辑用户的 userId，有值时排除该用户自身 */
    userId: String,
    /** 用户名模糊搜索关键词 */
    name: String,
): List<{ lcapUser: app.dataSources.defaultDS.entities.LcapUser }> {
    let result;
    if (nasl.util.HasValue(userId)) {
        result = FROM(app.dataSources.defaultDS.entities.LcapUserEntity, LcapUser => $()
        .WHERE((!((LcapUser.userId == userId))) && (LIKE(LcapUser.userName, name)))
        .SELECT({
            lcapUser: LcapUser,
        })
        .ORDER_BY((resultItem) => [[LcapUser.createdTime, 'ASC'], [LcapUser.id, 'ASC']]));
    } else {
        result = FROM(app.dataSources.defaultDS.entities.LcapUserEntity, LcapUser => $()
        .WHERE(LIKE(LcapUser.userName, name))
        .SELECT({
            lcapUser: LcapUser,
        })
        .ORDER_BY((resultItem) => [[LcapUser.id, 'ASC']]));
    }
    return result;
}
</file>

#### 根据用户ID列表获取用户 LcapGetUserByUserIds

<file path="app.logics.LcapGetUserByUserIds.ts">
$Logic({
    title: '查询用户信息',
    description: '根据用户ID查询用户信息',
    directory: 'permission_center(权限中心)',
    returnDescription: '对应 userId 列表中的用户实体列表，未找到时返回空列表',
})
export function LcapGetUserByUserIds(
    /** 要查询的用户唯一标识列表 */
    userIds: List<String>,
): List<app.dataSources.defaultDS.entities.LcapUser> {
    let search: List<{ lcapUser: app.dataSources.defaultDS.entities.LcapUser }>;
    let result: List<app.dataSources.defaultDS.entities.LcapUser>;
    if (nasl.util.HasValue(userIds)) {
        search = FROM(app.dataSources.defaultDS.entities.LcapUserEntity, LcapUser => $()
        .WHERE(IN(LcapUser.userId, userIds))
        .SELECT({
            lcapUser: LcapUser,
        }));
        if (nasl.util.HasValue(search)) {
            result = nasl.util.ListTransform(search, (item: { lcapUser: app.dataSources.defaultDS.entities.LcapUser }) => item.lcapUser);
        } else {
            result = nasl.util.New<List<app.dataSources.defaultDS.entities.LcapUser>>();
        }
    } else {
        result = nasl.util.New<List<app.dataSources.defaultDS.entities.LcapUser>>();
    }
    return result;
}
</file>
