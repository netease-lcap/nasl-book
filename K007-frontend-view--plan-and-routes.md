## 前端页面 - 规划和路由

本章节主要介绍如何将业务需求规划拆解为页面任务，以及如何规划页面路由。

该路由文件 json 请放在 `src/routes.json` 文件中，该文件不用于编译，仅用于记录和参考页面路由。

```ts
interface Route {
    levels: string[],
    type: 'layout' | 'crud' | 'overview_with_chart' | 'list' | 'form' | 'detail' | 'router_container' | 'other';
    description: string,
    isIndex?: boolean,
    auth?: boolean,
    path: string,
    params?: string, // 页面参数
}
```

return type 为 Route[]

<attention-block>
- 顶层页面建议都用 layout 类型布局，如 /dashboard, /index, /home 等
- 注意：最后一级是页面粒度，不要细化到页面中某个功能粒度
- 注意：跨层级的页面之间一定要用 router_container 占位，它的内容是`<ElRouterView></ElRouterView>`，但它可以添加 $View 的元数据
- 注意：页面路径只允许用下划线，不允许用中划线！！
- isIndex 表示默认跳转页，既可以在顶层路由给某个页面指定为首页，也可以在某一级子页面中指定为默认的子页面。每一级最多有一个 isIndex 设置为 true 即可

- 页面 params 为一段字符串，格式为：(参数名: 参数类型, 参数名?: 参数类型, 参数名: 参数类型 = 默认值, ...)，与 TS 的函数参数括号内的一致，参数类型为：Integer, Decimal, String, Boolean, Date, Time, DateTime，List<T>, Map<K, V>
  - 如：(aaa: Integer, bbb: Boolean, ccc: String = 'Hello')
  - 注意：默认值只支持字面量，不支持表达式。
  - 注意：可选参数和有默认值的参数放在最后。
  - 注意：参数名不能与 JS、TS 和 Java 的关键字冲突。
</attention-block>

例如：按需求拆分页面粒度：

```json
[
    { "levels": ["学生管理系统"], "type": "layout", "isIndex": true, "auth": true, "path": "/dashboard", "description": "顶层布局" },
    { "levels": ["学生管理系统", "学生管理"], "type": "router_container", "isIndex": true, "auth": true, "path": "/dashboard/student", "description": "跨层级占位的页面容器" },
    { "levels": ["学生管理系统", "学生管理", "学生信息管理"], "type": "crud", "isIndex": true, "auth": true, "path": "/dashboard/student/management", "params": "(studentId: Integer)", "description": "页面的具体描述" },
    { "levels": ["学生管理系统", "学生管理", "学生课程管理"], "type": "crud", "auth": true, "path": "/dashboard/student/course", "params": "(studentId: Integer)", "description": "页面的具体描述" },
    { "levels": ["学生管理系统", "学生管理", "学生课程管理", "学生选课"], "type": "form", "auth": true, "path": "/dashboard/student/course/select", "params": "(studentId: Integer, autoSubmit: Boolean = true)", "description": "页面的具体描述" },
    { "levels": ["学生管理系统", "学生管理", "学生成绩管理"], "type": "router_container", "auth": true, "path": "/dashboard/student/achievement", "description": "跨层级占位的页面容器" },
    { "levels": ["学生管理系统", "学生管理", "学生成绩管理", "学生成绩总览"], "type": "overview_with_chart", "isIndex": true, "auth": true, "path": "/dashboard/student/achievement/overview", "params": "(studentId: Integer)", "description": "页面的具体描述" },
    { "levels": ["学生管理系统", "学生管理", "学生考勤查看"], "type": "detail", "auth": true, "path": "/dashboard/student/attendance", "params": "(studentId: Integer)", "description": "页面的具体描述" },
    { "levels": ["学生管理系统", "教师管理"], "type": "router_container", "auth": true, "path": "/dashboard/teacher", "description": "跨层级占位的页面容器" },
    { "levels": ["学生管理系统", "教师管理", "教师信息管理"], "type": "crud", "isIndex": true, "auth": true, "path": "/dashboard/teacher/management", "params": "(teacherId: Integer)", "description": "页面的具体描述" }
]
```

