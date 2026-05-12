## 当前用户、nasl.auth、角色定义与绑定、端侧约定与 API

> **适用场景**：需要展示或校验「当前登录用户」、退出登录、前端按资源路径做权限判断时使用；不限于权限中心（KE04）。

> **关键要点**：`nasl.auth.*` 为内置 API；**视图**用 `nasl.auth.userInfo`，**服务端 Logic** 用 `app.backend.variables.currentUser` 或 `nasl.auth.getCurrentUser()`；禁止跨端混用。

---

### 端侧约定：在哪里取用户

| 运行位置 | 正确方式 | 禁止 |
|----------|----------|------|
| **视图（页面 TSX）**、视图内事件 / 表达式 | `nasl.auth.userInfo`（及 `.UserName` 等字段） | `app.backend.variables.currentUser`（仅服务端可用） |
| **服务端逻辑（`app.logics.*`）** | `app.backend.variables.currentUser` 或 `nasl.auth.getCurrentUser()` | `nasl.auth.userInfo`（前端变量，Logic 中不可用，会运行时错误） |
| **视图内调用 `app.logics.xxx()`** | 逻辑体内仍按**服务端**规则取用户 | 在 Logic 内使用 `userInfo` |

### 服务端：`app.backend.variables.currentUser`

| 属性 | 类型 | 说明 |
|------|------|------|
| `app.backend.variables.currentUser.userId` | `String` | 当前用户唯一标识 |
| `app.backend.variables.currentUser.userName` | `String` | 当前用户名 |

```naturalts
// 方式1：直接访问（推荐）
if (nasl.util.HasValue(app.backend.variables.currentUser.userId)) {
    let userId = app.backend.variables.currentUser.userId;
    let userName = app.backend.variables.currentUser.userName;
}

// 方式2：完整用户对象
let currentUser = nasl.auth.getCurrentUser();

// 错误：禁止在服务端 Logic 中使用前端变量
// let userName = nasl.auth.userInfo.UserName;
```

### 前端 API（仅限视图 / 事件）

| API | 功能 | 示例场景 |
|-----|------|----------|
| `nasl.auth.logout()` | 退出登录 | 用户点击「安全退出」 |
| `nasl.auth.hasAuth(authPath)` | 检查是否拥有某资源路径对应权限 | 按钮显隐、菜单项、操作列是否展示 |
| `nasl.auth.userInfo` | 当前用户信息对象 | 头像、昵称等 |
| `nasl.auth.userInfo.UserName` | 当前用户名 | 顶栏展示 |

#### `nasl.auth.hasAuth(authPath)` 说明（详表）

| 项目 | 说明 |
|------|------|
| **参数 `authPath`** | 资源路径字符串，需与系统中**资源/权限配置**里登记的路径一致（如某页面路由、某后端接口路径等；具体以应用内资源上报与权限配置为准）。 |
| **返回值** | `Boolean`：`true` 表示当前用户对应该路径的资源有权限，`false` 表示无权限。 |
| **调用位置** | **仅**视图或视图内事件 / 表达式；不可在服务端 Logic 中当作前端 API 调用（服务端鉴权需在 Logic / 接口层另行处理）。 |
| **典型用法** | 控制 `ElButton` 是否渲染或 `disabled`、侧边菜单项是否展示、表格行内「删除」等敏感操作是否出现。 |
| **注意** | 需已登录且权限数据已加载；无权限场景常与 `auth: true` 页面、权限中心数据模型配合使用，完整 RBAC 示例见 nasl-book/KE04-example-permission--auth-and-rbac.md。 |

### 服务端 API（仅限 Logic）

| API | 功能 | 示例场景 |
|-----|------|----------|
| `nasl.auth.getCurrentUser()` | 获取当前请求用户对象 | 记录操作人、业务审计 |
| `nasl.auth.generateUserId(userName, source)` | 生成用户唯一标识 | 用户体系（常与登录注册一起使用） |
| `nasl.auth.validatePassword(plainText, hashedText)` | 密码校验（内置哈希比对） | 登录验证 |
| `nasl.auth.encryptPassword(password)` | 密码加密 | 注册 / 修改密码 |

> **密码与登录链路**：`validatePassword` / `encryptPassword` 的强制用法及 Token 创建等，见 nasl-book/KE04-example-permission--auth-and-rbac.md、nasl-book/KE04-example-permission--logic-auth-and-user.md。

### 与扩展库 `lcap_auth` 的关系

前端展示当前用户用 `nasl.auth.userInfo` 即可，**无需**在视图里手动调用 `extensions.lcap_auth.logics.getUser()`（解析 Token 由系统处理）。Token 创建等见 nasl-book/KE04-example-permission--auth-and-rbac.md 中「lcap_auth 依赖库」。

