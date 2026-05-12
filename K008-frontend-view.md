## 前端页面 - 基本知识

### 说明

本项目全部使用一种新的语言和框架叫 NASL，NaturalTS 是它的 TS 表示，可以认为 NaturalTS = NASL。它的语法和 TypeScript、React 以及 Vue 的 TSX 写法有很多相似的地方，使用的组件库是略微改造过的 Element Plus。

逻辑和表达式部分，请务必在对 NASL - NaturalTS 语言有了解的情况下再进行书写。否则请先阅读 nasl-book 里的相关内容。

前端页面部分，请你在书写时尽量回忆 Vue 的 TSX 写法和 Element Plus 的 API，但也要注意 NaturalTS 特有的区别。

**注意：在 markdown 文件中为了描述方便，用`<file path="...">...content...</file>`包裹表示`src`路径下需要写的文件路径和内容。如果直接是 src 目录中的文件，则不需要包裹 file 标签或代码块标记。**

### 示例代码

// 每个逻辑的命名规则如下：[逻辑的用途名]_[引用的组件名]_[根据情况唯一标识（可选）]

<file path="app.logics.loadStudentForTable.ts">
$Logic({
    title: '获取学生列表',
    description: '从数据库中获取学生列表',
    returnDescription: '学生列表分页结果',
    directory: 'education_system(教育系统)'
})
export function loadStudentForTable(
    /** 页码 */
    page: Integer,
    /** 每页条数 */
    size: Integer,
    /** 排序字段 */
    sort: String,
    /** 排序方向 */
    order: String,
    /** 学生过滤条件 */
    filter: app.dataSources.defaultDS.entities.Student
): {
    /** 学生和学校关联列表 */
    list: List<{
        /** 学生信息 */
        student: app.dataSources.defaultDS.entities.Student,
        /** 学校信息 */
        school: app.dataSources.defaultDS.entities.School
    }>,
    /** 总条数 */
    total: Integer
} {
    $Return({
        description: '学生列表分页结果',
        autoInferType: true
    })
    let result;
    result = PAGINATE(FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
    .LEFT_JOIN(app.dataSources.defaultDS.entities.SchoolEntity, School => ON(Student.schoolId == School.id)
    .WHERE(LIKE(Student.name, filter.name) && Student.age == filter.age && Student.schoolId == filter.schoolId && Student.status == filter.status)
    .SELECT({
        student: Student,
        school: School,
    })
    .ORDER_BY((resultItem) => [[resultItem[sort], order]])
    )), page, size);
    return result;
}
</file>

<file path="app.logics.loadStudentSchoolForSelect.ts">
$Logic({
    title: '获取学校列表',
    description: '从数据库中获取学校列表用于选择框',
    returnDescription: '学校列表结果',
    directory: 'education_system(教育系统)'
})
export function loadStudentSchoolForSelect(
    /** 地址过滤条件 */
    filterByAddress: String
): List<{
    /** 学校信息 */
    school: app.dataSources.defaultDS.entities.School
}> {
    $Return({
        description: '学校列表结果',
        autoInferType: true
    })
    let result;
    result = FROM(app.dataSources.defaultDS.entities.SchoolEntity, School => $()
    .WHERE(LIKE(School.address, filterByAddress))
    .SELECT({
        school: School,
    }));
    return result;
}
</file>

