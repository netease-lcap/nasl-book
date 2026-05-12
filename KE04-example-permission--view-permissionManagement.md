# 权限管理页 permissionManagement

> 本文档是 KE04-example-permission--auth-and-rbac.md 的拆分文件

<attention-block>
- **示例代码来源**：下文示例代码均从官方示例中抽取。
- **复用原则**：生成本页对应功能时若有疑问，应优先直接复用本示例中的写法（变量命名、API 调用顺序、组件配置等），避免自行发挥。
</attention-block>

---

### 权限管理页 permissionManagement

> **前端视图**：权限 CRUD + 资源关联 + 搜索功能

<attention-block>
**必须确保删除、编辑、创建权限功能完整可用，资源关联功能稳定，搜索功能不丢失**：生成权限管理页面时，必须严格按照以下关键流程实现，禁止遗漏关键步骤。
</attention-block>

#### CRUD 关键流程

| 操作 | 关键步骤 | 代码要点 |
|-----|---------|---------|
| **删除权限** | 克隆数据 → 打开确认对话框 → 删除实体 → 刷新表格 → 关闭对话框 → 提示成功 | `deletePermission = nasl.util.Clone(...); LcapPermissionEntity.delete(...); $refs.el_table_1.reload(); nasl.ui.showMessage('删除成功');` |
| **编辑权限** | 设置 `isUpdate=true` → 重置表单 → 克隆数据 → 保存当前权限名 → 获取权限名列表 → 清空资源列表 → 获取未关联资源 → 获取已关联资源 → 获取旧关联ID列表 → 打开对话框 → 验证表单 → 更新实体 → 创建新关联 → 删除旧关联 → 刷新表格 → 提示成功 | `isUpdate = true; input = nasl.util.Clone(...); currentName = ...; getPermissionNameList(); notAddResouces = LcapGetPermissionResourseNotRelated(null); addResouces = ListTransform(LcapGetPermissionResourceRelated(...)); permissionOldIdList = ListTransform(LcapGetPerResMappingByPermissionId(...)); LcapPermissionEntity.update(...); batchCreate(...); batchDelete(permissionOldIdList);` |
| **创建权限** | 设置 `isUpdate=false` → 重置表单 → 清空所有数据 → 获取权限名列表 → 获取未关联资源 → 打开对话框 → 验证表单 → 创建实体 → 设置实体ID → 创建资源关联 → 刷新表格 → 提示成功 | `isUpdate = false; nasl.util.Clear(input, 'deep'); getPermissionNameList(); notAddResouces = LcapGetPermissionResourseNotRelated(null); permissionCreated = LcapPermissionEntity.create(...); input.id = permissionCreated.id; batchCreate(...);` |
| **搜索功能** | 输入权限名称 → 点击「查 询」刷新表格；点击「重 置」清空 `filter` | `$refs.el_table_1.reload(); nasl.util.Clear(filter, 'deep');` |

#### 关键细节

