# 部门管理页 departmentManagement

> 本文档是 KE04-example-permission--auth-and-rbac.md 的拆分文件

<attention-block>
- **示例代码来源**：下文示例代码均从官方示例中抽取。
- **复用原则**：生成部门管理页面时若有疑问，应优先直接复用本示例中的写法（变量命名、API 调用顺序、组件配置等），避免自行发挥。
</attention-block>

---

### 部门管理页 departmentManagement

> **前端视图**：树形结构 + 部门成员管理 + 搜索功能

<attention-block>
**必须确保删除、编辑、创建部门功能完整可用，用户关联功能稳定，搜索功能不丢失**：生成部门管理页面时，必须严格按照以下关键流程实现，禁止遗漏关键步骤。
</attention-block>

#### CRUD 关键流程

| 操作 | 关键步骤 | 代码要点 |
|-----|---------|---------|
| **删除部门** | 计算删除后的父部门 → 打开确认对话框 → 调用批量删除逻辑 → 重新选择部门 → 更新 selectDeptIdTemp → 刷新用户表格和树 → 关闭对话框 → 提示成功 | `deleteParentId = ...; isDeptDelete = true; LcapBatchDeleteDepartment([selectDept.id]); selectDept = LcapGetDept(deleteParentId); selectDeptIdTemp = selectDept.deptId; userReload(); treeLoad();` |
| **编辑部门** | 设置 `isUpdateDept=1` → 重置表单 → 克隆数据 → 获取部门标识和名称列表 → 打开对话框 → 验证表单 → 调用更新逻辑 → 更新 selectDept 和 selectDeptIdTemp → 刷新树和用户表格 → 关闭对话框 → 提示成功 | `isUpdateDept = 1; inputDept = nasl.util.Clone(selectDept); getDeptIdAndNameList(); LcapUpdateDepartment(inputDept, selectDept.deptId, selectDept.parentDeptId); selectDept = nasl.util.Clone(inputDept); selectDeptIdTemp = inputDept.deptId;` |
| **创建部门** | 设置 `isUpdateDept=0` → 重置表单 → 清空输入 → 设置父部门 → 获取部门标识和名称列表 → 打开对话框 → 验证表单 → 调用创建逻辑 → 更新 selectDept 和 selectDeptIdTemp → 刷新树和用户表格 → 关闭对话框 → 提示成功 | `isUpdateDept = 0; nasl.util.Clear(inputDept, 'shallow'); inputDept.parentDeptId = rootDeptId; getDeptIdAndNameList(); inputDept = LcapCreateDepartment(inputDept); selectDept = nasl.util.Clone(inputDept); selectDeptIdTemp = inputDept.deptId;` |
| **添加子部门** | 设置 `isUpdateDept=2` → 重置表单 → 清空输入 → 设置父部门为当前部门 → 获取部门标识和名称列表 → 打开对话框 → 验证表单 → 调用创建逻辑 → 刷新树和用户表格 → 关闭对话框 → 提示成功 | `isUpdateDept = 2; nasl.util.Clear(inputDept, 'shallow'); inputDept.parentDeptId = selectDept.deptId; getDeptIdAndNameList(); inputDept = LcapCreateDepartment(inputDept);` |
| **添加用户** | 清空输入用户列表 → 打开对话框 → 获取可选用户列表 → 选择用户 → 验证表单 → 批量添加用户 → 刷新用户表格 → 关闭对话框 → 提示成功 | `nasl.util.Clear(inputUser, 'deep'); addUser(); LcapBatchAddDeptUser(nasl.util.Clone(inputUser), selectDept.deptId); userReload();` |
| **移除用户** | 克隆用户数据 → 打开确认对话框 → 批量移除用户 → 刷新用户表格 → 关闭对话框 → 提示成功 | `currentUser = nasl.util.Clone(...); LcapBatchRemoveDeptUser([currentUser.userId], selectDept.deptId); userReload();` |
| **调整部门** | 设置批量标志 → 克隆用户数据 → 打开对话框 → 选择目标部门 → 验证表单 → 批量更新用户部门 → 刷新用户表格 → 关闭对话框 → 提示成功 | `isBatchDept = false; currentUser = nasl.util.Clone(...); batchDeptId = selectDept.deptId; LcapBatchUpdateDeptUser([currentUser.userId], batchDeptId, selectDept.deptId);` |
| **设置部门主管** | 克隆用户数据 → 打开确认对话框 → 设置/取消主管 → 刷新用户表格 → 关闭对话框 → 提示成功 | `currentUser = nasl.util.Clone(...); isCancelLeader = false/true; LcapSetDeptLeader(...) / LcapCancelDeptLeader(...); userReload();` |
| **搜索功能** | 输入搜索关键词 → 调用搜索逻辑 → 显示搜索结果（部门和用户）→ 点击搜索结果 → 选择部门/用户 → 清空搜索 → 恢复树形结构 | `searchDeptUser(); searchDeptList = LcapSearchDepts(search).list; searchUserList = LcapSearchDeptUsers(search).list;` |

#### 关键细节