<file path="app.frontendTypes.pc.frontends.pc.views.dashboard.views.student.tsx">
$View({
    title: "学生管理",
    description: "学生信息的增删改查及关联学校管理",
    crumb: "学生管理",
    auth: false,
    isIndex: false,
})
export function student(
    /** 页面参数 */
    param1: String
) {
    $Variable({
        description: '表单输入数据',
        directory: 'education_system(教育系统)'
    })
    let input: app.dataSources.defaultDS.entities.Student;

    $Variable({
        description: '筛选条件',
        directory: 'education_system(教育系统)'
    })
    let filter: app.dataSources.defaultDS.entities.Student;

    $Variable({
        description: '是否为更新操作',
        directory: 'education_system(教育系统)'
    })
    let isUpdate: Boolean;

    $Variable({
        description: '待删除的学生（确认弹窗绑定与删除入参）',
        directory: 'education_system(教育系统)'
    })
    let deleteStudent: app.dataSources.defaultDS.entities.Student;

    onCreated(function init() {
        nasl.util.Clear(filter, 'deep');
        return;
    })

    return <>
        <ElFlex
            direction="vertical"
            mode="block">
            <ElFlex>
                <ElForm
                    inline={true}
                    labelWidth={80}
                    style="margin-bottom: -12px;">
                    <ElFormInput
                        placeholder="请输入名称"
                        modelValue={$sync(filter.name)}
                        slotLabel={() => <ElText
                            text="名称" />} />
                    <ElFormInputNumber
                        theme="column"
                        placeholder="请输入年龄"
                        modelValue={$sync(filter.age)}
                        slotLabel={() => <ElText
                            text="年龄" />} />
                    <ElFormSelect
                        clearable={true}
                        placeholder="请选择状态"
                        dataSource={nasl.util.EnumToList<app.enums.StudentStatus>()}
                        textField="text"
                        valueField="item"
                        modelValue={$sync(filter.status)}
                        slotLabel={() => <ElText
                            text="状态" />} />
                    <ElFormSelect
                        clearable={true}
                        placeholder="请选择学校"
                        dataSource={app.logics.loadStudentSchoolForSelect(null)}
                        textField="school.name"
                        valueField="school.id"
                        modelValue={$sync(filter.schoolId)}
                        slotLabel={() => <ElText
                            text="学校" />} />
                    <ElButton
                        type="primary"
                        text="查 询"
                        onClick={function reload() {
                            $refs.el_table_1.reload();
                            return;
                        }} />
                </ElForm>
            </ElFlex>
            <ElFlex
                alignment="center"
                justify="end"
                style="width: 100%;margin-bottom: 16px">
                <ElButton
                    type="primary"
                    text="创 建"
                    onClick={function create() {
                        isUpdate = false;
                        input = new app.dataSources.defaultDS.entities.Student();
                        $refs.el_dialog_save_1.open();
                        return;
                    }} />
            </ElFlex>
            <ElTable ref="el_table_1"
                dataSource={app.logics.loadStudentForTable($self.currentPage, $self.pageSize, $self.sort, 'desc', filter)}
                rowKey="student.id"
                pagination={true}
                defaultPageSize={20}
                defaultCurrentPage={1}>
                <ElTableColumn
                    prop="student.createdTime"
                    style="width: 180px"
                    slotHeader={() => <ElText
                        text="创建时间" />}
                    slotDefault={(current) => <ElText
                        text={current.item.student.createdTime} />} />
                <ElTableColumn
                    prop="student.name"
                    style="width: 120px"
                    slotHeader={() => <ElText
                        text="名称" />}
                    slotDefault={(current) => <ElText
                        text={current.item.student.name} />} />
                <ElTableColumn
                    prop="student.age"
                    style="width: 80px"
                    slotHeader={() => <ElText
                        text="年龄" />}
                    slotDefault={(current) => <ElText
                        text={current.item.student.age} />} />
                <ElTableColumn
                    prop="student.status"
                    style="width: 120px"
                    slotHeader={() => <ElText
                        text="状态" />}
                    slotDefault={(current) => <ElText
                        text={current.item.student.status} />} />
                <ElTableColumn
                    prop="student.schoolId"
                    style="width: 160px"
                    slotHeader={() => <ElText
                        text="学校" />}
                    slotDefault={(current) => <ElText
                        text={current.item.school.name} />} />
                <ElTableColumn
                    style="width: 120px"
                    isFixed={true}
                    fixed="right"
                    slotHeader={() => <ElText
                        text="操作" />}
                    slotDefault={(current) => <ElFlex>
                        <ElLink
                            text="修改"
                            onClick={function modify() {
                                isUpdate = true;
                                input = nasl.util.Clone(current.item.student);
                                $refs.el_dialog_save_1.open();
                                return;
                            }} />
                        <ElLink
                            text="删除"
                            onClick={function remove() {
                                deleteStudent = nasl.util.Clone(current.item.student);
                                $refs.el_message_box_1.open();
                                return;
                            }} />
                    </ElFlex>} />
            </ElTable>
        </ElFlex>
        <ElDialog ref="el_dialog_save_1"
            onClose={function close() {
                $refs.el_dialog_save_form_1.resetForm();
                return;
            }}
            slotHeader={() => <>
                <ElText
                    $if={isUpdate}
                    text="修改" />
                <ElText
                    $if={!(isUpdate)}
                    text="创建" />
            </>}
            slotFooter={() => <ElFlex
                justify="center"
                alignment="center">
                <ElButton
                    $if={isUpdate}
                    type="primary"
                    text="提交修改"
                    onClick={function updateSubmit() {
                        let result: { valid: nasl.core.Boolean } = $refs.el_dialog_save_form_1.validated();
                        if (result.valid) {
                            app.dataSources.defaultDS.entities.StudentEntity.update(input, (item: app.dataSources.defaultDS.entities.StudentEntity) => [item.id, item.name, item.age, item.status, item.schoolId]);
                            $refs.el_dialog_save_1.close();
                            $refs.el_table_1.reload();
                        } else {
                        }
                        return;
                    }} />
                <ElButton
                    $if={!(isUpdate)}
                    type="primary"
                    text="立即创建"
                    onClick={function submit() {
                        let result: { valid: nasl.core.Boolean } = $refs.el_dialog_save_form_1.validated();
                        if (result.valid) {
                            app.dataSources.defaultDS.entities.StudentEntity.create(input);
                            $refs.el_dialog_save_1.close();
                            $refs.el_table_1.reload();
                        } else {
                        }
                        return;
                    }} />
            </ElFlex>}>
            <ElForm ref="el_dialog_save_form_1"
                labelWidth={100}>
                <ElRow>
                    <ElCol span={12}>
                        <ElFormInput
                            placeholder="请输入名称"
                            modelValue={$sync(input.name)}
                            rules={[filled(), maxLength(20)]}
                            slotLabel={() => <ElText
                                text="名称" />} />
                        <ElFormInputNumber
                            theme="column"
                            placeholder="请输入年龄"
                            modelValue={$sync(input.age)}
                            rules={[required(), integer()]}
                            slotLabel={() => <ElText
                                text="年龄" />} />
                    </ElCol>
                    <ElCol span={12}>
                        <ElFormSelect
                            clearable={true}
                            placeholder="请选择状态"
                            dataSource={nasl.util.EnumToList<app.enums.StudentStatus>()}
                            textField="text"
                            valueField="item"
                            modelValue={$sync(input.status)}
                            rules={[required()]}
                            slotLabel={() => <ElText
                                text="状态" />} />
                        <ElFormSelect
                            clearable={true}
                            placeholder="请选择学校"
                            dataSource={app.logics.loadStudentSchoolForSelect(null)}
                            textField="school.name"
                            valueField="school.id"
                            modelValue={$sync(input.schoolId)}
                            rules={[required()]}
                            slotLabel={() => <ElText
                                text="学校" />} />
                    </ElCol>
                </ElRow>
            </ElForm>
        </ElDialog>
        <ElMessageBox ref="el_message_box_1"
            type="confirm"
            iconType="warning"
            title="删除学生"
            showCancelButton={true}
            closeOnClickModal={false}
            onConfirm={function confirm() {
                app.dataSources.defaultDS.entities.StudentEntity.delete(deleteStudent.id);
                $refs.el_table_1.reload();
                $refs.el_message_box_1.close();
                nasl.ui.showMessage('删除成功');
                return;
            }}
            onCancel={function cancel() {
                $refs.el_message_box_1.close();
                return;
            }}>
            <ElText
                text={`确认删除学生：${deleteStudent.name}？`} />
        </ElMessageBox>
    </>
}
</file>