```json
[
    { "levels": ["招聘首页"], "type": "layout", "isIndex": true, "auth": false, "path": "/index", "description": "页面的具体描述" },
    { "levels": ["招聘首页", "岗位列表页"], "type": "crud", "auth": false, "path": "/index/list", "description": "页面的具体描述" },
    { "levels": ["招聘首页", "岗位详情页"], "type": "crud", "auth": false, "path": "/index/detail", "params": "(positionId: Integer)", "description": "页面的具体描述" },
    { "levels": ["招聘首页", "投递简历"], "type": "crud", "auth": true, "path": "/index/submit", "params": "(positionId: Integer, isSpecial: Boolean = false)", "description": "页面的具体描述" },
    { "levels": ["招聘后台"], "type": "layout", "auth": true, "path": "/dashboard", "description": "页面的具体描述" },
    { "levels": ["招聘后台", "岗位管理"], "type": "layout", "auth": true, "path": "/dashboard/position", "description": "页面的具体描述" },
    { "levels": ["招聘后台", "岗位管理", "岗位列表页"], "type": "crud", "auth": true, "path": "/dashboard/position/list", "description": "页面的具体描述" },
    { "levels": ["招聘后台", "岗位管理", "岗位详情页"], "type": "crud", "auth": true, "path": "/dashboard/position/detail", "params": "(positionId: Integer)", "description": "页面的具体描述" },
    { "levels": ["招聘后台", "岗位管理", "岗位编辑页"], "type": "crud", "auth": true, "path": "/dashboard/position/edit", "params": "(positionId: Integer)", "description": "页面的具体描述" },
    { "levels": ["招聘后台", "招聘管理"], "type": "layout", "auth": true, "path": "/dashboard/recruitment", "description": "页面的具体描述" },
    { "levels": ["招聘后台", "招聘管理", "招聘列表页"], "type": "crud", "auth": true, "path": "/dashboard/recruitment/list", "description": "页面的具体描述" },
    { "levels": ["招聘后台", "招聘管理", "招聘详情页"], "type": "crud", "auth": true, "path": "/dashboard/recruitment/detail", "params": "(recruitmentId: Integer)", "description": "页面的具体描述" },
]
```

例如：帮我补充侧边栏xxx的图标：
```json
[
    { "levels": ["学生管理系统"], "type": "layout", "isIndex": true, "auth": true, "path": "/dashboard", "description": "顶层布局" },
]
```

例如：判断无任务需要执行，返回空数组即可：

```json
[]
```

<attention>
-【特别注意】页面名等取名，不要与以下关键字冲突：
  - JS、TS 和 Java 的关键字，如 package, import, class, constructor 等等
NASL 关键字请参考 nasl-book/K001-nasl--keywords.md 文件
  - 页面额外不能叫：report,download,upload,gw,gateway,getCustomConfig,getCurrentIp,config,tenantExpiration
</attention>

<preference>
- 先判断是 toC 应用为主还是 toB 应用为主，根据情况再设计页面。也可能对用户侧和管理侧的页面都有。
- 如果是 toB 应用，CRUD 倾向于放在一个页面中，编辑用弹窗，列表用表格。
- auth 表示该页面是否需要认证与权限。无需登录的页面（登录页、注册页、首页、某些活动页等）设置为 false，需要登录的页面设置为 true。
- 父页面的 auth 设置为 true 时，子页面一定要设置为 true。但父页面设置为 false 时，子页面可以设置为 true 或 false。
- `auth: true` 的页面才可依赖 `nasl.auth.userInfo` 等登录态；端侧如何取当前用户见 nasl-book/K011-nasl--current-user-and-nasl-auth.md。
- 页面名、逻辑名、变量名等不要叫 dynamic, length，与关键字冲突。
</preference>
