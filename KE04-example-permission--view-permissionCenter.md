# 权限中心布局 permissionCenter

> 本文档是 KE04-example-permission--auth-and-rbac.md 的拆分文件

<attention-block>
- **示例代码来源**：下文示例代码均从官方示例中抽取。
- **复用原则**：生成权限中心布局时若有疑问，应优先直接复用本示例中的写法（变量命名、API 调用顺序、组件配置等），避免自行发挥。
</attention-block>

---

### 权限中心布局 permissionCenter

> **前端视图**：权限中心布局页面，包含顶部导航栏和左侧菜单

<attention-block>
**必须确保样式细节完整，特别是图标、颜色、布局等**：生成权限中心布局页面时，必须严格按照以下关键细节实现，禁止遗漏样式细节。
</attention-block>

#### 关键细节

<attention-block>
- **$View**：`auth` 必须为 `true`；`authDescription` 建议与 title 一致。
- **顶部导航栏样式**：必须设置文字颜色、内边距，以及菜单相关的 CSS 变量（菜单背景与悬停/激活态由变量体现）：`--el-menu-bg-color`、`--el-menu-hover-text-color`、`--el-menu-hover-bg-color`、`--el-menu-active-color`
- **Logo 图标**：左侧必须使用 `ElImage` 组件显示 Logo，路径为 `/assets/lcap-logo-light.svg`，尺寸为 `28px x 28px`
- **用户头像图标**：右侧下拉菜单中必须使用 `ElImage` 组件显示用户头像，路径为 `/assets/avatar-default.svg`，尺寸为 `36px x 36px`
- **左侧菜单图标**：每个菜单项必须包含 `ElIcon` 组件，使用组件库内置图标名称：
  - 用户管理：`name="User"`
  - 部门管理：`name="OfficeBuilding"`
  - 角色管理：`name="Setting"`
  - 权限管理：`name="Key"`
- **布局结构**：使用 `ElMultiLayout` 嵌套结构，外层垂直布局，内层水平布局
- **顶部导航栏高度**：固定为 `60px`
- **左侧菜单宽度**：固定为 `200px`
- **右侧内容区样式**：必须设置背景色、内边距，高度 `calc(100vh - 60px)`，必须设置 `overflow: auto`
- **初始化逻辑**：`onCreated` 中必须调用 `LcapCreateRootDept()` 初始化数据
- **路由配置**：左侧菜单必须设置 `router={true}`，每个菜单项必须设置 `index` 和 `destination` 属性
- **菜单选择事件**：必须设置 `onSelect` 事件处理函数，更新 `page` 变量
- **退出登录功能**：右侧下拉菜单必须包含"安全退出"选项，调用 `nasl.auth.logout()`
- **用户名显示**：使用 `nasl.auth.userInfo.UserName` 显示当前用户名
</attention-block>