<attention-block>
- **$View**：`auth` 必须为 `true`；`authDescription` 建议与 title 一致。
- **权限名称唯一性校验**：创建和编辑时都必须调用 `getPermissionNameList()`，编辑时需排除当前权限名：`if (isUpdate) nasl.util.Remove(permissionNameList, currentName);`，表单验证使用 `nasl.validation.unique(permissionNameList)`
- **创建权限后必须设置实体ID**：创建权限成功后必须设置 `input.id = permissionCreated.id`，否则无法创建资源关联
- **编辑权限时资源关联处理顺序**：必须先创建新关联，再删除旧关联，避免数据不一致
- **编辑权限时必须获取旧关联ID列表**：编辑时必须在打开对话框前获取 `permissionOldIdList`，用于删除旧关联
- **资源关联数据源**：使用 `LcapGetPermissionResourseNotRelated(null)` 获取未关联的资源列表，编辑时还需要获取已关联的资源列表
- **资源关联数据结构**：`addResouces` 是 `List<Integer>`，存储资源ID列表；`notAddResouces` 是 `List<LcapPermissionAndResource>`，包含 `text` 和 `value` 字段
- **Transfer 组件配置**：必须设置 `targetOrder="unshift"`、`leftTitle="添加资源"`、`rightTitle="选中资源"`，并设置合适的宽度样式
- **搜索功能必须完整**：搜索输入框必须绑定 `modelValue={$sync(filter.name)}`；「查 询」须 `$refs.el_table_1.reload()`；「重 置」须 `nasl.util.Clear(filter, 'deep')`
- **表格数据源**：必须使用 `app.logics.LcapLoadPermissionManagementTableView(filter, $self.currentPage, $self.pageSize)`，传入 filter 参数；该逻辑返回 `{ list, total }`，list 每项为匿名结构 `{ permission, roleList }`。实现时逻辑内须按**权限 name** 分组关联角色，禁止用 id，否则易导致表格数据加载异常。
- **数据清空时机**：打开对话框前必须清空所有相关数据（`input`、`notAddResouces`、`addResouces`、`selectIdList`），使用 `nasl.util.Clear(..., 'deep')`
- **数据克隆**：操作前必须使用 `nasl.util.Clone()` 克隆数据，避免直接修改原始对象
- **权限名称 trim 处理**：权限名称输入框必须添加 `onBlur` 事件，使用 `nasl.util.Trim(input.name)` 去除首尾空格
- **编辑/删除按钮与 `LcapRole.editable`**：`editable` 是实体 `LcapRole` 上的系统字段（标识该角色是否允许在权限中心管理后台被编辑）。仅允许用其控制**本页权限表格行**内「修改」「删除」的禁用：`disabled={nasl.util.Contains(nasl.util.ListTransform(current.item.roleList, (item) => item.editable), false)}`（与示例一致）。**禁止**在本页其它控件或其它页面用 `editable` 控制 `disabled` / 隐藏。
- **删除确认对话框**：删除确认对话框不应该关闭 `el_dialog_1`（因为删除时对话框可能没打开），只关闭 `el_message_box_1`
- **表格样式**：表格必须设置 `border={false}`、`stripe={true}`、`showTotal={true}`、`showJumper={true}`
- **表单样式**：表单必须设置 `labelPosition="right"`、`requireAsteriskPosition="left"`、`scrollToError={true}`、`labelWidth={80}`
- **ElDialog 的 slot 与按钮**：`slotHeader`、`slotFooter` 必须使用 **`(current) =>`** 形式（即带参数的箭头函数），勿使用 `() =>`。弹窗内「确定」「取消」等按钮的 `onClick` 必须使用 **`function click() { ... return; }`** 形式。
</attention-block>