**注意：**
- **推荐**：单变量筛选，如 filterByAddress, filterByAge 等，loadSelect(filterByAddress: string)。直接赋值或传入 null 清空筛选条件。loadSelect(null)
- **禁止**：`loadSelect('')` 等用空字符串“清空”筛选条件。
- **推荐**：但 create、update 中关于 enabled 相关的参数，尽量传 truthy 值。如 createCategory(enabled: boolean); createCategory(true);
- **推荐**：在逻辑中更新实体时，建议使用 update 方法的第二个参数指定更新后返回的字段列表，如 `app.dataSources.defaultDS.entities.StudentEntity.update(input, (item: app.dataSources.defaultDS.entities.StudentEntity) => [item.id, item.name, item.age, item.status, item.schoolId])`。这样可以避免或遗漏字段。

### 跳转页面和弹出消息

```tsx
declare namespace nasl.ui {
  /* 在页面上弹出消息，仅适用于事件逻辑 */
  export function showMessage(text: Any): void;
  /** 跳转到指定页面
   * @example nasl.ui.destination(app.frontendTypes.pc.frontends.pc.views.dashboard.views.student, { param1: 'value1', param2, ... })
   * pageType 为 namespace，如 pc 或者 m，必填
   * param1, param2 为可选参数，具体看要跳转的页面是否有入参，参数名需和页面定义的入参一致。
   */
  export function destination(path: String, args: object): void;
  /** 跳转到指定页面
   * @example nasl.ui.gotoLink('http://some/path?param1=xxx&param2=yyy');
   * 参数url 为 String，必填，param1, param2 为可选参数，具体看要跳转的页面是否有入参，参数名需和页面定义的入参一致。
   */
  export function gotoLink(url: String): void;
}
```