<attention-block>
- **$View**：`auth` 必须为 `true`；`authDescription` 建议与 title 一致。
- **部门名称和标识唯一性校验**：创建和编辑时都必须调用 `getDeptIdAndNameList()`，该函数会获取同级部门的名称和标识列表，编辑时需排除当前部门：`if (isUpdateDept == 1) nasl.util.Remove(deptNameList, selectDept.name); nasl.util.Remove(deptIdList, selectDept.deptId);`，表单验证使用 `nasl.validation.unique(deptNameList)` 和 `nasl.validation.unique(deptIdList)`
- **部门标识和名称去重处理**：`getDeptIdAndNameList()` 中需要将标识和名称转为小写进行比较：`nasl.util.ToLower(item.deptId)`、`nasl.util.ToLower(item.name)`
- **编辑部门时父部门限制**：编辑根部门时，上级部门选择器必须隐藏：`$if={!(selectDept.deptId == rootDeptId && isUpdateDept == 1)}`
- **添加子部门时父部门禁用**：添加子部门时，上级部门选择器必须禁用：`disabled={isUpdateDept == 2}`
- **删除部门后重新选择部门**：删除部门后必须重新选择父部门或同级部门，更新 `selectDept` 和 `selectDeptIdTemp`
- **删除部门时计算父部门**：删除部门前需要计算删除后的父部门 `deleteParentId`，如果同级部门数量 > 1，选择第一个同级部门，否则选择父部门
- **selectDeptIdTemp 的作用**：用于防止重复加载部门数据，在树节点点击和部门选择时使用
- **搜索功能必须完整**：搜索输入框必须绑定 `onInput` 事件，有值时调用 `searchDeptUser()`，无值时调用 `treeLoad()` 恢复树形结构
- **搜索结果展示**：搜索结果分为部门和用户两部分，必须使用 `$if={nasl.util.HasValue(search)}` 控制显示，搜索结果为空时显示"未搜到相关内容"
- **搜索结果点击处理**：点击搜索结果中的部门时，必须调用 `LcapGetDept()` 获取完整部门信息并更新 `selectDept`，然后刷新用户表格
- **搜索用户点击处理**：点击搜索结果中的用户时，打开编辑用户对话框，设置 `searchUser`、`searchDeptId`、`searchOldDeptId`
- **添加用户前获取用户列表**：打开添加用户对话框前必须调用 `addUser()` 获取可选用户列表，排除已添加的用户
- **调整部门前获取部门列表**：打开调整部门对话框前必须调用 `userDept()` 获取部门列表
- **设置部门主管前获取用户列表**：打开设置部门主管对话框前必须调用 `setLeaderSelect()` 获取可选用户列表
- **编辑用户对话框**：搜索用户点击后打开，用于调整用户的部门，需要调用 `editUser()` 获取部门列表
- **表单字段 trim 处理**：部门名称和标识输入框必须添加 `onBlur` 事件，使用 `nasl.util.Trim()` 去除首尾空格
- **用户表格刷新**：添加/移除/调整用户后必须调用 `userReload()` 刷新用户表格，该函数会清空 `userIds`
- **树形结构刷新**：添加/编辑/删除部门后必须调用 `treeLoad()` 刷新树形结构
- **批量操作标志**：调整部门时需要区分单个和批量操作，使用 `isBatchDept` 标志
- **部门主管状态显示**：用户表格中必须使用 `ElTag` 显示部门主管标签：`$if={current.item.lcapUserDeptMapping.isDeptLeader == 1}`
- **根部门保护**：根部门不能删除，删除按钮必须禁用：`disabled={selectDept.deptId == rootDeptId}`
- **根部门用户不能移除**：根部门的用户不能移除，移除按钮必须禁用：`disabled={current.item.lcapUserDeptMapping.deptId == rootDeptId}`
- **ElTree 不支持 slotItem**：ElTree 组件不支持 slotItem，使用会导致树形渲染异常。部门树仅配置 valueField、parentField、textField 及 onNodeClick 即可，勿使用 slotItem 自定义节点内容。
- **ElFormTreeSelect**：建议加上 `virtualize={false}`。
- **按钮**：`slotHeader`、`slotFooter` 必须使用 **`(current) =>`** 形式（即带参数的箭头函数），勿使用 `() =>`。弹窗内「确定」「取消」等按钮的 `onClick` 必须使用 **`function click() { ... return; }`** 形式。
</attention-block>

