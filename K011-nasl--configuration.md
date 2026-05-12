## NASL 自定义配置

### 定义自定义配置项

自定义配置用于管理**随部署环境变化的配置值**（如接口地址、功能开关、参数等）。在 `app.configuration.custom.ts` 文件中使用 `$ConfigProperty` 装饰器定义：

```typescript
$ConfigProperty({
    description: "配置项描述",
    encryptFlag: true,   // 可选，是否对配置值进行加密处理（用于敏感信息）
    isPrivate: true,     // 可选，是否标记为隐私安全属性
});
export const configName = {
    dev: "联调环境的值",
    online: "线上环境的值",
};
```

`$ConfigProperty` 装饰器参数说明：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `description` | `String` | 是 | 配置项描述 |
| `encryptFlag` | `Boolean` | 否 | 设为 `true` 时对配置值进行加密处理，适用于密码、密钥等敏感信息 |
| `isPrivate` | `Boolean` | 否 | 设为 `true` 时标记为隐私安全属性：导出为依赖库或模板时自动抹除参数值，且**不可被前端逻辑调用** |

支持的环境键：

| 键名 | 含义 |
|------|------|
| `dev` | 联调环境 |
| `online` | 线上环境 |

### 读取自定义配置值

使用 `nasl.configuration.getCustomConfig()` 读取当前部署环境对应的配置值：

```typescript
// 仅可在逻辑中调用（服务端逻辑、页面逻辑、事件逻辑均可）
val = nasl.configuration.getCustomConfig(app.configuration.custom.configName);
```

- **入参**：配置项引用，格式为 `app.configuration.custom.配置项名`
- **返回值**：当前部署环境对应的值（`String` 类型）

#### 示例

<file path="app.configuration.custom.ts">
$ConfigProperty({
    description: "系统配置1",
});
export const config1 = {
    dev: "联调环境123",
    online: "线上环境123",
};
</file>

<file path="app.logics.getConfig.ts">
$Logic({
    title: '配置使用示例',
    description: '演示如何在逻辑中读取自定义配置项',
    directory: 'newfolder1',
})
export function getConfig() {
    let apiBaseUrl: String;
    apiBaseUrl = nasl.configuration.getCustomConfig(app.configuration.custom.config1);
    return apiBaseUrl;
}
</file>


<attention>
- 所有配置项统一定义在 `app.configuration.custom.ts` 文件中，不可在其他文件中定义
- 配置项的环境键必须与部署环境名称保持一致：`dev`、`online`，不可使用其他键名
- 配置值的类型固定为 `String`
- `nasl.configuration.getCustomConfig()` **只能在逻辑中调用**（服务端逻辑、页面逻辑、事件逻辑均可），不能在页面模板表达式或属性绑定等逻辑以外的地方直接使用
- 标记了 `isPrivate: true` 的配置项**不可在前端逻辑（页面逻辑、事件逻辑）中调用**，只能在服务端逻辑中使用
- 引用配置项时须使用完整路径：`app.configuration.custom.配置项名`
</attention>