跳转页面有两种方式：

一种是直接在 onClick 事件中调用 nasl.ui.destination

```tsx
<ElButton type="primary" text="跳转页面" onClick={() => {
    nasl.ui.destination(app.frontendTypes.pc.frontends.pc.views.page2);
    // 或
    nasl.ui.gotoLink('http://some/path');
}}></ElButton>
```

另一种在 ElLink、ElMenuItem 和 ElBreadcrumbItem 组件上最好直接使用 destination 和 externalDestination 属性

```tsx
<ElLink type="primary" text="跳转页面" destination={nasl.ui.destination(app.frontendTypes.pc.frontends.pc.views.dashboard.views.student.views.management)}></ElButton>
<ElLink type="primary" text="跳转外部页面" externalDestination={nasl.ui.gotoLink('http://some/path')}></ElButton>
```

注意：内部跳转页面时 router.push('/dashboard/student/management') 对应 nasl.ui.destination(app.frontendTypes.pc.frontends.pc.views.dashboard.views.student.views.management)

禁止使用 $route 获取参数

- **提醒**：更多动态样式（$dynamicStyle）的使用说明，需要**调用【LoadKnowledge】工具，传入`{ useDynamicStyle: true }`加载【相关知识】**。
- **提醒**：更多事件阻止（stopPropagation）和冒泡（preventDefault）的使用说明，需要**调用【LoadKnowledge】工具，传入`{ useEventPreventAndStopMethods: true }`加载【相关知识】**。
- **提醒**：更多键盘事件（KeyboardEvent）的使用说明，需要**调用【LoadKnowledge】工具，传入`{ useKeyboardEvents: true }`加载【相关知识】**。

**提醒**：更多树形/层级数据（ElTree、自引用实体、防成环）的数据模式与前端组件使用说明，需要**调用【LoadKnowledge】工具，传入`{ useTreeHierarchy: true }`加载【相关知识】**。

<attention>
1. 禁止使用 variable || '默认值' 的写法，请使用 variable ?? '默认值' 的写法。
   1. eg: $self.sort || "previewArriveTime" → $self.sort ?? "previewArriveTime"
2. app.logics 中的逻辑可直接从数据库中获取数据，禁止构造和使用模拟数据。如果数据库实体不存在，请使用 new app.structures.xxx() 的方式创建一个模拟数据。
3. 禁止使用 try-catch 来处理异常，请使用 if-else 来处理异常。

## NaturalTS 与 React 和 Vue
- 不要用状态管理和 hooks
- 双向绑定请使用`modelValue={$sync(someVar)}`即可
- 没有文本节点，所有文本都请使用`<ElText text="xxx" />`的方式表达
- 注意：内部跳转页面时 router.push('/dashboard/student/management') 对应 nasl.ui.destination(app.frontendTypes.pc.frontends.pc.views.dashboard.views.student.views.management)
- 禁止使用 forEach、$for 进行遍历页面节点，要使用 ElListComponents 实现。ElListComponents 内部组件需要手动添加 margin
- style 属性值请使用字符串，不要使用对象。动态样式请通过属性 $dynamicStyle 来设置。
- 页面表达式无法使用用户自定义的逻辑(函数)，请直接用三元、逻辑等表达式摊开写。如：
  - 不允许写`disabled={getDisabled(current.item.product)}`，只能写`disabled={current.item.product.status === 'active'}`
  - 不允许写`color={getProductColor(current.item.product)}`，只能写`color={current.item.product.status === 'promotion' ? 'primary' : current.item.product.status === 'listing' ? 'info' : 'disabled'}`
- 不允许在元素之间写问号表达式，请使用 $if 来代替。如：
  - 不允许写`nasl.util.HasValue(url) ? <ElImage src={url} /> : <ElIcon name="Picture" />`，只能写`<ElImage $if={nasl.util.HasValue(url)} src={url} /><ElIcon $if={!nasl.util.HasValue(url)} name="Picture" />`
  - 不允许写`isOfficial ? <ElTag text="官方" /> : null`，只能写`<ElTag $if={isOfficial} text="官方" />`
