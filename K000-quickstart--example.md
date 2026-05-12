## 快速开始示例

### 说明

本项目全部使用一种新的语言和框架叫 NASL，NaturalTS 是它的 TS 表示，可以认为 NaturalTS = NASL。它的语法和 TypeScript、React 以及 Vue 的 TSX 写法有很多相似的地方，使用的组件库是略微改造过的 Element Plus。

逻辑和表达式部分，请务必在对 NASL - NaturalTS 语言有了解的情况下再进行书写。否则请先阅读 nasl-book 里的相关内容。

前端页面部分，请你在书写时尽量回忆 Vue 的 TSX 写法和 Element Plus 的 API，但也要注意 NaturalTS 特有的区别。

**注意：在 markdown 文件中为了描述方便，用`<file path="...">...content...</file>`包裹表示`src`路径下需要写的文件路径和内容。如果直接是 src 目录中的文件，则不需要包裹 file 标签或代码块标记。**

### 具体代码

<file path="app.dataSources.defaultDS.entities.School.ts">
@Entity({
    title: "学校",
    description: "记录学校基本信息，包含名称、地址等",
    directory: "education_system(教育系统)"
})
export class School {
    @EntityProperty({
        title: "主键",
        primaryKey: true,
        generationRule: 'auto'
    })
    id: Integer;

    @EntityProperty({
        title: "创建时间",
        generationRule: 'auto'
    })
    createdTime: DateTime;

    @EntityProperty({
        title: "更新时间",
        generationRule: 'auto'
    })
    updatedTime: DateTime;

    @EntityProperty({
        title: "创建者",
        generationRule: 'auto'
    })
    createdBy: String;

    @EntityProperty({
        title: "更新者",
        generationRule: 'auto'
    })
    updatedBy: String;

    @EntityProperty({
        title: "名称",
        required: true
    })
    name: String;

    @EntityProperty({
        title: "地址"
    })
    address: String = '';
}
export const SchoolEntity = createEntity<School>();
</file>

<file path="app.dataSources.defaultDS.entities.Student.ts">
@Entity({
    title: "学生",
    description: "记录学生信息及其所属学校关联",
    directory: "education_system(教育系统)"
})
export class Student {
    @EntityProperty({
        title: "主键",
        primaryKey: true,
        generationRule: 'auto'
    })
    id: Integer;

    @EntityProperty({
        title: "创建时间",
        generationRule: 'auto'
    })
    createdTime: DateTime;

    @EntityProperty({
        title: "更新时间",
        generationRule: 'auto'
    })
    updatedTime: DateTime;

    @EntityProperty({
        title: "创建者",
        generationRule: 'auto'
    })
    createdBy: String;

    @EntityProperty({
        title: "更新者",
        generationRule: 'auto'
    })
    updatedBy: String;

    @EntityProperty({
        title: "姓名",
        required: true
    })
    name: String;

    @EntityProperty({
        title: "年龄"
    })
    age: Integer;

    @EntityProperty({
        title: "状态",
        required: true
    })
    status: app.enums.StudentStatus = app.enums.StudentStatus['READING'];

    @EntityProperty({
        title: "学校"
    })
    @EntityRelation<app.dataSources.defaultDS.entities.School['id']>('PROTECT')
    schoolId: Integer;
}
export const StudentEntity = createEntity<Student>();
</file>

<file path="app.enums.StudentStatus.ts">
@Enum({
    title: "学生状态",
    directory: "education_system(教育系统)"
})
export class StudentStatus extends BaseEnum<String> {
    static readonly READING = new StudentStatus('READING', '在读');
    static readonly GRADUATED = new StudentStatus('GRADUATED', '毕业');
}
</file>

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

