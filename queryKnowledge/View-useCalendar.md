---
description: 日历（ElCalendar）的定义、约束与使用示例
---

### 日历

#### 组件定位

`ElCalendar` 用于按日期维度展示数据（如请假、排班、会议、任务等），在有“日历视图”需求时应优先使用该组件。

#### 使用规范（先规则）

1. 有日历场景时，统一使用 `ElCalendar` 展示，不使用自定义表格/栅格模拟日历。
2. 展示业务事件时，必须绑定 `dataSource`，并明确配置 `startKey`（必要时补充 `endKey`）。
3. `startKey`、`endKey` 使用字段名字符串（如 `"startTime"`），不要写函数。
4. `slotCell` 仅负责展示，保持轻逻辑；条件展示使用 `$if`，不要在模板中写复杂计算。
5. `dataSource` 支持：
   - `List<T>`
   - `{ list: List<T>, total: Integer }`
6. 事件时间字段应为日期/时间类型；若展示枚举或非字符串字段，请先在逻辑中转换为可展示文本。
7. 仅做日期范围展示时可配置 `range`；做业务事件展示时优先保证 `dataSource + startKey/endKey` 完整。

#### 定义

```ts
export class ElCalendar<T, V, P extends nasl.core.Boolean, M extends nasl.core.Boolean, C> extends ViewComponent {
  constructor(options?: Partial<ElCalendarOptions<T, V, P, M, C>>);
}
export class ElCalendarOptions<
  T,
  V,
  P extends nasl.core.Boolean,
  M extends nasl.core.Boolean,
  C,
> extends ViewComponentOptions {
  /**
   * 选中日期
   * 当前选中的日期
   */
  value: nasl.core.Date | nasl.core.String;
  /**
   * 时间范围
   * 日历显示的时间范围
   */
  range: nasl.collection.List<nasl.core.Date | nasl.core.String>;
  /**
   * 数据源
   * 设置日历的数据来源，支持绑定集合类型变量或返回集合的逻辑
   */
  dataSource:
    | {
        list: nasl.collection.List<T>;
        total: nasl.core.Integer;
      }
    | nasl.collection.List<T>;
  /**
   * 数据类型
   * 数据源中每个数据项的类型定义，用于类型推导和属性选择
   */
  dataSchema: T;
  /**
   * 开始时间字段
   * 数据内表示开始时间的字段
   */
  startKey: (item: T) => any;
  /**
   * 结束时间字段
   * 数据内表示结束时间的字段
   */
  endKey: (item: T) => any;
  /**
   * 日期单元格
   * 自定义日期单元格内容。参数为 { type, isSelected, day, date }，type 表示该日期的所属月份，可选值有 prev-month、current-month、next-month；isSelected 标明该日期是否被选中；day 是格式化的日期，格式为 YYYY-MM-DD；date 是单元格的日期
   */
  slotCell: (current: {
    item: T;
    isSelected: nasl.core.Boolean;
    day: nasl.core.String;
    date: nasl.core.Date;
  }) => Array<ViewComponent>;
  /**
   * 头部
   * 自定义日历头部内容
   */
  slotHeader: (current: { date: nasl.core.Date }) => Array<ViewComponent>;
}
```

#### 示例（后示例）

##### 示例 1：请假事件日历（推荐）

适用于“按日期展示业务事件”的主流场景。

```ts
<ElCalendar
    dataSource={app.logics.loadLeaveCalendarEventsCalendar()}
    startKey="startTime"
    endKey="endTime"
    slotCell={(current) => <ElFlex direction="vertical" mode="block" style="gap: 4px;">
        <ElText $if={nasl.util.HasValue(current.item.studentName)} text={current.item.studentName} color="primary" />
        <ElText $if={nasl.util.HasValue(current.item.leaveType)} text={current.item.leaveType} color="warning" />
        <ElText $if={nasl.util.HasValue(current.item.reason)} text={current.item.reason} color="info" />
    </ElFlex>}
/>
```

##### 示例 2：绑定页面变量作为数据源

适用于先加载数据再渲染日历的页面。

```ts
$Variable()
let leaveEvents: List<{ studentName: String, leaveType: String, startTime: Datetime, endTime: Datetime, reason: String }>;

onCreated(function init() {
    leaveEvents = app.logics.loadLeaveCalendarEventsCalendar();
    return;
})

<ElCalendar
    dataSource={leaveEvents}
    startKey="startTime"
    endKey="endTime"
    slotCell={(current) => <ElText text={current.item.studentName} />}
/>
```