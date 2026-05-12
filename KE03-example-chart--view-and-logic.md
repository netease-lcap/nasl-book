### 图表页前后端示例

// 本示例为查询各学校人数以及各学校学生的平均年龄，用柱状图和线型图分别展示

<file path="app.logics.loadSchoolStudentCount_chart_dasove.ts">
$Logic({
    title: '各学校学生人数',
    description: '查询各学校学生人数',
    returnDescription: '各学校学生人数统计结果',
    directory: 'statistics(统计分析)'
})
export function loadSchoolStudentCount_chart_dasove(): List<{ schoolId: Integer, schoolName: String, count: Integer }> {
    $Return({
        description: '各学校学生人数统计结果',
        autoInferType: true
    })
    let result;
    result = FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
    .LEFT_JOIN(app.dataSources.defaultDS.entities.SchoolEntity, School => ON(Student.schoolId == School.id)
    .GROUP_BY(Student.schoolId, School.name)
    .SELECT({
        schoolId: Student.schoolId,
        schoolName: School.name,
        count: COUNT(Student.id),
    })));
    return result;
}
</file>

<file path="app.logics.loadSchoolStudentAvgAge_chart_dasove.ts">
$Logic({
    title: '各学校学生平均年龄',
    description: '查询各学校学生平均年龄',
    returnDescription: '各学校学生平均年龄统计结果',
    directory: 'statistics(统计分析)'
})
export function loadSchoolStudentAvgAge_chart_dasove(): List<{ schoolId: Integer, schoolName: String, avgAge: Decimal }> {
    $Return({
        description: '各学校学生平均年龄统计结果',
        autoInferType: true
    })
    let result;
    result = FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
    .LEFT_JOIN(app.dataSources.defaultDS.entities.SchoolEntity, School => ON(Student.schoolId == School.id)
    .GROUP_BY(Student.schoolId, School.name)
    .SELECT({
        schoolId: Student.schoolId,
        schoolName: School.name,
        avgAge: AVG(Student.age),
    })));
    return result;
}
</file>

<file path="app.frontendTypes.pc.frontends.pc.views.dashboard.views.overview.tsx">
$View({
    title: "学生概览",
    description: "以图表形式展示各学校学生人数和平均年龄统计",
    auth: false,
    isIndex: false,
})
export function overview() {
    $Variable({
        description: '各学校学生人数统计',
        directory: 'chart_data(图表数据)'
    })
    let schoolStudentCount: List<{ schoolId: Integer, schoolName: String, count: Integer }>;

    $Variable({
        description: '各学校学生平均年龄统计',
        directory: 'chart_data(图表数据)'
    })
    let schoolStudentAvgAge: List<{ schoolId: Integer, schoolName: String, avgAge: Decimal }>;

    onCreated(function init() {
        schoolStudentCount = app.logics.loadSchoolStudentCount_chart_dasove();
        schoolStudentAvgAge = app.logics.loadSchoolStudentAvgAge_chart_dasove();
        return;
    })

    return <>
        <ElRow gutter={12}>
            <ElCol span={12}>
                <ElCard slotHeader={() => <ElText text="学校学生人数" />}>
                    <uilibs.cw_chart_js.components.CwChartJs
                        type="bar"
                        data={{
                            labels: ListTransform(schoolStudentCount, (item) => item.schoolName),
                            datasets: [{
                                label: '学生人数',
                                data: ListTransform(schoolStudentCount, (item) => item.count),
                                borderWidth: 1
                            }]
                        }}
                        options={{
                            scales: {
                                y: {
                                beginAtZero: true
                                }
                            }
                        }}
                    />
                </ElCard>
            </ElCol>
            <ElCol span={12}>
                <ElCard slotHeader={() => <ElText text="学校学生平均年龄" />}>
                    <uilibs.cw_chart_js.components.CwChartJs
                        type="line"
                        data={{
                            labels: ListTransform(schoolStudentAvgAge, (item) => item.schoolName),
                            datasets: [{
                                label: '学生平均年龄',
                                data: ListTransform(schoolStudentAvgAge, (item) => item.avgAge),
                                borderWidth: 1
                            }]
                        }}
                        options={{
                            scales: {
                                y: {
                                    beginAtZero: true
                                }
                            }
                        }}
                    />
                </ElCard>
            </ElCol>
        </ElRow>
    </>
}
</file>

<attention-block>
- <uilibs.cw_chart_js.components.CwChartJs type="..." data={...} options={...}> 有三个属性：type, data, options。完全遵循 Chart.js 的 API，请仔细回忆 Chart.js 的 API，图表样式和形态可以根据情况发挥。
- options 不支持配置函数类型，请不要使用 callbacks, plugins, interaction 等需要配置函数类型的属性。
```
type: 'bar' | 'line' | 'scatter' | 'bubble' | 'pie' | 'doughnut' | 'polarArea' | 'radar' = 'bar';
data: any;
options: any;
```
</attention-block>