# 权限中心 - 登录认证与 RBAC 权限管理示例

> **适用场景识别**：当项目需求涉及"登录"、"认证"、"鉴权"、"无权限"、"权限管理"、"用户管理"、"角色管理"、"部门管理"等功能时，应参考本文档。

> **生成要点**：所有实体、枚举、结构体、逻辑均需添加 `directory: 'permission_center(权限中心)'`

<attention-block>
- **示例代码与复用**：本系列文档（含拆分的各视图文档）中的示例代码均从官方示例中抽取；生成权限相关页面时若有疑问，应优先直接复用对应视图文档中的示例写法（变量命名、API 调用顺序、组件配置等），避免自行发挥。
- **数据模型**：本文档中已标注 `generationRule: 'auto'` 的实体属性须严格保持一致，不得删改或省略。
</attention-block>

## 目录

- [核心概念](#核心概念)
- [nasl.auth 内置 API](#naslauth-内置-api)
- [lcap_auth 依赖库](#lcap_auth-依赖库)
- [数据模型](#数据模型)
- [枚举与结构体](#枚举与结构体)
- [核心逻辑](#核心逻辑)
- [核心页面](#核心页面)
- [生成模式](#生成模式)
- [使用指南](#使用指南)

---

## 核心概念

### RBAC 权限模型

```text
用户 (User) ──关联──> 角色 (Role) ──关联──> 权限 (Permission) ──关联──> 资源 (Resource)
     │
     └── 部门 (Department)
```

### 核心实体关系

| 映射表 | 关系说明 |
|--------|----------|
| `LcapUserRoleMapping` | 用户-角色多对多 |
| `LcapRolePerMapping` | 角色-权限多对多 |
| `LcapPerResMapping` | 权限-资源多对多 |
| `LcapUserDeptMapping` | 用户-部门多对多 |

---

## nasl.auth 内置 API

> **系统内置**：`nasl.auth.*` 是 NASL 框架内置 API，无需引入依赖库。
> **通用说明**（视图与服务端如何获取当前用户、`hasAuth` 参数与详表、前后端 API 速查）：请参考 [K011-当前用户与 nasl.auth](./K011-nasl--current-user-and-nasl-auth.md)。

<attention-block>
**密码校验规范**（登录、注册、修改密码等场景）：
- **必须使用** `nasl.auth.validatePassword(plainText, hashedText)` 进行密码校验
- 该方法内置了加解密逻辑，会自动处理密码的哈希比对
- **禁止**使用简单对比密码明文是否一致的方式（如 `plainText == hashedText`）
- 密码在数据库中通常以哈希形式存储，直接对比明文会导致校验失败
</attention-block>

---

## lcap_auth 依赖库

> **依赖库**：`lcap_auth` 是通用基础依赖库，已默认引入，命名空间使用方式 `extensions.lcap_auth.*`。

### Token 管理 API（仅限 Logic）

| API | 功能 | 调用时机 |
|-----|------|----------|
| `extensions.lcap_auth.logics.createToken(user)` | 创建 Token | 登录成功后 |
| `extensions.lcap_auth.logics.getUser()` | 解析 Token | 系统自动调用 |
| `extensions.lcap_auth.logics.removeToken()` | 清除 Token | 系统自动调用 |

> **说明**：前端通过 `nasl.auth.userInfo` 即可获取当前用户，无需手动调用 `getUser()`。端侧约定见 [K011](./K011-nasl--current-user-and-nasl-auth.md)。

### LCAPUser 结构体

<file path="extensions.lcap_auth.ts">
export namespace structures {
    @Structure({
        title: 'System built in generic class LCAPUser',
        description: '系统内置用户结构体，包含用户名、手机号、邮箱等基本信息',
    })
    export class LCAPUser {
        userId: String;
        userName: String;
        displayName: String;
        extensionInfos: Map<String, String>;
    }
}
</file>

### 认证流程

```text
登录：用户输入 → validatePassword → 成功 → createToken → 跳转首页
认证：访问页面 → 解析 Token → 有效 → 正常访问
                           → 无效 → auth:true → 跳转登录页
```

---

## 数据模型

> **实体属性**：带 `generationRule: 'auto'` 的属性见文档开头约定。

### 核心实体

#### 用户实体 LcapUser

> 实体名称和默认字段不允许改动，可新增自定义字段

<file path="app.dataSources.defaultDS.entities.LcapUser.ts">
@Entity({
    title: '制品应用的用户实体',
    description: '实体名称不允许改动，默认生成的字段不允许改动，可新增自定义字段',
    directory: 'permission_center(权限中心)'
})
export class LcapUser {
    @EntityProperty({
        title: '主键',
        primaryKey: true,
        required: true,
        generationRule: 'auto'
    })
    id: Integer;

    @EntityProperty({ title: '创建时间', generationRule: 'auto' })
    createdTime: DateTime;

    @EntityProperty({ title: '更新时间', generationRule: 'auto' })
    updatedTime: DateTime;

    @EntityProperty({
        title: '用户ID',
        description: '第三方登录方式唯一id；普通登录使用userName+source作为userId',
        required: true,
        generationRule: 'auto'
    })
    userId: String;

    @EntityProperty({
        title: '用户名',
        description: '普通登录用户名，类似账号的概念',
        required: true,
        generationRule: 'auto'
    })
    userName: String;

    @EntityProperty({
        title: '登录密码',
        description: '普通登录密码，密码建议加密存储。第三方登录不会存储密码',
        generationRule: 'auto'
    })
    password: String;

    @EntityProperty({ title: '手机号', generationRule: 'auto' })
    phone: String;

    @EntityProperty({ title: '邮箱', generationRule: 'auto' })
    email: String;

    @EntityProperty({
        title: '昵称',
        description: '展示的名称',
        generationRule: 'auto'
    })
    displayName: String;

    @EntityProperty({
        title: '状态',
        description: '标识当前用户的状态',
        generationRule: 'auto'
    })
    status: app.enums.UserStatusEnum = app.enums.UserStatusEnum['Normal'];

    @EntityProperty({
        title: '用户来源',
        description: '当前条用户数据来自哪个用户源，如普通登录、微信登录',
        required: true,
        generationRule: 'auto'
    })
    source: app.enums.UserSourceEnum = app.enums.UserSourceEnum['Normal'];

    @EntityProperty({ title: '直属主管', generationRule: 'auto' })
    directLeaderId: String;

    __IndexList() {
        return [{ userIdIndex: [this.userId] }];
    }
}
export const LcapUserEntity = createEntity<LcapUser>();
</file>

#### 角色实体 LcapRole

<file path="app.dataSources.defaultDS.entities.LcapRole.ts">
@Entity({
    title: '角色实体',
    description: '操作该表可完成角色管理。默认生成的字段不允许改动，可新增自定义字段',
    directory: 'permission_center(权限中心)'
})
export class LcapRole {
    @EntityProperty({ title: '主键', primaryKey: true, generationRule: 'auto' })
    id: Integer;

    @EntityProperty({ title: '创建时间', generationRule: 'auto' })
    createdTime: DateTime;

    @EntityProperty({ title: '更新时间', generationRule: 'auto' })
    updatedTime: DateTime;

    @EntityProperty({ title: '创建者', generationRule: 'auto' })
    createdBy: String;

    @EntityProperty({ title: '更新者', generationRule: 'auto' })
    updatedBy: String;

    @EntityProperty({ title: '唯一标识', generationRule: 'auto' })
    uuid: String;

    @EntityProperty({ title: '角色名称', required: true, generationRule: 'auto' })
    name: String;

    @EntityProperty({ title: '角色描述', generationRule: 'auto' })
    description: String;

    @EntityProperty({
        title: '角色状态',
        description: '可配置 true 启用，false 禁用',
        generationRule: 'auto'
    })
    roleStatus: Boolean = true;

    @EntityProperty({
        title: '是否可编辑',
        description:
            '系统字段：标识该角色是否允许在权限中心管理后台被编辑，以及是否允许在后台维护其与成员、功能权限等的关联。低代码 IDE 中新增的角色与 IDE 侧存在双向上报与同步机制，为避免与 IDE 配置冲突，此类角色在管理后台视为不可编辑（通常为 false）。制品应用内新增、或管理后台/Web 端直接创建的角色无上述 IDE 同步约束，可在管理后台正常编辑（通常为 true）。前端仅在「权限管理」「角色管理」拆分文档中约定的控件上使用该字段控制禁用或入口显隐，禁止在其它页面自行套用。',
        generationRule: 'auto'
    })
    editable: Boolean = true;
}
export const LcapRoleEntity = createEntity<LcapRole>();
</file>

#### 权限实体 LcapPermission

<file path="app.dataSources.defaultDS.entities.LcapPermission.ts">
@Entity({
    title: '权限实体',
    description: '新增角色的同时一般需要绑定角色对应的权限',
    directory: 'permission_center(权限中心)'
})
export class LcapPermission {
    @EntityProperty({ title: '主键', primaryKey: true, generationRule: 'auto' })
    id: Integer;

    @EntityProperty({ title: '创建时间', generationRule: 'auto' })
    createdTime: DateTime;

    @EntityProperty({ title: '更新时间', generationRule: 'auto' })
    updatedTime: DateTime;

    @EntityProperty({ title: '创建者', generationRule: 'auto' })
    createdBy: String;

    @EntityProperty({ title: '更新者', generationRule: 'auto' })
    updatedBy: String;

    @EntityProperty({ title: '唯一标识', generationRule: 'auto' })
    uuid: String;

    @EntityProperty({ title: '权限名称', required: true, generationRule: 'auto' })
    name: String;

    @EntityProperty({ title: '权限描述', generationRule: 'auto' })
    description: String;
}
export const LcapPermissionEntity = createEntity<LcapPermission>();
</file>

#### 资源实体 LcapResource

<file path="app.dataSources.defaultDS.entities.LcapResource.ts">
@Entity({
    title: '资源实体',
    description: '该表的数据是新建组件后，系统自动上报的。name字段对应资源路径',
    directory: 'permission_center(权限中心)'
})
export class LcapResource {
    @EntityProperty({ title: '主键', primaryKey: true, generationRule: 'auto' })
    id: Integer;

    @EntityProperty({ title: '创建时间', generationRule: 'auto' })
    createdTime: DateTime;

    @EntityProperty({ title: '更新时间', generationRule: 'auto' })
    updatedTime: DateTime;

    @EntityProperty({ title: '创建者', generationRule: 'auto' })
    createdBy: String;

    @EntityProperty({ title: '更新者', generationRule: 'auto' })
    updatedBy: String;

    @EntityProperty({ title: '唯一标识', generationRule: 'auto' })
    uuid: String;

    @EntityProperty({
        title: '资源名称',
        description: '资源路径，如 /test/api',
        required: true,
        generationRule: 'auto'
    })
    name: String;

    @EntityProperty({ title: '资源描述', generationRule: 'auto' })
    description: String;

    @EntityProperty({ title: '资源类型', generationRule: 'auto' })
    type: String;

    @EntityProperty({ title: '端标识', generationRule: 'auto' })
    clientType: String;
}
export const LcapResourceEntity = createEntity<LcapResource>();
</file>

#### 部门实体 LcapDepartment

<file path="app.dataSources.defaultDS.entities.LcapDepartment.ts">
@Entity({
    title: '部门实体',
    description: '新增部门的同时一般需要指定上一级部门。默认生成的字段不允许改动，可新增自定义字段',
    directory: 'permission_center(权限中心)'
})
export class LcapDepartment {
    @EntityProperty({ title: '主键', primaryKey: true, required: true, generationRule: 'auto' })
    id: Integer;

    @EntityProperty({ title: '创建时间', generationRule: 'auto' })
    createdTime: DateTime;

    @EntityProperty({ title: '更新时间', generationRule: 'auto' })
    updatedTime: DateTime;

    @EntityProperty({ title: '创建者', generationRule: 'auto' })
    createdBy: String;

    @EntityProperty({ title: '更新者', generationRule: 'auto' })
    updatedBy: String;

    @EntityProperty({ title: '部门名称', generationRule: 'auto' })
    name: String;

    @EntityProperty({ title: '部门标识', generationRule: 'auto' })
    deptId: String;

    @EntityProperty({ title: '父部门标识', generationRule: 'auto' })
    parentDeptId: String;

    __IndexList() {
        return [{ deptIdIndex: [this.deptId] }];
    }
}
export const LcapDepartmentEntity = createEntity<LcapDepartment>();
</file>

### 映射实体

#### 用户-角色映射 LcapUserRoleMapping

<file path="app.dataSources.defaultDS.entities.LcapUserRoleMapping.ts">
@Entity({
    title: '用户与角色关联实体',
    description: '操作该表可完成为角色添加成员、移除角色成员等',
    directory: 'permission_center(权限中心)'
})
export class LcapUserRoleMapping {
    @EntityProperty({ title: '主键', primaryKey: true, generationRule: 'auto' })
    id: Integer;

    @EntityProperty({ title: '创建时间', generationRule: 'auto' })
    createdTime: DateTime;

    @EntityProperty({ title: '更新时间', generationRule: 'auto' })
    updatedTime: DateTime;

    @EntityProperty({ title: '创建者', generationRule: 'auto' })
    createdBy: String;

    @EntityProperty({ title: '更新者', generationRule: 'auto' })
    updatedBy: String;

    @EntityProperty({ title: '用户唯一ID', required: true, generationRule: 'auto' })
    @EntityRelation<app.dataSources.defaultDS.entities.LcapUser['userId']>('CASCADE')
    userId: String;

    @EntityProperty({ title: '角色唯一ID', required: true, generationRule: 'auto' })
    @EntityRelation<app.dataSources.defaultDS.entities.LcapRole['id']>('CASCADE')
    roleId: Integer;

    @EntityProperty({ title: '用户名', generationRule: 'auto' })
    userName: String;

    @EntityProperty({ title: '用户来源', generationRule: 'auto' })
    source: String;
}
export const LcapUserRoleMappingEntity = createEntity<LcapUserRoleMapping>();
</file>

#### 角色-权限映射 LcapRolePerMapping

<file path="app.dataSources.defaultDS.entities.LcapRolePerMapping.ts">
@Entity({
    title: '角色权限关联实体',
    description: '新增角色一般需要新增角色对应的权限',
    directory: 'permission_center(权限中心)'
})
export class LcapRolePerMapping {
    @EntityProperty({ title: '主键', primaryKey: true, generationRule: 'auto' })
    id: Integer;

    @EntityProperty({ title: '创建时间', generationRule: 'auto' })
    createdTime: DateTime;

    @EntityProperty({ title: '更新时间', generationRule: 'auto' })
    updatedTime: DateTime;

    @EntityProperty({ title: '创建者', generationRule: 'auto' })
    createdBy: String;

    @EntityProperty({ title: '更新者', generationRule: 'auto' })
    updatedBy: String;

    @EntityProperty({ title: '角色唯一ID', required: true, generationRule: 'auto' })
    @EntityRelation<app.dataSources.defaultDS.entities.LcapRole['id']>('CASCADE')
    roleId: Integer;

    @EntityProperty({ title: '权限唯一ID', required: true, generationRule: 'auto' })
    @EntityRelation<app.dataSources.defaultDS.entities.LcapPermission['id']>('CASCADE')
    permissionId: Integer;
}
export const LcapRolePerMappingEntity = createEntity<LcapRolePerMapping>();
</file>

#### 权限-资源映射 LcapPerResMapping

<file path="app.dataSources.defaultDS.entities.LcapPerResMapping.ts">
@Entity({
    title: '权限与资源的关联实体',
    description: '一组权限会包含若干资源路径，权限对应角色。为角色绑定移除资源需操作该表',
    directory: 'permission_center(权限中心)'
})
export class LcapPerResMapping {
    @EntityProperty({ title: '主键', primaryKey: true, generationRule: 'auto' })
    id: Integer;

    @EntityProperty({ title: '创建时间', generationRule: 'auto' })
    createdTime: DateTime;

    @EntityProperty({ title: '更新时间', generationRule: 'auto' })
    updatedTime: DateTime;

    @EntityProperty({ title: '创建者', generationRule: 'auto' })
    createdBy: String;

    @EntityProperty({ title: '更新者', generationRule: 'auto' })
    updatedBy: String;

    @EntityProperty({ title: '权限唯一ID', required: true, generationRule: 'auto' })
    @EntityRelation<app.dataSources.defaultDS.entities.LcapPermission['id']>('CASCADE')
    permissionId: Integer;

    @EntityProperty({ title: '资源唯一ID', required: true, generationRule: 'auto' })
    @EntityRelation<app.dataSources.defaultDS.entities.LcapResource['id']>('CASCADE')
    resourceId: Integer;
}
export const LcapPerResMappingEntity = createEntity<LcapPerResMapping>();
</file>

#### 用户-部门映射 LcapUserDeptMapping

<file path="app.dataSources.defaultDS.entities.LcapUserDeptMapping.ts">
@Entity({
    title: '用户与部门关联实体',
    description: '操作该表可完成为部门添加用户、移除部门用户等',
    directory: 'permission_center(权限中心)'
})
export class LcapUserDeptMapping {
    @EntityProperty({ title: '主键', primaryKey: true, required: true, generationRule: 'auto' })
    id: Integer;

    @EntityProperty({ title: '创建时间', generationRule: 'auto' })
    createdTime: DateTime;

    @EntityProperty({ title: '更新时间', generationRule: 'auto' })
    updatedTime: DateTime;

    @EntityProperty({ title: '创建者', generationRule: 'auto' })
    createdBy: String;

    @EntityProperty({ title: '更新者', generationRule: 'auto' })
    updatedBy: String;

    @EntityProperty({ title: '用户ID', generationRule: 'auto' })
    @EntityRelation<app.dataSources.defaultDS.entities.LcapUser['userId']>('CASCADE')
    userId: String;

    @EntityProperty({ title: '部门标识', generationRule: 'auto' })
    @EntityRelation<app.dataSources.defaultDS.entities.LcapDepartment['deptId']>('CASCADE')
    deptId: String;

    @EntityProperty({ title: '是否是部门主管', description: '0否 1是', generationRule: 'auto' })
    isDeptLeader: Integer = 0;
}
export const LcapUserDeptMappingEntity = createEntity<LcapUserDeptMapping>();
</file>

---

## 枚举与结构体

### 枚举

<file path="app.enums.UserStatusEnum.ts">
@Enum({
    title: '用户状态',
    directory: 'permission_center(权限中心)',
})
export class UserStatusEnum extends BaseEnum<String> {
    static readonly Normal = new UserStatusEnum('Normal', '正常');
    static readonly Forbidden = new UserStatusEnum('Forbidden', '禁用');
}
</file>

<file path="app.enums.UserSourceEnum.ts">
@Enum({
    title: '用户来源',
    directory: 'permission_center(权限中心)',
})
export class UserSourceEnum extends BaseEnum<String> {
    static readonly Normal = new UserSourceEnum('Normal', '普通登录');
    static readonly OpenId = new UserSourceEnum('OpenId', 'OpenId');
}
</file>

---

## 核心逻辑

核心逻辑示例已按领域拆分为以下子文档，逻辑生成时会按需加载：

| 领域 | 子文档 | 主要被调用页面/场景 |
|------|--------|---------------------|
| 认证与用户 | [logic-auth-and-user](./KE04-example-permission--logic-auth-and-user.md) | 登录页、用户管理页 |
| 部门管理 | [logic-department](./KE04-example-permission--logic-department.md) | 部门管理页（LcapGetDeptList、LcapGetDept 等亦被用户管理等引用） |
| 角色管理 | [logic-role](./KE04-example-permission--logic-role.md) | 角色管理页 |
| 权限管理 | [logic-permission](./KE04-example-permission--logic-permission.md) | 权限管理页、鉴权(GetUserResources) |

<attention-block>
**权限中心逻辑命名**：文件名与导出函数名均以大写 `Lcap` 开头，与运行时解析一致。

| 规则 | 要求 |
|------|------|
| 必须 | 文件名如 `app.logics.LcapCreateRootDept.ts`，导出函数名如 `LcapCreateRootDept` |
| 禁止 | 小写 `lcap` 开头（如 `app.logics.lcapCreateRootDept.ts`），会导致运行时 ENOENT |
</attention-block>



## 核心页面

> **注意**：核心页面部分已拆分为独立文件，便于按需加载和优化 AI 生成效果。各页面文件位于 `nasl-book/KE04-example-permission--view-*.md`。

### 登录页 login

> 📄 完整内容请参考：[KE04-example-permission--view-login.md](./KE04-example-permission--view-login.md)

### 无权限页 noAuth

> 📄 完整内容请参考：[KE04-example-permission--view-noAuth.md](./KE04-example-permission--view-noAuth.md)

### 权限中心布局 permissionCenter

> 📄 完整内容请参考：[KE04-example-permission--view-permissionCenter.md](./KE04-example-permission--view-permissionCenter.md)

### 用户管理页 userManagement

> 📄 完整内容请参考：[KE04-example-permission--view-userManagement.md](./KE04-example-permission--view-userManagement.md)

### 部门管理页 departmentManagement

> 📄 完整内容请参考：[KE04-example-permission--view-departmentManagement.md](./KE04-example-permission--view-departmentManagement.md)

### 角色管理页 roleManagement

> 📄 完整内容请参考：[KE04-example-permission--view-roleManagement.md](./KE04-example-permission--view-roleManagement.md)

### 权限管理页 permissionManagement

> 📄 完整内容请参考：[KE04-example-permission--view-permissionManagement.md](./KE04-example-permission--view-permissionManagement.md)

## 生成模式

### 映射表生成模式

```typescript
@Entity({
    title: '关联实体',
    description: '多对多关联的中间表实体，需包含双方外键',
    directory: 'permission_center(权限中心)',
})
export class [Entity1][Entity2]Mapping {
    @EntityProperty({ title: '主键', primaryKey: true, generationRule: 'auto' }) id: Integer;
    @EntityProperty({ title: '创建时间', generationRule: 'auto' }) createdTime: DateTime;
    @EntityRelation<...>('CASCADE') [entity1]Id: [Type];
    @EntityRelation<...>('CASCADE') [entity2]Id: [Type];
}
```

### 批量操作逻辑模式

1. `nasl.util.HasValue()` 校验参数
2. `Entity.deleteBy()` 删除旧数据
3. `nasl.util.ListTransform()` + `Entity.batchCreate()` 批量创建

### 表格视图加载模式

1. `LEFT_JOIN` / `INNER_JOIN` 多表联查
2. `WHERE` + `LIKE` 模糊搜索
3. `PAGINATE()` 分页
4. `nasl.util.ListTransform()` 数据转换
5. 敏感字段设为 `null`

---

## 使用指南

### 场景识别关键词

- **认证**：登录、登出、认证、Token
- **无权限**：无权限、401、无权限页面、noAuth
- **用户**：用户管理、账号、密码重置
- **权限**：权限、鉴权、授权、RBAC
- **组织**：部门管理、组织架构

### 生成策略

| 需求 | 生成内容 |
|------|----------|
| 仅登录 | `LcapUser`、枚举、`LcapLoginNormal`、`login.tsx` |
| 完整权限 | 所有实体、映射表、逻辑和页面（含 登录页、无权限页、权限中心布局及子页面） |
| 部门管理 | 额外生成 `LcapDepartment`、`LcapUserDeptMapping` 及相关逻辑 |

### API 速查

> **nasl.auth**（含获取当前用户、`hasAuth` 详表、退出登录等）：见 [K011](./K011-nasl--current-user-and-nasl-auth.md) 与上文 [nasl.auth 内置 API](#naslauth-内置-api)。**密码校验/加密**规范见上文 `<attention-block>`。
> **lcap_auth**：见 [lcap_auth 依赖库](#lcap_auth-依赖库)。

**lcap_auth（需引入）**

| 场景 | API |
|------|-----|
| 服务端创建Token | `extensions.lcap_auth.logics.createToken(user)` |

### 视图权限配置

| 配置 | 说明 |
|------|------|
| `auth: false` | 无需登录（登录页、注册页、首页、某些活动页等） |
| `auth: true` | 需要登录 |
| `authDescription` | 权限描述 |

<reference>
- **当前用户与 nasl.auth（通用）**：请参考 nasl-book/K011-nasl--current-user-and-nasl-auth.md
- **NASL 基础类型**：请参考 nasl-book/K002-nasl--types.md
- **NASL 逻辑**：请参考 nasl-book/K004-backend-logic--basic.md
- **前端视图**：请参考 nasl-book/K008-frontend-view.md
- **表单验证**：请参考 nasl-book/K010-frontend-view--validation-rules-in-form.md
</reference>
