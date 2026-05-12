## NASL 实体、数据结构和枚举及相关示例

**注意：在 markdown 文件中为了描述方便，用`<file path="...">...content...</file>`包裹表示`src`路径下需要写的文件路径和内容。如果直接是 src 目录中的文件，则不需要包裹 file 标签或代码块标记。**

### 基础类型

```nasl
// 基础类型定义
type String = string; // 字符串类型
type Boolean = boolean; // 布尔类型
type Integer = number; // 整数类型。note: 整数类型的最大最小安全值与JS一致，即2^53-1和-2^53+1
type Decimal = number; // 小数类型
// 日期类型 Date
// 时间类型 Time
// 日期时间类型 DateTime

/**
 * NASL 基础类型
 * 字符串、布尔、整数、小数、日期、时间、日期时间
 */
type PrimitiveType = String | Boolean | Integer | Decimal | Date | Time | DateTime;
type Stringify<T extends PrimitiveType> = `${T}`;

type List<T> = Array<T>;
type Map<K extends PrimitiveType, V> = Record<Stringify<K>, V>;
```

### 实体定义示例

<file path="app.dataSources.defaultDS.entities.Product.ts">
@Entity({
    title: "商品",
    description: "记录商品的基本信息，包括名称、描述、售价、库存及上架状态",
    directory: "business_management(业务管理)"
})
export class Product {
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
        title: "商品名称",
        description: "最多50个字符",
        dbType: VARCHAR(50),
        required: true
    })
    name: String;

    @EntityProperty({
        title: "商品描述",
        description: "长文本，无字数限制",
        dbType: TEXT
    })
    description: String = '';

    @EntityProperty({
        title: "售价",
        description: "单位：元，最多两位小数",
        dbType: DECIMAL(10, 2),
        required: true,
        rules: [min(0)]
    })
    price: Decimal = 0;

    @EntityProperty({
        title: "库存数量",
        rules: [min(0), max(999999)]
    })
    stock: Integer = 0;

    @EntityProperty({
        title: "是否上架",
        required: true
    })
    isOnSale: Boolean = false;
}
export const ProductEntity = createEntity<Product>();
</file>

<file path="app.dataSources.defaultDS.entities.Order.ts">
@Entity({
    title: "订单",
    description: "记录订单信息，包含关联商品、数量、金额及订单状态",
    directory: "business_management(业务管理)"
})
export class Order {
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
        title: "订单编号",
        dbType: VARCHAR(64),
        required: true
    })
    orderNo: String;

    @EntityProperty({
        title: "商品"
    })
    @EntityRelation<app.dataSources.defaultDS.entities.Product['id']>('PROTECT')
    productId: Integer;

    @EntityProperty({
        title: "购买数量",
        required: true,
        rules: [min(1), max(9999)]
    })
    quantity: Integer = 1;

    @EntityProperty({
        title: "订单金额",
        description: "单位：元",
        dbType: DECIMAL(12, 2),
        required: true,
        rules: [min(0)]
    })
    totalAmount: Decimal = 0;

    @EntityProperty({
        title: "订单状态",
        required: true
    })
    status: app.enums.OrderStatus = app.enums.OrderStatus['PENDING'];

    @EntityProperty({
        title: "是否已支付",
        required: true
    })
    isPaid: Boolean = false;

    @EntityProperty({
        title: "备注"
    })
    remark: String = '';
}
export const OrderEntity = createEntity<Order>();
</file>

### 枚举定义示例

注意：属性名和枚举值需要相同

<file path="app.enums.OrderStatus.ts">
@Enum({
    title: "订单状态",
    directory: "business_management(业务管理)"
})
export class OrderStatus extends BaseEnum<String> {
    static readonly PENDING = new OrderStatus('PENDING', '待支付');
    static readonly PAID = new OrderStatus('PAID', '已支付');
    static readonly SHIPPED = new OrderStatus('SHIPPED', '已发货');
    static readonly CANCELLED = new OrderStatus('CANCELLED', '已取消');
}
</file>

BaseEnum<String>的枚举成员的命名规范：全大写字母，下划线分隔。

<file path="app.enums.ProductCategory.ts">
@Enum({
    title: "商品分类",
    directory: "business_management(业务管理)"
})
export class ProductCategory extends BaseEnum<Integer> {
    static readonly 0 = new ProductCategory(0, '电子产品');
    static readonly 1 = new ProductCategory(1, '服装');
    static readonly 2 = new ProductCategory(2, '食品');
}
</file>

0开头数字的需要加单引号，用字符串定义。

<file path="app.enums.TaskPriority.ts">
@Enum({
    title: "任务优先级",
    directory: "task_management(任务管理)"
})
export class TaskPriority extends BaseEnum<String> {
    static readonly '001' = new TaskPriority('001', '高');
    static readonly '002' = new TaskPriority('002', '中');
    static readonly '003' = new TaskPriority('003', '低');
}
</file>

### 数据结构定义示例