<file path="app.frontendTypes.pc.frontends.pc.views.permissionCenter.views.permissionManagement.tsx">
$View({
    title: '权限管理',
    description: '功能权限的创建、编辑、删除及资源关联管理',
    crumb: '权限管理',
    auth: true,
    authDescription: '权限管理',
    isIndex: false,
})
export function permissionManagement() {
    let input: app.dataSources.defaultDS.entities.LcapPermission;
    let filter: app.dataSources.defaultDS.entities.LcapPermission;
    let isUpdate: Boolean;
    let deletePermission: app.dataSources.defaultDS.entities.LcapPermission;
    let permissionNameList: List<String>;
    let notAddResouces: List<app.structures.LcapPermissionAndResource>;
    let permissionOldIdList: List<Integer>;
    let currentName: String;
    let addResouces: List<Integer>;
    let selectIdList: List<Integer>;

    onCreated(function created() {
        nasl.util.Clear(filter, 'deep');
        return;
    })

    /* 判断权限名称是否重复 */
    function getPermissionNameList() {
        permissionNameList = app.logics.LcapGetPermissionNameList(input.name);
        if (isUpdate) {
            nasl.util.Remove(permissionNameList, currentName);
        } else {
        }
        return;
    }

    /* 提交表单 */
    function submit() {
        let permissionCreated: app.dataSources.defaultDS.entities.LcapPermission;
        let mappingList: List<app.dataSources.defaultDS.entities.LcapPerResMapping>;
        getPermissionNameList();
        if (!$refs.el_form_1.validated().valid) return;

        if (isUpdate) {
            app.dataSources.defaultDS.entities.LcapPermissionEntity.update(input, (item: app.dataSources.defaultDS.entities.LcapPermission) => [item.id, item.name, item.description]);
        } else {
            permissionCreated = app.dataSources.defaultDS.entities.LcapPermissionEntity.create(input);
            input.id = permissionCreated.id;
        }
        if (nasl.util.HasValue(addResouces)) {
            mappingList = nasl.util.ListTransform(addResouces, (item: Integer) => new app.dataSources.defaultDS.entities.LcapPerResMapping({ id: undefined, permissionId: input.id, resourceId: item }));
            app.dataSources.defaultDS.entities.LcapPerResMappingEntity.batchCreate(mappingList);
        }
        if (isUpdate) {
            if (nasl.util.HasValue(permissionOldIdList)) {
                app.dataSources.defaultDS.entities.LcapPerResMappingEntity.batchDelete(permissionOldIdList);
            }
        }
        $refs.el_table_1.reload();
        $refs.el_dialog_1.close();
        nasl.ui.showMessage(`${(function match(_value) {
            if (_value === true) {
                return '修改成功';
            } else if (_value === false) {
                return '新增成功';
            } else {
            }
        })(isUpdate)}`);
        return;
    }

    return <>
        <ElFlex ref="el_flex_1" mode="flex" direction="vertical" justify="start" alignment="start" wrap={false} gutter={18} style="background-color:#FFFFFF;padding-top:20px;padding-bottom:20px;padding-left:20px;padding-right:20px;border-top-left-radius:8px;border-bottom-left-radius:8px;border-top-right-radius:8px;border-bottom-right-radius:8px;margin-bottom:16px; --custom-start: auto; box-shadow: 0px 2px 12px rgba(0, 0, 0, .06);">
            <ElText ref="el_text_1" text="功能权限管理"
                style="font-weight:bold;font-size:18px;color:#333333;" />
            <ElFlex ref="el_flex_2" mode="flex" wrap={true} gutter={24} direction="horizontal" justify="start" alignment="center" widthStretch="false">
                <ElText ref="el_text_2" text="权限名称" />
                <ElInput ref="el_input_1" placeholder="请输入权限名称"
                    modelValue={$sync(filter.name)}
                    clearable={true} />
                <ElFlex direction="horizontal" mode="flex" justify="start" alignment="start" gutter={8}>
                    <ElButton ref="el_button_1"
                        text="查 询"
                        type="primary"
                        onClick={function click(event) {
                            $refs.el_table_1.reload();
                            return;
                        }} />
                    <ElButton text="重 置"
                        type=""
                        onClick={function click(event) {
                            nasl.util.Clear(filter, 'deep');
                            return;
                        }} />
                </ElFlex>
            </ElFlex>
        </ElFlex>
        <ElFlex mode="block"
            gutter={18}
            direction="vertical"
            style="background-color:#FFFFFF;padding-top:20px;padding-bottom:20px;padding-left:20px;padding-right:20px;border-top-left-radius:8px;border-bottom-left-radius:8px;border-top-right-radius:8px;border-bottom-right-radius:8px;margin-bottom:60px; --custom-start: auto; box-shadow: 0px 2px 12px rgba(0, 0, 0, .06);min-height: calc(100vh - 280px);">
            <ElFlex direction="horizontal" widthStretch="false" mode="flex" wrap={false} justify="end" alignment="center" style="width:100%;margin-bottom:16px;">
                <ElButton ref="el_button_2"
                    text="新增功能权限"
                    type="primary"
                    icon="Plus"
                    onClick={function click(event) {
                        $refs.el_form_1.resetForm();
                        isUpdate = false;
                        nasl.util.Clear(input, 'deep');
                        nasl.util.Clear(notAddResouces, 'deep');
                        nasl.util.Clear(addResouces, 'deep');
                        nasl.util.Clear(selectIdList, 'deep');
                        getPermissionNameList();
                        notAddResouces = app.logics.LcapGetPermissionResourseNotRelated(null);
                        $refs.el_dialog_1.open();
                        return;
                    }} />
            </ElFlex>
            <ElTable ref="el_table_1" widthStretch="false" dataSourceWatch={[]}
                dataSource={app.logics.LcapLoadPermissionManagementTableView(filter, $self.currentPage, $self.pageSize)}
                border={false}
                pagination={true}
                columnConfig={false}
                stripe={true}
                showTotal={true}
                showJumper={true}
                defaultPageSize={20}
                defaultOrder="descending"
                defaultField="permission.createdTime"
                rowKey="permission.id"
                style="width:100%;">
                <ElTableColumn ref="el_table_column_1" prop="permission.id" type="index" style="width: 60px;"
                    slotDefault={(current) => <ElText ref="el_text_8" text={current.index + 1} />}
                    slotHeader={(current) => <ElText ref="el_text_3" text="序号" />} />
                <ElTableColumn ref="el_table_column_2"
                    slotDefault={(current) => <ElText ref="el_text_9" text={current.item.permission.name} />}
                    slotHeader={(current) => <ElText ref="el_text_4" text="权限名称" />} />
                <ElTableColumn ref="el_table_column_3"
                    slotDefault={(current) => <ElText ref="el_text_10"
                        text={nasl.util.Join(nasl.util.ListTransform(current.item.roleList, (item: app.dataSources.defaultDS.entities.LcapRole) => item.name), '、')} />}
                    slotHeader={(current) => <ElText ref="el_text_5" text="权限角色" />} />
                <ElTableColumn ref="el_table_column_4"
                    slotDefault={(current) => <ElText ref="el_text_11" text={current.item.permission.description} />}
                    slotHeader={(current) => <ElText ref="el_text_6" text="权限描述" />} />
                <ElTableColumn ref="el_table_column_5" style="width: 120px;"
                    slotDefault={(current) => <ElFlex ref="el_flex_6" direction="horizontal" gutter={12} mode="flex" justify="start" alignment="start">
                        <ElLink ref="el_link_1"
                            text="修改"
                            type="primary"
                            disabled={nasl.util.Contains(nasl.util.ListTransform(current.item.roleList, (item: app.dataSources.defaultDS.entities.LcapRole) => item.editable), false)}
                            onClick={function click(event) {
                                $refs.el_form_1.resetForm();
                                isUpdate = true;
                                input = nasl.util.Clone(current.item.permission);
                                nasl.util.Clear(notAddResouces, 'deep');
                                nasl.util.Clear(addResouces, 'deep');
                                nasl.util.Clear(selectIdList, 'deep');
                                currentName = current.item.permission.name;
                                getPermissionNameList();
                                notAddResouces = app.logics.LcapGetPermissionResourseNotRelated(null);
                                addResouces = nasl.util.ListTransform(app.logics.LcapGetPermissionResourceRelated(current.item.permission.id), (item: app.structures.LcapPermissionAndResource) => item.value);
                                permissionOldIdList = nasl.util.ListTransform(app.logics.LcapGetPerResMappingByPermissionId(current.item.permission.id), (item: { lcapPerResMapping: app.dataSources.defaultDS.entities.LcapPerResMapping }) => item.lcapPerResMapping.id);
                                $refs.el_dialog_1.open();
                                return;
                            }} />
                        <ElLink ref="el_link_2"
                            text="删除"
                            type="danger"
                            disabled={nasl.util.Contains(nasl.util.ListTransform(current.item.roleList, (item: app.dataSources.defaultDS.entities.LcapRole) => item.editable), false)}
                            onClick={function click(event) {
                                deletePermission = nasl.util.Clone(current.item.permission);
                                $refs.el_message_box_1.open();
                                return;
                            }} />
                    </ElFlex>}
                    slotHeader={(current) => <ElText ref="el_text_7" text="操作" />} />
            </ElTable>
        </ElFlex>
        {/* 新增/编辑权限弹窗 - 资源添加 */}
        <ElDialog ref="el_dialog_1" closeOnClickModal={false} width="65%"
            style="padding-left:24px;padding-right:24px;padding-top:24px;padding-bottom:24px;"
            slotHeader={(current) => <ElFlex ref="el_flex_14"
                mode="flex"
                direction="vertical"
                justify="start"
                alignment="start"
                wrap={false}>
                <ElText ref="el_text_12"
                    $if={!(isUpdate)}
                    text="新增权限" />
                <ElText ref="el_text_17"
                    $if={isUpdate}
                    text="修改权限" />
            </ElFlex>}
            slotFooter={(current) => <ElFlex ref="el_flex_7"
                direction="horizontal"
                mode="flex"
                alignment="start"
                justify="center"
                wrap={false}
                gutter={16}>
                <ElButton ref="el_button_3"
                    $if={isUpdate}
                    text="提交修改"
                    type="primary"
                    onClick={function click(event) {
                        submit();
                        return;
                    }} />
                <ElButton ref="el_button_5"
                    $if={!(isUpdate)}
                    text="立即新增"
                    type="primary"
                    onClick={function click(event) {
                        submit();
                        return;
                    }} />
                <ElButton ref="el_button_4"
                    text="取消"
                    type=""
                    onClick={function click(event) {
                        $refs.el_dialog_1.close();
                        return;
                    }} />
            </ElFlex>}>
            <ElForm ref="el_form_1"
                labelPosition="right"
                requireAsteriskPosition="left"
                scrollToError={true}
                inline={false}
                labelWidth={80}>
                <ElFlex ref="el_flex_11"
                    direction="horizontal"
                    mode="block"
                    style="margin-bottom:24px;">
                    <ElFormInput ref="el_input_2"
                        modelValue={$sync(input.name)}
                        labelWidth=""
                        rules={[
                            nasl.validation.filled(),
                            nasl.validation.unique(permissionNameList),
                            nasl.validation.maxLength(50),
                        ]}
                        isRequired={true}
                        clearable={true}
                        placeholder="请输入权限名称"
                        maxlength={50}
                        onBlur={function blur(event) {
                            input.name = nasl.util.Trim(input.name);
                            return;
                        }}
                        slotLabel={(current) => <ElText ref="el_text_13" text="权限名称" />} />
                </ElFlex>
                <ElFlex ref="el_flex_12"
                    direction="horizontal"
                    mode="block"
                    style="margin-bottom:24px;">
                    <ElFormInput ref="el_form_input_1"
                        modelValue={$sync(input.description)}
                        labelWidth=""
                        rules={[
                            nasl.validation.maxLength(150),
                        ]}
                        maxlength={150}
                        placeholder="请输入权限描述"
                        slotLabel={(current) => <ElText ref="el_text_14" text="权限描述" />} />
                </ElFlex>
                <ElFlex ref="el_flex_13"
                    direction="horizontal"
                    mode="block">
                    <ElFormTransfer ref="el_transfer_2"
                        modelValue={$sync(addResouces)}
                        dataSource={notAddResouces}
                        dataSourceWatch={[]}
                        textField="text"
                        valueField="value"
                        filterable={true}
                        filterPlaceholder=""
                        labelWidth=""
                        targetOrder="unshift"
                        leftTitle="添加资源"
                        rightTitle="选中资源"
                        leftButtonText=""
                        rightButtonText=""
                        style="width:100%;--el-transfer-panel-width:300px;"
                        slotLabel={(current) => <ElText ref="el_text_15" text="关联资源" />} />
                </ElFlex>
            </ElForm>
        </ElDialog>

        {/* 删除确认弹窗 */}
        <ElMessageBox ref="el_message_box_1"
            type="confirm"
            iconType="warning"
            title="删除权限"
            showCancelButton={true}
            closeOnClickModal={false}
            onConfirm={function confirm(event) {
                app.dataSources.defaultDS.entities.LcapPermissionEntity.delete(deletePermission.id);
                $refs.el_table_1.reload();
                $refs.el_message_box_1.close();
                nasl.ui.showMessage('删除成功');
                return;
            }}
            onCancel={function cancel() {
                $refs.el_message_box_1.close();
                return;
            }}>
            <ElText ref="el_text_16"
                text={`该权限相关的角色关联关系都会被删除！确认删除权限：${deletePermission.name}？`} />
        </ElMessageBox>
    </>
}
</file>

---