<file path="app.frontendTypes.pc.frontends.pc.views.permissionCenter.views.departmentManagement.tsx">
$View({
    title: '部门管理',
    description: '部门的创建、编辑、删除及成员管理',
    crumb: '部门管理',
    auth: true,
    authDescription: '部门管理',
    isIndex: false,
})
export function departmentManagement() {
    let search: String;
    let isUpdateDept: Integer;  // 0=添加 1=编辑 2=添加子部门
    let inputDept: app.dataSources.defaultDS.entities.LcapDepartment;
    let selectDept: app.dataSources.defaultDS.entities.LcapDepartment;
    let rootDeptId: String;
    let userId: String;
    let userIds: List<String>;
    let deleteParentId: String;
    let inputUser: List<String>;
    let currentUser: app.dataSources.defaultDS.entities.LcapUser;
    let isCancelLeader: Boolean;
    let batchDeptId: String;
    let isDeptDelete: Boolean;
    let isBatchDept: Boolean;
    let searchDeptList: List<app.dataSources.defaultDS.entities.LcapDepartment>;
    let searchUserList: List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping, lcapUser: app.dataSources.defaultDS.entities.LcapUser }>;
    let selectDeptIdTemp: String;
    let searchUser: app.dataSources.defaultDS.entities.LcapUser;
    let searchDeptId: String;
    let searchOldDeptId: String;
    let deptIdList: List<String>;
    let deptNameList: List<String>;
    let toastInfo: String;
    let setLeaders: List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping, lcapUser: app.dataSources.defaultDS.entities.LcapUser }>;
    let userDepts: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
    let editUsers: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
    let treeData: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
    let parentDeptList: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
    let addUsers: { list: List<{ lcapUser: app.dataSources.defaultDS.entities.LcapUser }>, total: Integer };
    let userTableData: { list: List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping, lcapUser: app.dataSources.defaultDS.entities.LcapUser }>, total: Integer };

    onCreated(function created() {
        deptInit();
    })

    /* 初始化获取根部门数据 */
    function deptInit() {
        let deptList: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
        deptList = app.logics.LcapGetDeptList();
        if (nasl.util.HasValue(deptList)) {
            selectDept = nasl.util.ListFind(deptList, (item: { lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }) =>
                (!nasl.util.HasValue(item.lcapDepartment.parentDeptId)) || (!nasl.util.Contains(nasl.util.ListTransform(deptList, (item1: { lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }) => item1.lcapDepartment.deptId), item.lcapDepartment.parentDeptId))
            ).lcapDepartment;
        } else {
            createRootDept();
        }
        rootDeptId = selectDept.deptId;
        selectDeptIdTemp = selectDept.deptId;
        userReload();
        treeLoad();
    }

    /* 创建根部门数据 */
    function createRootDept() {
        selectDept = app.logics.LcapCreateRootDept();
    }

    /* 部门成员表格刷新 */
    function userReload() {
        nasl.util.Clear(userIds, 'deep');
        userTableData = app.logics.LcapGetDeptUsers([selectDept.deptId], $refs.el_table_3.currentPage, $refs.el_table_3.pageSize);
    }

    /* 树更新 */
    function treeLoad() {
        treeData = app.logics.LcapGetDeptList();
    }

    /* 搜索数据逻辑 */
    function searchDeptUser() {
        if (nasl.util.HasValue(search)) {
            searchDeptList = app.logics.LcapSearchDepts(search).list;
            searchUserList = app.logics.LcapSearchDeptUsers(search).list;
        } else {
            nasl.util.Clear(searchDeptList, 'shallow');
            nasl.util.Clear(searchUserList, 'shallow');
        }
    }

    /* 判断部门标识和名称是否重复 */
    function getDeptIdAndNameList() {
        let deptList: List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }>;
        let deptChildList: List<app.dataSources.defaultDS.entities.LcapDepartment>;
        deptChildList = app.logics.LcapGetChildDepts((function match(_value) {
            if (_value === true) {
                return (function match(_value) {
                    if (_value === true) {
                        return rootDeptId;
                    } else if (_value === false) {
                        return selectDept.parentDeptId;
                    } else {
                    }
                })(selectDept.deptId == rootDeptId);
            } else if (_value === false) {
                return inputDept.parentDeptId;
            } else {
            }
        })((selectDept.deptId == inputDept.parentDeptId) && (isUpdateDept != 2))).list;
        deptNameList = nasl.util.ListTransform(deptChildList, (item: app.dataSources.defaultDS.entities.LcapDepartment) => nasl.util.ToLower(item.name));
        if (nasl.util.Contains(deptNameList, nasl.util.ToLower(inputDept.name))) {
            nasl.util.Add(deptNameList, inputDept.name);
        }
        nasl.util.ListDistinct(deptNameList);
        if ((isUpdateDept == 1) && ((inputDept.parentDeptId == selectDept.parentDeptId) || (inputDept.parentDeptId == selectDept.deptId))) {
            nasl.util.Remove(deptNameList, selectDept.name);
        }
        deptList = app.logics.LcapGetDeptList();
        deptIdList = nasl.util.ListTransform(deptList, (item: { lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }) => nasl.util.ToLower(item.lcapDepartment.deptId));
        if (nasl.util.Contains(deptIdList, nasl.util.ToLower(inputDept.deptId))) {
            nasl.util.Add(deptIdList, inputDept.deptId);
        }
        nasl.util.ListDistinct(deptIdList);
        if (isUpdateDept == 1) {
            nasl.util.Remove(deptIdList, selectDept.deptId);
        }
    }

    /* 添加&编辑部门逻辑 */
    function submit() {
        getDeptIdAndNameList();
        if (!$refs.el_form_1.validated().valid) return;
        if (isUpdateDept == 1) {
            app.logics.LcapUpdateDepartment(inputDept, selectDept.deptId, selectDept.parentDeptId);
            toastInfo = '编辑成功';
        } else {
            inputDept = app.logics.LcapCreateDepartment(inputDept);
            toastInfo = '添加成功';
        }
        if (((selectDept.deptId == rootDeptId) && (isUpdateDept == 1)) || ((isUpdateDept == 0) && ((rootDeptId == null) || (rootDeptId == '')))) {
            deptInit();
        }
        selectDept = nasl.util.Clone(inputDept);
        selectDeptIdTemp = inputDept.deptId;
        treeLoad();
        userReload();
        $refs.el_dialog_1.close();
        nasl.ui.showMessage(`${toastInfo}`);
    }

    /* 设置部门主管选择器数据 */
    function setLeaderSelect(): List<{ lcapUserDeptMapping: app.dataSources.defaultDS.entities.LcapUserDeptMapping, lcapUser: app.dataSources.defaultDS.entities.LcapUser }> {
        let result;
        setLeaders = app.logics.LcapLoadDeptSetLeaderSelect(selectDept.deptId, null);
        result = setLeaders;
        return result;
    }

    /* 调整部门选择器数据 */
    function userDept(): List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }> {
        let result;
        userDepts = app.logics.LcapGetDeptList();
        result = userDepts;
        return result;
    }

    /* 编辑用户选择器数据 */
    function editUser(): List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }> {
        let result;
        editUsers = app.logics.LcapGetDeptList();
        result = editUsers;
        return result;
    }

    /* 上级部门选择器数据 */
    function parentDepts(): List<{ lcapDepartment: app.dataSources.defaultDS.entities.LcapDepartment }> {
        let result;
        parentDeptList = app.logics.LcapGetDeptList();
        result = parentDeptList;
        return result;
    }

    /* 添加用户选择器数据 */
    function addUser(): { list: List<{ lcapUser: app.dataSources.defaultDS.entities.LcapUser }>, total: Integer } {
        let result;
        addUsers = app.logics.LcapLoadDeptAddUserSelect(1, 999, selectDept.deptId, null);
        result = addUsers;
        return result;
    }

    /* 删除部门或移除部门用户 */
    function deleteDeptOrUser() {
        let msg: String;
        if (isDeptDelete) {
            msg = app.logics.LcapBatchDeleteDepartment([selectDept.id]);
            if (msg == '200') {
                selectDept = app.logics.LcapGetDept(deleteParentId);
                selectDeptIdTemp = selectDept.deptId;
                toastInfo = '删除成功';
                userReload();
                treeLoad();
                $refs.el_message_box_3.close();
            } else {
                toastInfo = msg;
            }
        } else {
            msg = app.logics.LcapBatchRemoveDeptUser(userIds, selectDept.deptId);
            if (nasl.util.HasValue(msg)) {
                toastInfo = msg;
            } else {
                toastInfo = '移除成功';
            }
            userReload();
            $refs.el_message_box_3.close();
        }
        nasl.ui.showMessage(`${toastInfo}`);
    }

    /* 设置or取消部门主管 */
    function enableDeptLeader() {
        if (isCancelLeader) {
            app.logics.LcapCancelDeptLeader(selectDept.deptId, currentUser.userId);
            toastInfo = '已取消主管';
        } else {
            app.logics.LcapSetDeptLeader(selectDept.deptId, currentUser.userId);
            toastInfo = '已设为主管';
        }
        userReload();
        $refs.el_message_box_1.close();
        nasl.ui.showMessage(`${toastInfo}`);
    }

    return <>
        <ElFlex direction="horizontal"
            mode="flex"
            justify="start"
            alignment="start"
            wrap={false}
            gutter={0}
            style="background-color:#FFF;border-top-left-radius:6px;border-bottom-left-radius:6px;border-top-right-radius:6px;border-bottom-right-radius:6px;margin-bottom:60px; --custom-start: auto; box-shadow: 0px 2px 12px rgba(0, 0, 0, .06);">
            {/* 左侧部门树 */}
            <ElFlex widthStretch="false"
                mode="block"
                direction="vertical"
                gutter={0}
                style="width:20%;border-top-left-radius:6px;border-bottom-left-radius:6px;border-top-right-radius:0px;border-bottom-right-radius:0px;border-right-color:#e5e5e5;border-right-width:1px;border-style:solid;border-top-width:0px;border-left-width:0px;border-bottom-width:0px;text-align:center;overflow:hidden; --custom-start: auto; align-self: stretch;">
                <ElFlex direction="horizontal"
                    widthStretch="false"
                    mode="flex"
                    justify="start"
                    alignment="start"
                    wrap={false}
                    style="width:100%;padding-top:14px;padding-left:24px;padding-right:24px;">
                    <ElText text="部门列表" />
                </ElFlex>
                <ElButton text="添加部门" type="primary" icon="Plus"
                    onClick={function click() {
                        $refs.el_form_1.resetForm();
                        isUpdateDept = 0;
                        nasl.util.Clear(inputDept, 'shallow');
                        inputDept.parentDeptId = rootDeptId;
                        getDeptIdAndNameList();
                        $refs.el_dialog_1.open();
                    }}
                    style="margin-top:15px;width:90%;" />
                <ElInput placeholder="搜索部门"
                    modelValue={$sync(search)}
                    clearable={true}
                    prefixIcon="Search"
                    onInput={function input(event) {
                        if (nasl.util.HasValue(event)) {
                            searchDeptUser();
                        } else {
                            treeLoad();
                        }
                    }}
                    style="width:90%;margin-top:12px;" />
                <ElFlex $if={nasl.util.HasValue(search)}
                    widthStretch="false"
                    gutter={12}
                    mode="flex"
                    wrap={false}
                    direction="vertical"
                    alignment="center"
                    justify="start"
                    style="width:100%;text-align:center;margin-top:12px;">
                    <ElFlex $if={nasl.util.HasValue(searchDeptList)}
                        direction="vertical"
                        gutter={0}
                        mode="block"
                        style="width:90%;text-align:left;">
                        <ElText text="部门" style="color:#999999;font-size:14px;" />
                        <ElTable dataSourceWatch={[]}
                            dataSource={searchDeptList}
                            widthStretch="false"
                            defaultField="createdTime"
                            defaultOrder="descending"
                            showHeader={false}
                            stripe={false}
                            heightStretch="false"
                            rowKey="deptId"
                            border={true}
                            highlightCurrentRow={true}
                            selectedValue={$sync(selectDept.deptId)}
                            style="min-width:100px;width:100%;margin-top:12px;">
                            <ElTableColumn
                                slotDefault={(current) => <ElFlex mode="flex"
                                    direction="vertical"
                                    justify="start"
                                    alignment="start"
                                    wrap={false}
                                    gutter={2}
                                    onClick={function click(event) {
                                        if (current.item.deptId == selectDept.deptId) {
                                        } else {
                                            selectDept = app.logics.LcapGetDept(current.item.deptId);
                                            userReload();
                                        }
                                        selectDeptIdTemp = selectDept.deptId;
                                    }}
                                    style="padding-top:2px;padding-bottom:2px;padding-left:16px;padding-right:8px; cursor: pointer;"
                                    $dynamicStyle={{
                                        backgroundColor: (current.item.deptId == selectDept.deptId) ? '#e8f7ff' : '#fff',
                                    }}>
                                    <ElText text={current.item.name}
                                        $dynamicStyle={{
                                            color: (current.item.deptId == selectDept.deptId) ? '#409eff' : '#333',
                                        }} />
                                    <ElText text={current.item.deptId} style="color:#999;" />
                                </ElFlex>}
                                slotHeader={(current) => <ElText text="表格列" />} />
                        </ElTable>
                    </ElFlex>
                    <ElFlex $if={nasl.util.HasValue(searchUserList)}
                        mode="block"
                        direction="vertical"
                        gutter={0}
                        style="width:90%;text-align:left;">
                        <ElText text="成员" style="color:#999999;font-size:14px;margin-bottom:16px;" />
                        <ElTable dataSourceWatch={[]}
                            dataSource={searchUserList}
                            widthStretch="false"
                            defaultField="lcapUserDeptMapping.createdTime"
                            defaultOrder="descending"
                            showHeader={false}
                            stripe={false}
                            heightStretch="false"
                            rowKey="lcapUserDeptMapping.userId"
                            border={true}
                            style="min-width:100px;width:100%;margin-top:12px;">
                            <ElTableColumn
                                slotDefault={(current) => <ElFlex mode="flex"
                                    direction="vertical"
                                    justify="start"
                                    alignment="start"
                                    wrap={false}
                                    gutter={2}
                                    onClick={function click(event) {
                                        searchUser = current.item.lcapUser;
                                        searchDeptId = current.item.lcapUserDeptMapping.deptId;
                                        searchOldDeptId = current.item.lcapUserDeptMapping.deptId;
                                        $refs.el_dialog_5.open();
                                    }}
                                    style="padding-top:8px;padding-bottom:8px;padding-left:16px;padding-right:8px; cursor: pointer;"
                                    $dynamicStyle={{
                                        backgroundColor: (current.item.lcapUser.userId == searchUser.userId) ? '#e8f7ff' : '#fff',
                                    }}>
                                    <ElText text={current.item.lcapUser.userName}
                                        $dynamicStyle={{
                                            color: (current.item.lcapUser.userId == searchUser.userId) ? '#409eff' : '#333',
                                        }} />
                                </ElFlex>}
                                slotHeader={(current) => <ElText text="表格列" />} />
                        </ElTable>
                    </ElFlex>
                    <ElFlex $if={(searchDeptList.length <= 0) && (searchUserList.length <= 0)}
                        direction="horizontal"
                        mode="block"
                        widthStretch="false"
                        style="width:90%;padding-top:80px;">
                        <ElText text="未搜到相关内容" style="color:#999;" />
                    </ElFlex>
                </ElFlex>

                {/* 部门树 */}
                <ElTree $if={!(nasl.util.HasValue(search))}
                    dataSourceWatch={[]}
                    dataSource={treeData}
                    valueField="lcapDepartment.deptId"
                    parentField="lcapDepartment.parentDeptId"
                    textField="lcapDepartment.name"
                    checkStrictly={true}
                    renderAfterExpand={true}
                    highlightCurrent={true}
                    checkOnClickNode={true}
                    expandOnClickNode={false}
                    autoExpandParent={true}
                    onNodeClick={function nodeclick(event) {
                        selectDept.deptId = event.value;
                        if (selectDeptIdTemp == selectDept.deptId) {
                        } else {
                            selectDept = app.logics.LcapGetDept(selectDept.deptId);
                            userReload();
                        }
                        selectDeptIdTemp = selectDept.deptId;
                    }}
                    style="width:100%;margin-top:12px;" />
            </ElFlex>

            {/* 右侧部门成员 */}
            <ElFlex widthStretch="false"
                mode="block"
                direction="vertical"
                gutter={0}
                style="width:80%;background-color:#FFFFFF;padding-top:14px;padding-bottom:18px;padding-left:24px;padding-right:24px;border-top-right-radius:6px;border-bottom-right-radius:6px;border-top-left-radius:0px;border-bottom-left-radius:0px;border-right-color:#e5e5e5; --custom-start: auto; min-height: calc(100vh - 110px); align-self: stretch">
                <ElFlex direction="horizontal"
                    widthStretch="false"
                    mode="flex"
                    justify="start"
                    wrap={false}
                    alignment="center"
                    gutter={16}
                    style="width:100%;padding-top:10px;padding-bottom:16px;">
                    <ElFlex direction="horizontal"
                        widthStretch="false"
                        heightStretch="false"
                        mode="flex"
                        alignment="center"
                        justify="center"
                        wrap={false}
                        gutter={0}
                        style="width:45px;height:45px;background-color:#EBF2FF;border-top-left-radius:8px;border-bottom-left-radius:8px;border-top-right-radius:8px;border-bottom-right-radius:8px;">
                        <ElIcon name="OfficeBuilding" style="color:#337EFF;font-size:24px;" />
                    </ElFlex>
                    <ElFlex mode="flex"
                        direction="vertical"
                        alignment="start"
                        wrap={false}
                        justify="center"
                        gutter={2}>
                        <ElText text={selectDept.name} />
                        <ElText text={selectDept.deptId}
                            style="font-size:14px;color:#999;" />
                    </ElFlex>
                </ElFlex>

                <ElFlex direction="horizontal"
                    mode="flex"
                    alignment="start"
                    wrap={false}
                    gutter={16}
                    justify="end"
                    style="padding-top:18px;padding-bottom:16px;">
                    <ElDropdown disabled={!(nasl.util.HasValue(selectDept.deptId))}
                        slotItems={(current) => <>
                            <ElDropdownItem onClick={function click(event) {
                                if (nasl.util.HasValue(userIds)) {
                                    isBatchDept = true;
                                    batchDeptId = selectDept.deptId;
                                    $refs.el_dialog_4.open();
                                } else {
                                    nasl.ui.showMessage("请先选择部门成员");
                                }
                                return;
                            }}>
                                <ElText text="调整部门" color="default" />
                            </ElDropdownItem>
                            <ElDropdownItem disabled={selectDept.deptId == rootDeptId} onClick={function click(event) {
                                    if (nasl.util.HasValue(userIds)) {
                                        isDeptDelete = false;
                                        $refs.el_message_box_4.open();
                                    } else {
                                        nasl.ui.showMessage("请先选择部门成员");
                                    }
                                    return;
                                }}>
                                <ElText text="批量移除" color="error" />
                            </ElDropdownItem>
                        </>}>
                        <ElButton text="批量管理"
                            icon="ArrowDown"
                            link={false}
                            disabled={!(nasl.util.HasValue(selectDept.deptId))} />
                    </ElDropdown>
                    <ElDropdown disabled={!(nasl.util.HasValue(selectDept.deptId))}
                        slotItems={(current) => <>
                            <ElDropdownItem onClick={function click(event) {
                                $refs.el_form_1.resetForm();
                                isUpdateDept = 1;
                                inputDept = nasl.util.Clone(selectDept);
                                getDeptIdAndNameList();
                                $refs.el_dialog_1.open();
                                return;
                            }}>
                                <ElText text="编辑部门" color="default" />
                            </ElDropdownItem>
                            <ElDropdownItem onClick={function click(event) {
                                $refs.el_form_1.resetForm();
                                isUpdateDept = 2;
                                nasl.util.Clear(inputDept, 'shallow');
                                inputDept.parentDeptId = selectDept.deptId;
                                getDeptIdAndNameList();
                                $refs.el_dialog_1.open();
                                return;
                            }}>
                                <ElText text="添加子部门" color="default" />
                            </ElDropdownItem>
                            <ElDropdownItem onClick={function click(event) {
                                userId = null;
                                $refs.el_dialog_2.open();
                                return;
                            }}>
                                <ElText text="设置部门主管" color="default" />
                            </ElDropdownItem>
                            <ElDropdownItem disabled={selectDept.deptId == rootDeptId}
                                onClick={function click(event) {
                                    let childList: List<app.dataSources.defaultDS.entities.LcapDepartment>;
                                    isDeptDelete = true;
                                    childList = app.logics.LcapGetChildDepts(selectDept.parentDeptId).list;
                                    deleteParentId = null;
                                    if (childList.length > 1) {
                                        for (const [index, item] of ListEntries(childList, 0)) {
                                            if ((!(nasl.util.HasValue(deleteParentId))) && (selectDept.deptId != item.deptId)) {
                                                deleteParentId = item.deptId;
                                            } else {
                                            }
                                        }

                                    } else {
                                        deleteParentId = selectDept.parentDeptId;
                                    }
                                    $refs.el_message_box_3.open();
                                    return;
                                }}>
                                <ElText text="删除" color="error" />
                            </ElDropdownItem>
                        </>}>
                        <ElButton text="部门管理" icon="ArrowDown" link={false} disabled={!(nasl.util.HasValue(selectDept.deptId))} />
                    </ElDropdown>
                    <ElButton text="添加用户"
                        type="primary"
                        icon="Plus"
                        disabled={!(nasl.util.HasValue(selectDept.deptId))}
                        onClick={function click() {
                            nasl.util.Clear(inputUser, 'deep');
                            $refs.el_dialog_3.open();
                        }} />
                </ElFlex>

                {/* 部门成员表格 */}
                <ElTable ref="el_table_3"
                    widthStretch="false"
                    dataSourceWatch={[]}
                    dataSource={userTableData.list}
                    border={false}
                    pagination={true}
                    columnConfig={false}
                    stripe={true}
                    showTotal={true}
                    showJumper={true}
                    defaultPageSize={20}
                    defaultOrder="descending"
                    defaultField="lcapUserDeptMapping.createdTime"
                    rowKey="lcapUserDeptMapping.userId"
                    selectedValues={$sync(userIds)}
                    style="width:100%;">
                    <ElTableColumn
                        type="selection"
                        slotHeader={(current) => <ElText text="表格列" />} />
                    <ElTableColumn
                        slotDefault={(current) => <ElText text={current.item.lcapUser.userName} />}
                        slotHeader={(current) => <ElText text="用户名" />} />
                    <ElTableColumn
                        slotDefault={(current) => <ElText text={current.item.lcapUser.email} />}
                        slotHeader={(current) => <ElText text="邮箱" />} />
                    <ElTableColumn
                        slotDefault={(current) => <ElTag $if={current.item.lcapUserDeptMapping.isDeptLeader == 1} text="部门主管" type="primary" style="background-color:#ECF5FF;color:#409EFF;" />}
                        slotHeader={(current) => <ElText text="职位" />} />
                    <ElTableColumn
                        isFixed={true}
                        fixed="right"
                        style="width:320px;"
                        slotDefault={(current) => <ElFlex
                            direction="horizontal"
                            gutter={12}
                            mode="flex"
                            wrap={false}
                            justify="start"
                            alignment="center">
                            <ElLink $if={current.item.lcapUserDeptMapping.isDeptLeader == 0}
                                text="设为部门主管"
                                type="primary"
                                onClick={function click(event) {
                                    isCancelLeader = false;
                                    currentUser = nasl.util.Clone(current.item.lcapUser);
                                    $refs.el_message_box_1.open();
                                    return;
                                }} />
                            <ElLink $if={current.item.lcapUserDeptMapping.isDeptLeader == 1}
                                text="取消部门主管"
                                type="primary"
                                onClick={function click(event) {
                                    isCancelLeader = true;
                                    currentUser = nasl.util.Clone(current.item.lcapUser);
                                    $refs.el_message_box_5.open();
                                    return;
                                }} />
                            <ElLink text="调整部门"
                                type="primary"
                                onClick={function click(event) {
                                    isBatchDept = false;
                                    currentUser = nasl.util.Clone(current.item.lcapUser);
                                    batchDeptId = selectDept.deptId;
                                    $refs.el_dialog_4.open();
                                    return;
                                }} />
                            <ElLink text="移除"
                                type="danger"
                                disabled={current.item.lcapUserDeptMapping.deptId == rootDeptId}
                                onClick={function click(event) {
                                    currentUser = nasl.util.Clone(current.item.lcapUser);
                                    $refs.el_message_box_2.open();
                                    return;
                                }} />
                        </ElFlex>}
                        slotHeader={(current) => <ElText text="操作" />} />
                </ElTable>
            </ElFlex>
        </ElFlex>

        {/* 添加/编辑部门弹窗 */}
        <ElDialog ref="el_dialog_1"
            closeOnClickModal={false}
            width="30%"
            onOpen={function open() {
                parentDepts();
            }}
            style="padding-left:24px;padding-right:24px;padding-top:24px;padding-bottom:24px;"
            slotHeader={(current) => <>
                <ElText $if={isUpdateDept == 0} text="添加部门" />
                <ElText $if={isUpdateDept == 1} text="编辑部门" />
                <ElText $if={isUpdateDept == 2} text="添加子部门" />
            </>}
            slotFooter={(current) => <ElFlex direction="horizontal" mode="flex" alignment="start" wrap={false} gutter={16} justify="end">
                <ElButton text="确定" type="primary" onClick={function click() { submit(); return; }} />
                <ElButton text="取消" type=""
                    onClick={function click() {
                        $refs.el_dialog_1.close();
                        return;
                    }} />
            </ElFlex>}>
            <ElForm ref="el_form_1"
                labelPosition="top"
                inlineMessage={false}
                scrollToError={true}>
                <ElFlex direction="horizontal" mode="block" style="margin-bottom:24px;">
                    <ElFormInput modelValue={$sync(inputDept.name)}
                        rules={[nasl.validation.filled(), nasl.validation.unique(deptNameList), nasl.validation.maxLength(50)]}
                        isRequired={true}
                        clearable={true}
                        placeholder="请输入部门名称"
                        maxlength={50}
                        onBlur={function blur(event) {
                            inputDept.name = nasl.util.Trim(inputDept.name);
                        }}
                        style="width:100%;"
                        slotLabel={() => <ElText text="部门名称" />} />
                </ElFlex>
                <ElFlex direction="horizontal" mode="block" style="margin-bottom:24px;">
                    <ElFormInput modelValue={$sync(inputDept.deptId)}
                        rules={[nasl.validation.filled(), nasl.validation.unique(deptIdList), nasl.validation.maxLength(50)]}
                        isRequired={true}
                        clearable={true}
                        placeholder="请输入部门标识"
                        maxlength={50}
                        onBlur={function blur(event) {
                            inputDept.deptId = nasl.util.Trim(inputDept.deptId);
                        }}
                        style="width:100%;"
                        slotLabel={() => <ElText text="部门标识" />} />
                </ElFlex>
                <ElFlex direction="horizontal" mode="block">
                    <ElFormTreeSelect $if={!(((selectDept.deptId == rootDeptId) && (isUpdateDept == 1)))}
                        placeholder="请选择部门"
                        modelValue={$sync(inputDept.parentDeptId)}
                        dataSource={parentDeptList}
                        dataSourceWatch={[]}
                        valueField="lcapDepartment.deptId"
                        parentField="lcapDepartment.parentDeptId"
                        textField="lcapDepartment.name"
                        disabled={isUpdateDept == 2}
                        filterable={true}
                        renderAfterExpand={true}
                        highlightCurrent={true}
                        clearable={true}
                        checkOnClickNode={true}
                        indent={10}
                        multiple={false}
                        isRequired={true}
                        rules={[nasl.validation.filled()]}
                        expandOnClickNode={false}
                        checkStrictly={true}
                        virtualize={false}
                        onCheckChange={function checkChange(value) {
                            getDeptIdAndNameList();
                        }}
                        style="width:100%;"
                        slotLabel={(current) => <ElText text="上级部门" />} />
                </ElFlex>
            </ElForm>
        </ElDialog>

        {/* 设置部门主管弹窗 */}
        <ElDialog ref="el_dialog_2"
            closeOnClickModal={false}
            width="30%"
            onOpen={function open() {
                setLeaderSelect();
            }}
            style="padding-left:24px;padding-right:24px;padding-top:24px;padding-bottom:24px;"
            slotHeader={(current) => <ElText text="设置部门主管" />}
            slotFooter={(current) => <ElFlex direction="horizontal" mode="flex" alignment="start" wrap={false} gutter={16} justify="end">
                <ElButton text="确定" type="primary"
                    onClick={function click() {
                        if (!$refs.el_form_2.validated().valid) return;
                        app.logics.LcapSetDeptLeader(selectDept.deptId, userId);
                        toastInfo = '已设为主管';
                        $refs.el_dialog_2.close();
                        userReload();
                        nasl.ui.showMessage(`${toastInfo}`);
                        return;
                    }} />
                <ElButton text="取消" type=""
                    onClick={function click() {
                        $refs.el_dialog_2.close();
                        return;
                    }} />
            </ElFlex>}>
            <ElForm ref="el_form_2" labelPosition="top">
                <ElFormSelect modelValue={$sync(userId)}
                    dataSourceWatch={[]}
                    dataSource={setLeaders}
                    textField="lcapUser.userName"
                    valueField="lcapUser.userId"
                    filterable={true}
                    placeholder="请选择用户"
                    isRequired={true}
                    rules={[nasl.validation.filled()]}
                    virtualize={true}
                    style="width:100%;"
                    slotLabel={() => <ElText text="部门主管" />} />
            </ElForm>
        </ElDialog>

        {/* 添加用户弹窗 */}
        <ElDialog ref="el_dialog_3"
            closeOnClickModal={false}
            width="30%"
            onOpen={function open() {
                addUser();
            }}
            style="padding-left:24px;padding-right:24px;padding-top:24px;padding-bottom:24px;"
            slotHeader={() => <ElText text="添加用户" />}
            slotFooter={() => <ElFlex direction="horizontal" mode="flex" alignment="start" wrap={false} gutter={16} justify="end">
                <ElButton text="确定" type="primary"
                    onClick={function click() {
                        let addList: List<String>;
                        if (!$refs.el_form_3.validated().valid) return;
                        addList = nasl.util.Clone(inputUser);
                        app.logics.LcapBatchAddDeptUser(addList, selectDept.deptId);
                        toastInfo = '添加成功';
                        userReload();
                        $refs.el_dialog_3.close();
                        nasl.ui.showMessage(`${toastInfo}`);
                        return;
                    }} />
                <ElButton text="取消" type=""
                    onClick={function click() {
                        $refs.el_dialog_3.close();
                        return;
                    }} />
            </ElFlex>}>
            <ElForm ref="el_form_3"
                showMessage={false}
                labelPosition="top">
                <ElFlex direction="horizontal" mode="block" style="margin-bottom:24px;">
                    <ElFormSelect modelValue={$sync(inputUser)}
                        dataSourceWatch={[]}
                        dataSource={addUsers.list}
                        textField="lcapUser.userName"
                        valueField="lcapUser.userId"
                        filterable={true}
                        placeholder="请选择用户"
                        isRequired={true}
                        rules={[nasl.validation.filled(), nasl.validation.notEquals('[]')]}
                        multiple={true}
                        virtualize={true}
                        style="width:100%;"
                        slotLabel={() => <ElText text="用户名称" />} />
                </ElFlex>
                <ElFlex direction="horizontal" mode="block">
                    <ElFormInput modelValue={$sync(selectDept.name)}
                        isRequired={true}
                        clearable={false}
                        placeholder="部门"
                        disabled={true}
                        style="width:100%;"
                        slotLabel={() => <ElText text="所属部门" />} />
                </ElFlex>
            </ElForm>
        </ElDialog>

        {/* 调整部门弹窗 */}
        <ElDialog ref="el_dialog_4"
            closeOnClickModal={false}
            width="30%"
            onOpen={function open() {
                userDept();
            }}
            style="padding-left:24px;padding-right:24px;padding-top:24px;padding-bottom:24px;"
            slotHeader={(current) => <ElText text="调整部门" />}
            slotFooter={(current) => <ElFlex direction="horizontal" mode="flex" alignment="start" wrap={false} gutter={16} justify="end">
                <ElButton text="确定" type="primary"
                    onClick={function click() {
                        let msg: String;
                        if (!$refs.el_form_4.validated().valid) return;
                        if (isBatchDept) {
                            msg = app.logics.LcapBatchUpdateDeptUser(userIds, batchDeptId, selectDept.deptId);
                        } else {
                            msg = app.logics.LcapBatchUpdateDeptUser([currentUser.userId], batchDeptId, selectDept.deptId);
                        }
                        if (nasl.util.HasValue(msg)) {
                            toastInfo = msg;
                        } else {
                            toastInfo = '调整成功';
                        }
                        userReload();
                        $refs.el_dialog_4.close();
                        nasl.ui.showMessage(`${toastInfo}`);
                        return;
                    }} />
                <ElButton text="取消" type=""
                    onClick={function click() {
                        $refs.el_dialog_4.close();
                        return;
                    }} />
            </ElFlex>}>
            <ElForm ref="el_form_4" labelPosition="top">
                <ElFormTreeSelect placeholder="请选择部门"
                    modelValue={$sync(batchDeptId)}
                    dataSource={userDepts}
                    dataSourceWatch={[]}
                    valueField="lcapDepartment.deptId"
                    parentField="lcapDepartment.parentDeptId"
                    textField="lcapDepartment.name"
                    filterable={true}
                    renderAfterExpand={true}
                    highlightCurrent={true}
                    clearable={true}
                    checkOnClickNode={true}
                    indent={10}
                    multiple={false}
                    isRequired={true}
                    rules={[nasl.validation.filled()]}
                    checkStrictly={true}
                    style="width:100%;"
                    slotLabel={() => <ElText text="所属部门" />} />
            </ElForm>
        </ElDialog>

        {/* 编辑用户弹窗 */}
        <ElDialog ref="el_dialog_5"
            closeOnClickModal={false}
            width="30%"
            onOpen={function open() {
                editUser();
            }}
            style="padding-left:24px;padding-right:24px;padding-top:24px;padding-bottom:24px;"
            slotHeader={(current) => <ElText text="编辑用户" />}
            slotFooter={(current) => <ElFlex direction="horizontal" mode="flex" alignment="start" wrap={false} gutter={16} justify="end">
                <ElButton text="确定" type="primary"
                    onClick={function click() {
                        if (!$refs.el_form_5.validated().valid) return;
                        if (searchDeptId == searchOldDeptId) {
                        } else {
                            app.logics.LcapBatchUpdateDeptUser([searchUser.userId], searchDeptId, searchOldDeptId);
                        }
                        searchDeptUser();
                        userReload();
                        $refs.el_dialog_5.close();
                        return;
                    }} />
                <ElButton text="取消" type=""
                    onClick={function click() {
                        $refs.el_dialog_5.close();
                        return;
                    }} />
            </ElFlex>}>
            <ElForm ref="el_form_5" labelPosition="top">
                <ElFlex direction="horizontal" mode="block" style="margin-bottom:24px;">
                    <ElFormInput modelValue={$sync(searchUser.userName)}
                        isRequired={true}
                        clearable={false}
                        placeholder="用户名"
                        disabled={true}
                        style="width:100%;"
                        slotLabel={() => <ElText text="用户名" />} />
                </ElFlex>
                <ElFlex direction="horizontal" mode="block">
                    <ElFormTreeSelect placeholder="请选择部门"
                        modelValue={$sync(searchDeptId)}
                        dataSource={editUsers}
                        dataSourceWatch={[]}
                        valueField="lcapDepartment.deptId"
                        parentField="lcapDepartment.parentDeptId"
                        textField="lcapDepartment.name"
                        filterable={true}
                        renderAfterExpand={true}
                        highlightCurrent={true}
                        clearable={true}
                        checkOnClickNode={true}
                        indent={10}
                        multiple={false}
                        isRequired={true}
                        rules={[nasl.validation.filled()]}
                        checkStrictly={true}
                        style="width:100%;"
                        slotLabel={() => <ElText text="所属部门" />} />
                </ElFlex>
            </ElForm>
        </ElDialog>

        {/* 设置为部门主管确认 */}
        <ElMessageBox ref="el_message_box_1"
            type="confirm"
            iconType="warning"
            title="设置为部门主管"
            showCancelButton={true}
            closeOnClickModal={false}
            onConfirm={function confirm() {
                enableDeptLeader();
            }}
            onCancel={() => $refs.el_message_box_1.close()}>
            <ElText text={`确定将"${currentUser.userName}"设为部门主管吗？`} />
        </ElMessageBox>

        {/* 取消部门主管确认 */}
        <ElMessageBox ref="el_message_box_5"
            type="confirm"
            iconType="warning"
            title="取消部门主管"
            showCancelButton={true}
            closeOnClickModal={false}
            onConfirm={function confirm() {
                enableDeptLeader();
            }}
            onCancel={() => $refs.el_message_box_5.close()}>
            <ElText text={`确定取消"${currentUser.userName}"的部门主管吗？`} />
        </ElMessageBox>

        {/* 移除用户确认 */}
        <ElMessageBox ref="el_message_box_2"
            type="confirm"
            iconType="warning"
            title="移除"
            showCancelButton={true}
            closeOnClickModal={false}
            onConfirm={function confirm() {
                let msg: String;
                msg = app.logics.LcapBatchRemoveDeptUser([currentUser.userId], selectDept.deptId);
                if (nasl.util.HasValue(msg)) {
                    toastInfo = msg;
                } else {
                    toastInfo = '移除成功';
                }
                userReload();
                $refs.el_message_box_2.close();
                nasl.ui.showMessage(`${toastInfo}`);
            }}
            onCancel={() => $refs.el_message_box_2.close()}>
            <ElText text={`确定移除"${currentUser.userName}"吗？`} />
        </ElMessageBox>

        {/* 删除部门确认 */}
        <ElMessageBox ref="el_message_box_3"
            type="confirm"
            iconType="warning"
            title="删除"
            showCancelButton={true}
            closeOnClickModal={false}
            onConfirm={function confirm() {
                deleteDeptOrUser();
            }}
            onCancel={() => $refs.el_message_box_3.close()}>
            <ElText text="确定删除所选部门？" />
        </ElMessageBox>

        {/* 批量移除成员确认 */}
        <ElMessageBox ref="el_message_box_4"
            type="confirm"
            iconType="warning"
            title="移除"
            showCancelButton={true}
            closeOnClickModal={false}
            onConfirm={function confirm() {
                deleteDeptOrUser();
            }}
            onCancel={() => $refs.el_message_box_4.close()}>
            <ElText text="确定移除所选成员？" />
        </ElMessageBox>
    </>
}
</file>