<attention-block>
- <ElForm> 中如果表单项较多时，建议用 <ElCol> 和 <ElRow> 分 2 - 3 列布局。
- <ElForm> 必须要根据各表单项的 label 文字数量设置 labelSize，一般建议最小 80，4个字100左右比较美观，字数更多时请酌情设置。
- <ElDialog> 宽度不填为 50%，建议根据内容设置宽度。比如内部的 <ElForm> 中如果是单列，建议 400px 左右；如果是两列，建议 800px 左右。
- <ElDialog> 内部第一层渲染的组件必须设置样式 `width: 100%; overflow-x: auto;`。例如：
  <ElDialog>
    <ElFlex style="width: 100%; overflow-x: auto;">
      ...
    </ElFlex>
  </ElDialog>
- 弹窗弹层类组件（ElDialog, ElDrawer, ElMessageBox, ElMessage, ElNotification, ElPopover）只能出现在 View 的顶层, 例如：
return <>
  ...
  <ElDialog .../>
</>
- 表格行内「删除」等危险操作须使用 <ElMessageBox> 二次确认：先将当前行实体赋值给待删除变量（nasl.util.Clone），再打开确认弹窗，禁止在点击时直接 Entity.delete；确认后仅关闭该确认弹窗，勿误关用于新建/编辑的 <ElDialog>。
- <ElTableColumn> 请根据列标题和内容尽量用 style 设置宽度，保留1-2个文本较长的字段（如名称、地址、描述等）不要设置宽度（自适应）。比如日期时间类的建议 180px，地址不设置宽度，其他酌情设置。
- 注意：创建、修改和详情中的表单项组件请使用合适的组件，否则会报类型错误。只是字段展示的详情就是给详情表单组件上添加 preview={true} 即可。
- <ElTable> 分页列表的数据源应绑定已有逻辑或数据源查询结果，不要使用 nasl.util.FromData 或手写假数据；若 pageSize 不是 10、20、50 这三个默认值之一，必须在 pageSizes 属性中包含该值。例如：pageSize={12} 时，必须设置 pageSizes="[10,12,20,50]"（按升序排列）
- <ElListComponents> 数据源与 pageSizes 约定同 <ElTable>；第一层渲染的组件请设置样式 `width: 100%` 以保证布局占满容器宽度
- <ElInput>、<ElTextarea> 使用 modelValue 与 onInput(event)，不要使用 value 与 $event。
- 若页面存在多实体关联（例如在弹窗或子流程中维护关联关系），须保留完整入口，以及列表、弹窗之间的加载与提交闭环，避免只做静态展示或半截流程。
- <ElOption> 需要设置 `value` 和 `label` 属性
</attention-block>

更多内容请查阅：

<reference>
- **NASL 基础类型**：请参考 nasl-book/K002-nasl--types.md 文件
- **NASL 实体、数据结构和枚举及相关示例**：请参考 nasl-book/K003-nasl--enums-entities-structures.md 文件
- **NASL 逻辑 - 基本知识**：请参考 nasl-book/K004-backend-logic--basic.md 文件
- **NASL 逻辑 - 分页、实体方法和数据查询**：请参考 nasl-book/K005-backend-logic--paginate-entity-method-data-query.md 文件
- **NASL 逻辑 - 内置工具函数**：请参考 nasl-book/K006-backend-logic--utils.md 文件
- **前端页面 - 规划和路由**：请参考 nasl-book/K007-frontend-view--plan-and-routes.md 文件
- **前端页面 - 基本知识**：请参考 nasl-book/K008-frontend-view.md 文件
- **前端页面 - UI 组件库**：请参考 nasl-book/K009-frontend-view--ui-lib.md 文件
- **前端页面 - 表单中的验证规则**：请参考 nasl-book/K010-frontend-view--validation-rules-in-form.md 文件
- **示例 - 布局**：请参考 nasl-book/KE01-example-layout--view-and-logic.md 文件
- **示例 - 主题**：请参考 nasl-book/KE01-example-theme.md 文件
- **示例 - CRUD页前后端**：请参考 nasl-book/KE02-example-crud--view-and-logic.md 文件
- **示例 - 图表页前后端**：请参考 nasl-book/KE03-example-chart--view-and-logic.md 文件
</reference>
