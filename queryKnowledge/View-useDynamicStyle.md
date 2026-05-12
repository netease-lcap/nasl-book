---
description: 动态样式（$dynamicStyle）的使用说明
---

### 动态样式

style 属性用于设置静态样式。动态样式通过属性 $dynamicStyle 来设置，值为一个对象。示例：

```tsx
<ElFlex style="box-shadow: 0 0 0 black" $dynamicStyle={ { backgroundColor: enabled === true ? 'green' : 'red' } } />
```

注意：动态样式目前只能设置 backgroundColor, color, backgroundImage 三个属性。