<file path="app.structures.TestReq.ts">
@Structure({
    title: "测试请求",
    description: "用于接口测试的请求参数结构体",
    directory: "api_module(接口模块)"
})
export class TestReq {
    @StructureProperty({
        title: "状态"
    })
    status: String;

    @StructureProperty({
        title: "请求信息"
    })
    requestInfo: Map<String, String>;
}
</file>

### 文件夹标签

**directory 字段说明**
用于将节点标记在文件夹中，在装饰器参数中通过 directory 字段指定。

<attention>
- 实体属性的类型，只能设置 NASL 基础类型，包括 String, Boolean, Integer, Decimal, Date, Time, DateTime 和各种枚举，不能设置 List、Map、以及其他复合类型。
- 关于实体属性的默认值，用`property = xxx;` 设置，注意以下几点：
  - 不允许设置表达式，仅支持布尔字面量、数字字面量、字符串字面量、枚举值 和 null，不允许设置其他类型。
  - id, createdTime, updatedTime 属性的默认值会自动生成，请不要设置。
  - 其他属性尽可能设置默认值，减少在数据表中出现 null 值的情况。
- 关于装饰器的使用
  - `@Entity` 装饰器包含以下字段:
    - `title`: 实体标题
    - `description`: 具体描述  // 长短根据情况自由发挥
    - `uuid`: 唯一标识符
    - `tableName`: 数据库表名
    - `directory`: 目录分类
  - `@EntityProperty` 装饰器包含以下字段:
    - `title`: 属性标题
    - `description`: 属性描述
    - `uuid`: 唯一标识符
    - `columnName`: 数据库列名
    - `required`: 表示数据库存储时必填
    - `primaryKey`: 是否为主键
    - `generationRule`: 值生成策略。系统字段（id、createdTime、updatedTime、createdBy、updatedBy）必须设置为 `'auto'`，业务字段可不填（默认为 `'manual'`）；以 Lcap 开头的实体所有属性均需设置为 `'auto'`；
    - `dbType`: 数据库存储类型，如 `VARCHAR(255)`、`DECIMAL(10, 2)`、`TEXT` 等
    - `rules`: 实体层验证规则（后端存储时校验），如 `[min(0), max(100)]`
  - `@EntityRelation` 装饰器参数只有:
    - `deleteRule`: 删除规则，可选值只有两个 `PROTECT`、`CASCADE`
  - **重要**:
    - 第一次新增实体或属性时，不用填写 `uuid`/`tableName`/`columnName`，会自动生成。
    - 修改已有实体或属性时，必须保留原有的 `uuid`/`tableName`/`columnName`，避免重新自动生成导致与数据库不匹配。
    - title 和 description 必须填写，帮助用户理解

- `dbType` 用于指定实体属性在数据库中的存储类型，支持以下类型：

  **Integer 类型**（对应 NASL `Integer`）：

  | dbType | 说明 |
  |---|---|
  | _(省略)_ | 默认 bigint，**绝大多数场景省略即可** |
  | `TINYINT` | 1字节，范围 -128~127 |
  | `SMALLINT` | 2字节，范围 -32768~32767 |
  | `INT(11)` | 4字节，括号内为显示宽度，如 `INT(11)`、`INT(32)` |

  **Decimal 类型**（对应 NASL `Decimal`）：

  | dbType | 说明 |
  |---|---|
  | `DECIMAL(precision, scale)` | 固定精度小数，如 `DECIMAL(10, 2)` 表示最多10位数字、保留2位小数 |
  | `DOUBLE` | 双精度浮点数，不保证精度，适用于对精度要求不高的场景 |

  > Decimal 属性**必须始终显式写明 `dbType`**。不写时系统会自动补全为 `DECIMAL(31, 2)`，但 AI 应始终明确写出，避免隐式行为导致精度意外。

  **String 类型**（对应 NASL `String`）：

  | dbType | 说明 |
  |---|---|
  | _(省略)_ | 默认 VARCHAR(255)，**长度足够时可省略** |
  | `VARCHAR(n)` | 可变长度字符串，最大 n 个字符，**自动派生 `maxLength(n)` 规则，无需手动写** |
  | `CHAR(n)` | 固定长度字符串，不足时补空格 |
  | `TEXT` | 长文本，最大约 65535 字节，无 length 参数 |
  | `LONGTEXT` | 超长文本，最大约 4GB，无 length 参数，如需限制须在 `rules` 中手动写 `maxLength(n)` |

  **DateTime 类型**（对应 NASL `DateTime`）：

  | dbType | 说明 |
  |---|---|
  | _(省略)_ | 默认 DATETIME |
  | `DATETIME` | 日期时间，不含时区，范围 1000-01-01 ~ 9999-12-31 |
  | `TIMESTAMP` | 时间戳，含时区转换，范围 1970-01-01 ~ 2038-01-19 |

- **`Boolean`、`Date`、`Time`、枚举类型属性不支持 `dbType`，不要填写。**

