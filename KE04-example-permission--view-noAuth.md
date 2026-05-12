# 无权限页 noAuth

> 本文档是 KE04-example-permission--auth-and-rbac.md 的拆分文件

<attention-block>
- **示例代码来源**：下文示例代码均从官方示例中抽取。
- **复用原则**：生成无权限页或权限相关页面时若有疑问，应优先直接复用本示例中的写法（变量命名、API 调用顺序、组件配置等），避免自行发挥。
</attention-block>

---

### 无权限页 noAuth

> **前端视图**：`auth: false` 无需登录，当用户访问无权限资源时展示的 401 提示页，提供「重新登录」「返回首页」入口。

#### 关键配置

| 配置项 | 说明 | 示例场景 |
|--------|------|----------|
| `auth: false` | 页面无需登录即可访问，未授权用户也可看到本页 | 无权限提示页 |
| 图片 `src` | **默认使用**：`/assets/error-code.svg`，无权限页示意图 | ElImage 组件 |
| `nasl.ui.destination(..., login)` | 跳转到登录页 | 重新登录按钮 |
| `nasl.ui.gotoLink('/', undefined)` | 跳转首页 | 返回首页按钮 |

<attention-block>
- **图片地址**：无权限页中的示意图片**默认使用** `/assets/error-code.svg`，生成或复用本页时请勿替换为其他路径。
- **何时生成**：当需求或应用架构涉及权限功能（登录、用户/角色/权限/部门管理等）时，须自动包含无权限页，与登录页、权限中心布局等一并纳入业务模块与研发任务。
- **展示时机**：通常由路由或权限中间件在检测到用户访问无权限资源时跳转至本页；`auth: false` 确保未登录用户也能看到提示并选择重新登录或回首页。
- **按钮跳转**：「重新登录」使用 `nasl.ui.destination(app.frontendTypes.pc.frontends.pc.views.login)`；「返回首页」使用 `nasl.ui.gotoLink('/', undefined)`。
</attention-block>

#### 代码示例

<file path="app.frontendTypes.pc.frontends.pc.views.noAuth.tsx">
$View({
    title: '无权限页面',
    description: '用户无权访问时的提示页面',
    auth: false,
    isIndex: false,
})
export function noAuth() {

    return <ElFlex ref="el_flex_1"
        mode="flex"
        direction="vertical"
        alignment="center"
        wrap={false}
        justify="center"
        gutter={16}
        style="height:100vh;">
        <ElImage ref="el_image_2"
            src="/assets/error-code.svg"
            fit="cover"
            style="width:240px;" />
        <ElText ref="el_text_1"
            text="401"
            style="font-size:64px;color:#333;padding-bottom:20px;font-weight:bold;" />
        <ElText ref="el_text_2"
            text="你没有访问该页面的权限"
            style="font-weight:bold;font-size:20px;color:#999;" />
        <ElFlex ref="el_flex_2"
            direction="horizontal"
            mode="flex"
            justify="start"
            alignment="center"
            wrap={false}>
            <ElButton ref="el_button_1"
                text="重新登录"
                round={true}
                type="primary"
                onClick={function click(event) {
                    nasl.ui.destination(app.frontendTypes.pc.frontends.pc.views.login);
                    return;
                }}
                style="padding-left:24px;padding-right:24px;" />
            <ElButton ref="el_button_2"
                text="返回首页"
                round={true}
                type=""
                onClick={function click(event) {
                    nasl.ui.gotoLink('/', undefined);
                    return;
                }}
                style="padding-left:24px;padding-right:24px;" />
        </ElFlex>
    </ElFlex>
}
</file>