- 表达式中不支持块级语句，请根据条件数量选择合适的方式或提前处理好数据再在表达式中使用：
  - 条件少时（1-2个条件）：使用三元表达式，如 `<ElButton text={someCond ? 'xxx' : 'yyy'} />`
  - 条件多时（3个及以上条件）：使用 match 模式（立即执行函数），如：
    ```tsx
    <ElButton text={(function match(_value) {
      if (_value === condition1) {
        return result1
      } else if (_value === condition2) {
        return result2
      } else if (_value === condition3) {
        return result3
      } else {
        return defaultResult
      }
    })(matchValue)} />
    ```
  - 不允许写 `<ElButton text={{ let text = 'xxx'; ... return text; }}>`
- 变量一般不用初始化，基础类型默认为 undefined，复合类型默认会 new。
- 用于筛选的变量在初始化或重置时，基础类型必须赋值为 undefined，禁止空字符串 `''`、纯空格 `' '` 等占位值（会被当作真实筛选条件，查询结果异常）。
  - **推荐**：结构扁平、字段少时，逐字段 `filter.xxx = undefined` 或使用各字段均为 `undefined` 的字面量；嵌套或字段较多时（如重置按钮），优先 `nasl.util.Clear(filter, 'deep')`，避免遗漏或误写空字符串。
  - **禁止**：`filter = { categoryName: '', sourceInfo: '', description: '' }` 等用空字符串“清空”筛选条件。
  - **推荐**：单变量筛选，如 filterByAddress, filterByAge 等，loadSelect(filterByAddress: string)。直接赋值或传入 null 清空筛选条件。loadSelect(null)
  - **禁止**：`loadSelect('')` 等用空字符串“清空”筛选条件。
  - **推荐**：但 create、update 中关于 enabled 相关的参数，尽量传 truthy 值。如 createCategory(enabled: boolean); createCategory(true);

## 与官方 Element Plus 的区别
- 在 <Form> 中 <FormItemPro> 已经和子元素 <Input> <Select> 等合并为 <FormInput> <FormSelect>，属性合在一起。
- 在 <ElMenu> 上不要添加 defaultActive, 在 <ElMenuItem> 不要添加 index 属性，组件已经做了根据 destination 自动识别的处理
- ElText 上使用 createdTime 等日期时间类型，不需要使用 FormatDateTime，已自动处理
- 事件中的函数不要提出来，请直接写在标签上，如 onClick={function xxx(MouseEvent) { ... }}
- 有数据源的组件上尽量填充 textField 和 valueField。textField 和 valueField 暂不支持箭头函数（item => `${item.name} ${item.age}`）等复杂写法，请只使用字符串选择字段（"item.name"）就行。
- 禁止使用 forEach、$for 进行遍历页面节点，要使用 ElListComponents 实现。ElListComponents 内部组件需要手动添加 margin
- <ElForm> 必须要根据各表单项的 label 文字数量设置 labelSize，一般建议最小 80，4个字100左右比较美观，字数更多时请酌情设置。

## 页面元数据

- $View 中的 isIndex 表示默认跳转页，既可以在顶层路由给某个页面指定为首页，也可以在某一级子页面中指定为默认的子页面
- ElBreadcrumb 的 auto 设置为了 true，因此尽量填写 $View 的 crumb 元信息，会自动生成面包屑

## 输出格式

- 每个页面和每个逻辑各自为一个文件，文件路径必须按示例编写完整路径，表示命令空间。
- 每个文件中只需要 export，不需要 import，已支持自动 import 机制。

</attention>

<preference>
- CRUD 倾向于放在一个页面中，编辑用弹窗，列表用表格。
- 逻辑要实现从简单到复杂的业务逻辑，尽可能覆盖需求描述的各种场景。。
- auth 表示该页面是否需要认证与权限。无需登录的页面（登录页、注册页、首页、某些活动页等）设置为 false，需要登录的页面设置为 true。
- 父页面的 auth 设置为 true 时，子页面一定要设置为 true。但父页面设置为 false 时，子页面可以设置为 true 或 false。
- 支持图表组件，请先用 uilibs.cw_chart_js.components.CwChartJs 组件实现。
- 暂不需要支持Excel的导入导出，按钮点击弹出消息提示即可。
- 请不要抽象公共组件，直接在页面中写。

