---
description: 事件阻止（stopPropagation）和冒泡（preventDefault）的使用说明
---

### 事件阻止和冒泡

平时一般不要用事件阻止和冒泡，因为组件库基本实现好了，除非有特殊需求。

```tsx
declare namespace nasl.event {
    /** 阻止事件冒泡 */
    export function stopPropagation(): void;
    /** 阻止事件默认行为 */
    export function preventDefault(): void;
}

// 示例
<ElButton onClick={(event) => { // event 为 plain object，没有方法
    // 使用全局事件来调用阻止和冒泡
    nasl.event.stopPropagation();
    nasl.event.preventDefault();
}}></ElButton>
```
