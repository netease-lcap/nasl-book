### 布局示例

注意：不要用 ElContainer, ElHeader, ElAside, ElMain, ElFooter 布局，这里统一使用 ElMultiLayout 和 ElMultiLayoutItem 布局。
ElMultiLayout 和 ElMultiLayoutItem 都继承自 ElFlex，与 ElFlex api 相同。

#### Example: 顶部和侧边栏布局 - Header,Aside,Main

两层 ElMultiLayout，第一层先垂直切分顶部栏和下面内容区域，第二层水平左右切分侧边栏和右侧主要内容区域。

<file path="app.frontendTypes.pc.frontends.pc.views.dashboard.tsx">
$View({
    title: "总览页",
    description: "系统首页，展示整体数据概览",
    crumb: '',
    auth: true,
    bindRoles: ["DEV-AdminRole", "manager", "teacher", "student"],
    isIndex: true,
})
export function dashboard() {
    return <ElMultiLayout
        direction="vertical"
        alignment="stretch"
        gutter={0}
        wrap={false}
        style="height: 100vh;">
        <ElMultiLayoutItem
            direction="vertical"
            alignment="stretch"
            gutter={0}
            style="height: 60px; width: 100%;">
            { /* 顶部栏 */ }
            <ElMenu
                ellipsis={false}
                mode="horizontal"
                style="height: 100%; color: white; padding: 0 20px; width: 100%; --custom-start: auto; --el-menu-text-color: #fff; --el-menu-hover-text-color: #fff; background-color: var(--el-color-primary); --el-menu-bg-color: var(--el-color-primary); --el-menu-hover-bg-color: var(--el-color-primary-dark-2); --el-menu-active-color: #fff;"
                slotRight={() => <ElFlex
                    mode="flex"
                    alignment="center"
                    gutter={12}
                    style="color: #fff; cursor: pointer; flex: 1; justify-content: flex-end; height: 100%;">
                    <ElImage
                        fit="cover"
                        src="/assets/avatar-default.svg"
                        style="width: 36px; height: 36px;" />
                    <ElText
                        text={nasl.auth.userInfo.UserName} />
                </ElFlex>}
                slotLeft={() => <ElFlex
                    mode="flex"
                    gutter={12}
                    alignment="center"
                    style="min-width: 160px; margin-right: 12px; height: 100%;">
                    <ElImage
                        fit="cover"
                        src="/assets/lcap-logo-light.svg"
                        style="width: 28px; height: 28px;" />
                    <ElText
                        text="应用名称"
                        size="large"
                        style="--custom-start: auto;" />
                </ElFlex>}>
                <ElMenuItem>
                    <ElText
                        text="顶部导航一" />
                </ElMenuItem>
                <ElMenuItem>
                    <ElText
                        text="顶部导航二" />
                </ElMenuItem>
                <ElSubMenu
                    index="1"
                    style="--custom-start: auto; --el-menu-text-color: #fff; --el-menu-hover-text-color: #fff; background-color: var(--el-color-primary); --el-menu-bg-color: var(--el-color-primary); --el-menu-hover-bg-color: var(--el-color-primary-dark-2); --el-menu-active-color: #fff;"
                    slotTitle={() => <ElText
                        text="顶部导航三" />}>
                    <ElMenuItem>
                        <ElText
                            text="菜单项" />
                    </ElMenuItem>
                </ElSubMenu>
            </ElMenu>
        </ElMultiLayoutItem>
        <ElMultiLayoutItem
            gutter={0}
            direction="vertical"
            alignment="stretch"
            style="width: 100%;">
            <ElMultiLayout
                gutter={0}
                wrap={false}
                style="width: 100%;">
                <ElMultiLayoutItem
                    gutter={0}
                    style="width: 220px;">
                    { /* 侧边栏 */ }
                    <ElMenu
                        style="width:100%; height:100%; --custom-start: auto; --el-menu-item-height: 50px; --el-menu-sub-item-height: 44px;">
                        <ElMenuItem destination={nasl.ui.destination(app.frontendTypes.pc.frontends.pc.views.dashboard.views.student, { param1: 'value1' })}
                            index="1" $auth={true} $bindRoles={["DEV-AdminRole", "teacher"]}>
                            <ElText
                                text="学生管理" />
                        </ElMenuItem>
                        <ElMenuItem externalDestination={nasl.ui.gotoLink('http://some/path')}
                            index="2" $auth={true} $bindRoles={["DEV-AdminRole", "teacher", "student"]}>
                            <ElText
                                text="学生信息" />
                        </ElMenuItem>
                        <ElMenuItem
                            index="3">
                            <ElText
                                text="游客可见" />
                        </ElMenuItem>
                    </ElMenu>
                </ElMultiLayoutItem>
                <ElMultiLayoutItem
                    gutter={0}
                    mode="flex"
                    direction="vertical"
                    alignment="stretch"
                    wrap={false}
                    justify="start"
                    style="padding: 0; background-color: #eff0f4; --custom-start: auto; flex: 1; overflow: auto;">
                    { /* 主要内容区域 */ }
                    <ElFlex
                        direction="horizontal"
                        mode="block"
                        widthStretch="false"
                        style="width:100%; padding: 18px 20px; background-color: #ffffff;">
                        { /* 自动面包屑 */ }
                        <ElBreadcrumb
                            auto={true} />
                    </ElFlex>
                    <ElFlex
                        mode="block"
                        direction="vertical"
                        alignment="stretch"
                        justify="start"
                        style="background-color:#ffffff; margin: 20px; padding: 20px; border-radius: 8px; --custom-start: auto; flex: 1; width: calc(100% - 40px); box-shadow: 0 0 15px rgba(0,0,0,0.05);">
                        <ElRouterView />
                    </ElFlex>
                </ElMultiLayoutItem>
            </ElMultiLayout>
        </ElMultiLayoutItem>
    </ElMultiLayout>
}
</file>