---

### 角色（Roles）

#### app.roles.json

应用的角色列表存储在 `app.roles.json` 文件中，格式为对象数组，每个对象包含：
- `name`：角色唯一标识符（字符串，必填）
- `title`：角色标题（字符串，可选）
- `description`：角色描述（字符串，可选）

```json
[
  { "name": "DEV-AdminRole", "title": "管理员", "description": "系统内置管理员角色" },
  { "name": "manager", "title": "运营经理", "description": "负责运营管理" },
  { "name": "viewer", "title": "只读访客", "description": "仅查看权限" }
]
```

### 绑定角色（Bind Roles）

#### View.bindRoles

在 View 装饰器中：

- `auth: false` 表示该页面不需要鉴权，所有用户都可以访问。
- `auth: true` 表示该页面需要鉴权。
- `bindRoles` 声明哪些角色可以访问该页面，角色名取自 `app.roles.json` 中定义的 `name`，须配合 `auth: true` 使用。
- `bindRoles` 会自动控制路由访问。禁止你自行写逻辑做鉴权处理。
- 固定要有超级管理员角色 "DEV-AdminRole"。

```naturalts
$View({
  title: "首页",
  description: "系统首页，展示核心数据概览",
  auth: true,
  isIndex: true,
  bindRoles: ["DEV-AdminRole", "manager"],
})
export function HomePage() { ... }
```

#### ViewElement.$bindRoles

在 JSX 组件上：
- `$auth` 不设置，表示该组件不需要鉴权，所有用户都可以看到。
- `$auth={true}` 表示该组件需要鉴权。
- `$bindRoles` 声明哪些角色可以看到该组件，角色名取自 `app.roles.json` 中定义的 `name`，须配合 `$auth={true}` 使用。
- `$bindRoles` 会自动控制组件的显隐。禁止你自行写逻辑、$if 做鉴权处理。
- 固定要有超级管理员角色 "DEV-AdminRole"。

```tsx
<ElText ref="el_text_1"
  $auth={true}
  $bindRoles={["DEV-AdminRole", "manager"]}
  text="仅特定角色可见的内容" />
```

### 逻辑中关于角色的处理（Handle Roles in Logic）

<attention>
- `app.backend.variables.currentUser` 与 `httpRequest`、`httpResponse` 一样为服务端只读全局变量，不可赋值，只可读；概要见 nasl-book/K003-nasl--global-variables.md。
- 依赖登录态时，建议先用 `nasl.util.HasValue(...)` 判断用户已登录再使用 `userId` / `userName`。
- 页面需 `auth: true` 时，框架才会按登录态解析用户；`auth: false` 的页面不应假定 `userInfo` 有效。路由约定见 nasl-book/K007-frontend-view--plan-and-routes.md。
- `DEV-AdminRole` 是系统内置管理员角色，受系统保护，不可删除。
- `name` 为角色唯一标识，不可重复，命名建议使用英文字母、数字和中划线。
- `title` 和 `description` 为空或缺省时不触发更新，建议填写以增强可读性。
- 禁止在页面中自行做鉴权处理，统一用页面 auth, bindRoles 和组件的 $auth, $bindRoles 配置即可。NASL 已自动支持了角色和权限处理。
- 固定要有超级管理员角色 "DEV-AdminRole"。一定要保证所有业务功能该角色都能使用。
- 不要因为鉴权自己组装和动态加载 Menu 等列表！！只要配置 ElMenuItem 等组件的 $auth, $bindRoles 即可。
- NASL 中自动做了角色和权限处理，业务逻辑中禁止处理角色和权限，不需要鉴权。
- lcap 开头的逻辑、针对 LcapRole 等实体操作的除外，按规范编写。
- 数据范围等需按角色分支、且逻辑中对 lcapRole.name、roleNames 等做字符串比较时（与逻辑文件名是否 lcap 开头无关）：比较所用字符串须取自 app.roles.json 中定义的 name；禁止用 title 或 name 集合外的字符串参与比对。仅约束比对取值，非自造鉴权；否则条件恒假，易出现列表无数据、审批不可见。
- 如果不小心做了鉴权，固定超级管理员角色为 "DEV-AdminRole"。一定要保证所有业务功能该角色都能使用。
- 不要因为鉴权自己组装和动态加载 Menu 等列表！！NASL 的页面上可以快速配置，你不用管！
</attention>

<reference>
- **全局变量（含 currentUser）**：请参考 nasl-book/K003-nasl--global-variables.md
- **NASL 逻辑基础**：请参考 nasl-book/K004-backend-logic--basic.md
- **路由与 auth**：请参考 nasl-book/K007-frontend-view--plan-and-routes.md
- **前端视图**：请参考 nasl-book/K008-frontend-view.md
</reference>