- **重要**：`dbType` 影响数据库表结构，**已有数据表修改 `dbType` 时需谨慎，可能导致数据截断或类型不兼容。**
- `rules` 用于指定实体属性的后端验证规则（存储时校验），元素写成**函数调用形式**：
  ```typescript
  rules: [min(0), max(100)]
  ```

- **不同属性类型只能使用对应的规则，不能跨类型使用**：
  - `Integer` / `Decimal` — 只能用 `min(value)` 和 `max(value)`，不能用 `minLength`/`maxLength`
  - `String` — 只能用 `minLength(value)` 和 `maxLength(value)`，不能用 `min`/`max`
  - 其他类型（`Boolean`、`Date`、`Time`、`DateTime`、枚举）不支持 `rules`，不要填写

  ```typescript
  // Integer：限制数值范围
  @EntityProperty({ title: "评分", rules: [min(0), max(100)] })
  score: Integer

  // Decimal：限制数值范围
  @EntityProperty({ title: "折扣", dbType: DECIMAL(4, 2), rules: [min(0), max(1)] })
  discount: Decimal

  // String：限制字符串长度
  @EntityProperty({ title: "备注", rules: [minLength(1)] })
  remark: String
  ```

- **`String` 类型的 `maxLength` 与 `dbType` 的关系**：
  - `VARCHAR(n)` 会**自动派生** `maxLength(n)` 规则，**不要重复手写 `maxLength`**
  - `TEXT`、`LONGTEXT` 无 length 参数，**不会自动派生**，如需限制长度须手动写：

  ```typescript
  // VARCHAR(50)：自动有 maxLength(50)
  @EntityProperty({ title: "名称", dbType: VARCHAR(50), required: true })
  name: String

  // LONGTEXT：没有自动派生，需要手动补 maxLength
  @EntityProperty({ title: "内容", dbType: LONGTEXT, rules: [maxLength(26777215)] })
  content: String
  ```

- `rules` 是实体层约束，与前端表单的视图验证规则（配置在组件上）相互独立，建议两侧均配置。
- 枚举项等号左边的键 "VALUE0" 与 new 的第1个参数值 "VALUE0" 必须相同。
- 数字字符串的枚举项等号左边的键 "001" 与 new 的第1个参数值 "001" 必须相同。
- 如果想用于逻辑接口入参类型，如 filter，优先看能不能复用实体本身。而不是新定义数据结构。
- 如果要自定义数据结构，枚举字段如果有对应的枚举类型，请使用枚举类型，而不要使用字符串或数字类型。
- 自定义数据结构不支持泛型，请不要使用 <T> 这种写法。
- 当需要引用时，需要带上完整的命名空间。
- 针对自定义的实体、枚举、结构体，需要添加描述，请按示例添加描述。
- 每一个实体、枚举或结构体为一个文件，文件路径必须按示例编写完整路径，表示命令空间。
- 每个文件中只需要 export，不需要 import，已支持自动 import 机制。
- 实体、枚举、结构体都是不继承，或基于 BaseEnum 类实现的，不支持具体类互相继承。
-【特别注意】实体名、数据结构名、枚举名、属性名等取名，不要与以下关键字冲突：
  - JS、TS 和 Java 的关键字，如 package, import, class, constructor 等等
NASL 关键字请参考 nasl-book/K001-nasl--keywords.md 文件
- 实体名称额外不能与常用数据库的关键字冲突，如 select, where, join 等等，也能不叫 cursor, analyze, check, decimal, explain, match, natural, user, view, cost 等等。实体属性不受这一条限制。
- 实体属性的类型，只能设置 NASL 基础类型，包括 String, Boolean, Integer, Decimal, Date, Time, DateTime 和各种枚举，不能设置 List、Map、以及其他复合类型。
- 关于实体属性的默认值，用`property = xxx;` 设置，注意以下几点：
  - 不允许设置表达式，仅支持布尔字面量、数字字面量、字符串字面量、枚举值 和 null，不允许设置其他类型。
  - id, createdTime, updatedTime 属性的默认值会自动生成，请不要设置。
  - 其他属性尽可能设置默认值，减少在数据表中出现 null 值的情况。

**支持 directory 的装饰器：**
- `@Entity`：实体装饰器
- `@Structure`：数据结构装饰器
- `@Enum`：枚举装饰器
- `$Logic`：逻辑装饰器
- `$Variable`：变量装饰器

**directory 值格式：**
- 简单格式：`'newfolder1'` - 仅指定文件夹名称
- 带标题格式：`'permission_center(权限中心)'` - 指定名称和显示标题
- 命名规则：name 必须以小写字母开头，只能包含小写字母、数字或下划线

**注意：**
- directory 字段只能用于装饰器参数中，不能用于其他地方
- app.directories.json 记录了已定义的目录结构，仅供查看
- directory 只起到标记作用，不会影响节点的命名空间和文件路径
- directory 尽量和领域划分的名字对齐，但记住要用小写和下划线分割

**额外限制：**
- 仅页面变量对应的`$Variable`支持 directory 字段，逻辑下的 `$Variable` 和 `$Return` 不支持
</attention>