#### Example: 顶部和下边主要内容布局 - Header,Main,Footer

两层 ElMultiLayout，第一层先垂直切分顶部栏和下面内容区域，第二层水平左右切分侧边栏和右侧主要内容区域。

<file path="app.frontendTypes.pc.frontends.pc.views.home.tsx">
$View({
    title: "官网",
    description: "面向公众的官网首页",
    crumb: '',
    auth: false,
    isIndex: true,
})
export function home() {
    return <ElMultiLayout
        direction="vertical"
        alignment="stretch"
        gutter={0}
        wrap={false}
        style="height: 100vh;">
        <ElMultiLayoutItem
            direction="vertical"
            alignment="stretch"
            gutter={0}
            style="height: 60px; width: 100%;">
            { /* 顶部栏 */ }
            <ElMenu
                ellipsis={false}
                mode="horizontal"
                style="height: 100%; color: white; padding: 0 20px; width: 100%; --custom-start: auto; --el-menu-text-color: #fff; --el-menu-hover-text-color: #fff; background-color: var(--el-color-primary); --el-menu-bg-color: var(--el-color-primary); --el-menu-hover-bg-color: var(--el-color-primary-dark-2); --el-menu-active-color: #fff;"
                slotRight={() =>
                    <ElDropdown trigger="click"
                        slotItems={() =>
                            // [前端 API] 退出登录
                            <ElDropdownItem onClick={() => { nasl.auth.logout(); }}>
                                <ElText text="安全退出" />
                            </ElDropdownItem>
                        }>
                        <ElFlex alignment="center" gutter={12} style="color:#fff;cursor:pointer;">
                            <ElImage src="/assets/avatar-default.svg" style="width:36px;height:36px;" />
                            {/* [前端 API] 获取当前用户名 */}
                            <ElText text={nasl.auth.userInfo.UserName} />
                        </ElFlex>
                    </ElDropdown>
                }
                slotLeft={() => <ElFlex
                    mode="flex"
                    gutter={12}
                    alignment="center"
                    style="min-width: 160px; margin-right: 12px; height: 100%;">
                    <ElImage
                        fit="cover"
                        src="/assets/lcap-logo-light.svg"
                        style="width: 28px; height: 28px;" />
                    <ElText
                        text="应用名称"
                        size="large"
                        style="--custom-start: auto;" />
                </ElFlex>}>
                <ElMenuItem>
                    <ElText
                        text="顶部导航一" />
                </ElMenuItem>
                <ElMenuItem>
                    <ElText
                        text="顶部导航二" />
                </ElMenuItem>
                <ElSubMenu
                    index="1"
                    style="--custom-start: auto; --el-menu-text-color: #fff; --el-menu-hover-text-color: #fff; background-color: var(--el-color-primary); --el-menu-bg-color: var(--el-color-primary); --el-menu-hover-bg-color: var(--el-color-primary-dark-2); --el-menu-active-color: #fff;"
                    slotTitle={() => <ElText
                        text="顶部导航三" />}>
                    <ElMenuItem>
                        <ElText
                            text="菜单项" />
                    </ElMenuItem>
                </ElSubMenu>
            </ElMenu>
        </ElMultiLayoutItem>
        <ElMultiLayoutItem
            direction="vertical"
            alignment="stretch"
            gutter={0}
            style="width: 100%;">
            { /* 主要内容区域 */ }
            <ElFlex
                direction="horizontal"
                mode="block"
                widthStretch="false"
                style="width:100%; padding: 18px 20px; margin-bottom: 20px; background-color: #ffffff;">
                { /* 自动面包屑 */ }
                <ElBreadcrumb
                    auto={true} />
            </ElFlex>
            <ElFlex
                mode="block"
                direction="vertical"
                alignment="stretch"
                justify="start"
                style="padding: 20px;">
                <ElRouterView />
            </ElFlex>
        </ElMultiLayoutItem>
        <ElMultiLayoutItem
            direction="vertical"
            alignment="stretch"
            gutter={0}
            style="height: 100px; width: 100%; background: #555; color: white;">
            { /* 底部栏 */ }
        </ElMultiLayoutItem>
    </ElMultiLayout>
}
</file>