<file path="app.frontendTypes.pc.frontends.pc.views.permissionCenter.tsx">
$View({
    title: '权限中心',
    description: '权限中心导航页，包含角色、用户、部门和权限管理的统一入口',
    crumb: '权限中心',
    auth: true,  // 需要登录
    authDescription: '权限中心',
    isIndex: false,
})
export function permissionCenter() {
    let page: String;

    onCreated(function created() {
        app.logics.LcapCreateRootDept();
        return;
    })

    return <ElMultiLayout ref="el_multi_layout_1"
        direction="vertical"
        gutter={0}
        wrap={false}
        style="height:100vh; --custom-start: auto; overflow-y: hidden;">
        <ElMultiLayoutItem ref="el_multi_layout_item_1"
            gutter={0}
            style="height: 60px; width: 100%;">
            <ElMenu ref="el_menu_1"
                ellipsis={false}
                activeTextColor="#ffd04b"
                mode="horizontal"
                defaultActive="menu1"
                defaultOpeneds=""
                uniqueOpened={true}
                style="color:#fff;padding:0 20px;width:100%; --custom-start: auto; --el-menu-bg-color: var(--el-color-primary);--el-menu-hover-text-color: #fff;--el-menu-hover-bg-color: var(--el-color-primary-dark-2);--el-menu-active-color: #fff;flex-shrink:0;"
                slotRight={(current) => <ElDropdown ref="el_dropdown_3"
                    trigger="click"
                    splitButton={false}
                    maxHeight=""
                    slotItems={(current) => <ElDropdownItem ref="el_dropdown_item_7"
                        onClick={function click(event) {
                            nasl.auth.logout();
                            return;
                        }}>
                        <ElText ref="el_text_23"
                            text="安全退出" />
                    </ElDropdownItem>}>
                    <ElFlex ref="el_flex_1"
                        mode="flex"
                        alignment="center"
                        gutter={12}
                        style="color: #fff;cursor: pointer;flex: 1; justify-content: flex-end;height: 100%;">
                        <ElImage ref="el_image_1"
                            fit="cover"
                            src="/assets/avatar-default.svg"
                            style="width: 36px; height: 36px;" />
                        <ElText ref="el_text_1"
                            text={nasl.auth.userInfo.UserName} />
                    </ElFlex>
                </ElDropdown>}
                slotLeft={(current) => <ElFlex ref="el_flex_2"
                    mode="flex"
                    gutter={12}
                    alignment="center"
                    style="min-width: 160px; margin-right: 12px;height: 100%;">
                    <ElImage ref="el_image_2"
                        fit="cover"
                        src="/assets/lcap-logo-light.svg"
                        style="width: 28px; height: 28px;" />
                    <ElText ref="el_text_2"
                        text="权限中心"
                        size="large"
                        style="--custom-start: auto;" />
                </ElFlex>}>
            </ElMenu>
        </ElMultiLayoutItem>

        <ElMultiLayoutItem ref="el_multi_layout_item_2"
            gutter={0}
            style="width: 100%;">
            <ElMultiLayout ref="el_multi_layout_2"
                gutter={0}
                wrap={false}
                style="width: 100%;">
                <ElMultiLayoutItem ref="el_multi_layout_item_3"
                    gutter={0}
                    style="width: 200px">
                    <ElMenu ref="el_menu_3"
                        router={true}
                        defaultActive={page}
                        collapseTransition={false}
                        onSelect={function select(event) {
                            page = event.index;
                            nasl.logging.INFO(`${page}`);
                            return;
                        }}
                        style="height:100%;width:100%;">
                        <ElMenuItem ref="el_menu_item_8"
                            index="/permissionCenter/userManagement"
                            destination={nasl.ui.destination(app.frontendTypes.pc.frontends.pc.views.permissionCenter.views.userManagement)}>
                            <ElIcon ref="el_icon_1" name="User" />
                            <ElText ref="el_text_32"
                                text="用户管理" />
                        </ElMenuItem>
                        <ElMenuItem ref="el_menu_item_10"
                            index="/permissionCenter/departmentManagement"
                            destination={nasl.ui.destination(app.frontendTypes.pc.frontends.pc.views.permissionCenter.views.departmentManagement)}>
                            <ElIcon ref="el_icon_2" name="OfficeBuilding" />
                            <ElText ref="el_text_38"
                                text="部门管理" />
                        </ElMenuItem>
                        <ElMenuItem ref="el_menu_item_11"
                            index="/permissionCenter/roleManagement"
                            destination={nasl.ui.destination(app.frontendTypes.pc.frontends.pc.views.permissionCenter.views.roleManagement)}>
                            <ElIcon ref="el_icon_3" name="Setting" />
                            <ElText ref="el_text_39"
                                text="角色管理" />
                        </ElMenuItem>
                        <ElMenuItem ref="el_menu_item_12"
                            index="/permissionCenter/permissionManagement"
                            destination={nasl.ui.destination(app.frontendTypes.pc.frontends.pc.views.permissionCenter.views.permissionManagement)}>
                            <ElIcon ref="el_icon_4" name="Key" />
                            <ElText ref="el_text_40"
                                text="权限管理" />
                        </ElMenuItem>
                    </ElMenu>
                </ElMultiLayoutItem>
                <ElMultiLayoutItem ref="el_multi_layout_item_4"
                    gutter={null}
                    direction="vertical"
                    mode="block"
                    style="padding-top:20px;padding-left:40px;padding-right:40px;padding-bottom:28px;background-color:#F5F6FA; --custom-start: auto; flex: 1;overflow: auto; height: calc(100vh - 60px);">
                    <ElRouterView ref="el_router_view_1"
                        style="width:100%;" />
                </ElMultiLayoutItem>
            </ElMultiLayout>
        </ElMultiLayoutItem>
    </ElMultiLayout>
}
</file>