- 没有 ElFormDateTimePicker 组件，请直接使用 ElDatePicker 代替。
- WHERE 中的 LIKE 左右，如果不是字符串类型，请使用 CAST(value, 'AS', 'CHAR') 转换。枚举请不要用 LIKE 了，直接判等吧。
- 禁止在数据查询的方法中(WHERE | HAVING | GROUP_BY |ORDER_BY 等)使用三元表达式和内置函数
- BaseEnum<String>的枚举成员的命名规范：全大写字母，下划线分隔。
- 枚举处理请尽量使用几个枚举的内置函数：EnumToList, EnumItemToText, EnumItemToStructure，获取类型的值可以用 EnumItemToStructure(enumItem).item，获取枚举原始值可以用 EnumItemToStructure(enumItem).value，获取枚举标题请用 EnumItemToText(enumItem)。
- 页面组件上的表达式因为是同步的，无法使用页面中的逻辑，请注意！只能使用表达式来组合使用。
- 请参考示例，为 <ELFlex></ELFlex> 和 <ElMultiLayoutItem></ElMultiLayoutItem> 组件配置合适的属性值，尽量使页面布局美观。
- 注意：创建、修改和详情中的表单项组件请使用合适的组件：
  - 单行请使用 <ElFormInput modelValue={$sync(someValue)} placeholder="请输入Xxx" />
  - 多行文本请使用 <ElFormInput type="textarea" modelValue={$sync(someValue)} placeholder="请输入Xxx" />
  - 数字请使用 <ElFormInputNumber modelValue={$sync(someValue)} placeholder="请输入Xxx" />
  - 日期请使用 <ElFormInputDate modelValue={$sync(someValue)} placeholder="请选择Xxx" />
  - 日期时间请使用 <ElFormInputDate modelValue={$sync(someValue)} placeholder="请选择Xxx" />
  - 时间请使用 <ElFormInputTime modelValue={$sync(someValue)} placeholder="请选择Xxx" />
  - 布尔值请使用 <ElFormSwitch modelValue={$sync(someValue)} placeholder="请选择Xxx" />
  - 单选框请使用 <ElFormRadio modelValue={$sync(someValue)} dataSource={app.logics.loadStudents()} textField="text" valueField="value" />
  - 枚举类型选择的表单项请使用 <ElFormSelect modelValue={$sync(someValue)} dataSource={nasl.util.EnumToList<app.enums.SomeEnum>()} textField="text" valueField="item" placeholder="请选择XxxE" clearable={true} />，注意这里的 valueField，如果 someValue 为枚举类型，请使用 "item"，如果 someValue 为枚举的原始值，请使用 "value"。
  - 数据选择器的表单项请使用 <ElFormSelect modelValue={$sync(someValue)} dataSource={app.logics.loadStudents()} textField="student.name" valueField="student.id" placeholder="请选择学生" clearable={true} />
  - 数据查询组件不支持在前端使用，你需要实现相应的服务端逻辑才行，或者复用已有服务端逻辑。
  - 弹窗或栅格列中的表单项请加上样式 `width: 100%`。
</preference>

<reference>
- **NASL 基础类型**：请参考 nasl-book/K002-nasl--types.md 文件
- **NASL 逻辑 - 基本知识**：请参考 nasl-book/K004-backend-logic--basic.md 文件
- **NASL 逻辑 - 内置工具函数**：请参考 nasl-book/K006-backend-logic--utils.md 文件
- **NASL 自定义配置**：请参考 nasl-book/K011-nasl--configuration.md 文件
- **前端页面 - UI 组件库**：请参考 nasl-book/K009-frontend-view--ui-lib.md 文件
- **前端页面 - 表单中的验证规则**：请参考 nasl-book/K010-frontend-view--validation-rules-in-form.md 文件
- **当前用户与 nasl.auth（视图内 userInfo、hasAuth 等）**：请参考 nasl-book/K011-nasl--current-user-and-nasl-auth.md 文件
- **示例 - 布局**：请参考 nasl-book/KE01-example-layout--view-and-logic.md 文件
- **示例 - 主题**：请参考 nasl-book/KE01-example-theme.md 文件
- **示例 - CRUD页前后端**：请参考 nasl-book/KE02-example-crud--view-and-logic.md 文件
- **示例 - 图表页前后端**：请参考 nasl-book/KE03-example-chart--view-and-logic.md 文件
</reference>