#### Example: 空布局

也可以是空布局，交给子页面处理。

<file path="app.frontendTypes.pc.frontends.pc.views.home.tsx">
$View({
    title: "Some Site",
    description: "示例站点首页",
    crumb: '',
    auth: false,
    isIndex: true,
})
export function home() {
    return <RouterView />
}
</file>

<attention-block>
- 该页面用于整体布局，简洁即可。子页面通过 <ElRouterView /> 移交给其他子页面实现处理。
- 侧边栏菜单默认保持白色风格；若需求明确或有原始视觉稿输入，以需求/视觉稿为准。
- 顶部菜单风格建议按需发挥，不强制使用全白风格。
- 通常情况下尽量使用主题变量，特殊情况在组件上通过 style 和 $extraStyle 调整样式细节。
- 在 <ElMenu> 上不要添加 defaultActive, 在 <ElMenuItem> 不要添加 index 属性，组件已经做了根据 destination 自动识别的处理
- 若页面需要入参或路由参数（常见于详情、编辑等），不要将该页作为顶层页面（如 dashboard）的侧边栏、顶部栏的菜单项的固定入口：
  - 从侧栏直接打开无法带上必要入参，可能导致空数据或行为异常；
  - 应通过列表行跳转、主从关系等可传参的方式打开。
- 当应用内已规划权限中心相关页面（用户、角色、部门等管理）时，建议在布局顶部（如顶部 `ElMenu` 或顶栏可点击区域）增加「权限中心」入口；官方内置根路径为 `/permissionCenter`，由此再进入各子页面。
- 请参考示例，为 <ELFlex> <ElMultiLayout> <ElMultiLayoutItem> 组件配置合适的 direction, alignment, gutter, style 等属性值，尽量使页面布局美观。
- 不要因为鉴权自己组装和动态加载 Menu 等列表！！只要配置 ElMenuItem 等组件的 $auth, $bindRoles 即可。

**前端 API**（仅限前端视图/事件中使用）：

| API | 功能 | 示例场景 |
|-----|------|----------|
| `nasl.auth.logout()` | 退出登录 | 用户点击"安全退出" |
| `nasl.auth.hasAuth(authPath)` | 检查资源权限 | 按钮/菜单权限控制 |
| `nasl.auth.userInfo` | 当前用户信息对象 | 显示用户头像/姓名 |
| `nasl.auth.userInfo.UserName` | 当前用户名 | 页面顶部显示 |
</attention-block>