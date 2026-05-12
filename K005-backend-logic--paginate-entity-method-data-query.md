## NASL 逻辑 - 分页、实体方法和数据查询

### 数据实体操作（增删改）

平台提供两种数据库操作方式： **数据实体操作**（增删改）和 **数据查询语法**（只读查询）。本节说明数据实体操作。

```ts
/**
 * 数据实体操作
 * 作用：数据库增删改操作
 */
interface Entity<T> {
    /** 根据主键获取一条数据。注意：该方法仅支持使用主键进行查询, 且只返回一条数据 */
    get(id: Integer): T;
    /**
     * 将传入的数据实体插入到数据表中
     * @param entity 数据实体，T类型。可以不包含id, createdTime, updatedTime, createdBy, updatedBy字段
     * @returns 返回插入的数据实体，T类型。已自动生成id, createdTime, updatedTime, createdBy, updatedBy字段, 可以通过返回值获取插入数据在数据库中的id
     * `createdBy`/`updatedBy` 为平台自动写入的当前用户登录名，与 `LcapUser.userName` 一致，而不是`userId`或`id`
     * 
     * @example ```
     * const person = new app.dataSources.defaultDS.entities.Person({ name: 'test', age: 18 });
     * createdPerson = app.dataSources.defaultDS.entities.PersonEntity.create(person); // 可以根据createdPerson.id获取插入数据在数据库中的id
     * ```
     */
    create(entity: T): T;
    /**
     * 根据传入的数据对象更新数据表中的数据
     * @param entity 数据实体，T类型
     * @param properties 可选参数，表示需要更新的字段列表。默认可以不传，表示更新数据实体中的所有字段
     * @returns 返回更新后的数据实体，T类型
     * 
     * @example ```
     * const person = new app.dataSources.defaultDS.entities.Person({ id: 1, name: 'test', age: 18, gender: 'male' });
     * updatedPerson = app.dataSources.defaultDS.entities.PersonEntity.update(person); // 更新该实体中的所有字段
     * updatedPerson = app.dataSources.defaultDS.entities.PersonEntity.update(person, (item: app.dataSources.defaultDS.entities.Person) => [item.name, item.age]); // 仅更新name和age字段，gender字段保持不变
     * ```
     */
    update(entity: T, properties?: (item: T) => List<T[keyof T]>): T;
    /** 根据主键删除数据表中的数据 */
    delete(id: Integer): void;
    /**
     * 根据传入的数据对象创建或更新数据表中的数据
     * @note 不支持筛选或局部字段更新
     */
    createOrUpdate(body: T): T;
    /**
     * 根据传入的筛选条件和数据对象更新数据表中的数据
     * @param filter 筛选条件
     * @param entity 数据实体，T类型
     * @param properties 可选参数，表示需要更新的字段列表。默认可以不传，表示更新数据实体中的所有字段
     * @returns 返回更新后的数据实体，T类型
     * 
     * @example ```
     * const person = new app.dataSources.defaultDS.entities.Person({ id: 1, name: 'test', age: 18, gender: 'male' });
     * updatedPerson = app.dataSources.defaultDS.entities.PersonEntity.updateBy((_: app.dataSources.defaultDS.entities.Person): Boolean => (_.id == 1), person); // 根据筛选条件更新相关记录中的所有字段
     * updatedPerson = app.dataSources.defaultDS.entities.PersonEntity.updateBy((_: app.dataSources.defaultDS.entities.Person): Boolean => (_.id == 1), person, (item: app.dataSources.defaultDS.entities.Person) => [item.name]); // 仅根据筛选条件更新相关记录中的name字段，其他字段保持不变
     * ```
     */
    updateBy(filter: (_: T) => Boolean, entity: T, properties?: (item: T) => List<T[keyof T]>): T;
    /**
     * 根据传入的筛选条件删除数据表中的数据
     * @param filter 筛选条件
     * @example app.dataSources.defaultDS.entities.PersonEntity.deleteBy((_: app.dataSources.defaultDS.entities.Person): Boolean => (_.age < 18)); // 根据筛选条件删除相关记录
     */
    deleteBy(filter: (_: T) => Boolean): void;
    /** 根据主键列表批量创建数据表中的数据 */
    batchCreate(list: List<T>): List<T>;
    /**
     * 根据传入的数据对象列表批量更新数据表中的数据
     * @param list 数据实体列表，T类型的列表
     * @param properties 可选参数，表示需要更新的字段列表。默认可以不传，表示更新数据实体中的所有字段
     * @returns 返回更新后的数据实体列表，T类型的列表
     * 
     * @example ```
     * const personList = [
     *     new app.dataSources.defaultDS.entities.Person({ id: 1, name: 'test1', age: 18, gender: 'male' }),
     *     new app.dataSources.defaultDS.entities.Person({ id: 2, name: 'test2', age: 20, gender: 'female' }),
     * ];
     * updatedList = app.dataSources.defaultDS.entities.PersonEntity.batchUpdate(personList, (item: app.dataSources.defaultDS.entities.Person) => [item.name]); // 仅更新name字段，其他字段保持不变
     */
    batchUpdate(list: List<T>, properties?: (item: T) => List<T[keyof T]>): List<T>;
    /** 根据主键列表批量删除数据表中的数据 */
    batchDelete(list: List<Integer>): void;
}
/**
 * createEntity函数：根据数据表类型创建一个数据实体接口，然后通过该接口调用数据表中的数据。
 * 注意：所有实体接口实例已由平台自动生成，可直接使用，无需再次定义
 * @internal
 * This function is for internal use only. Do not call it directly.
 */
/* EntityRelation函数：用于定义数据表内的外键关联关系。*/
declare function EntityRelation<T>(deleteRule: 'PROTECT' | 'CASCADE'): Entity<T>;
```
### 数据查询与分页

平台提供两种数据库操作方式： **数据实体操作**（增删改）和 **数据查询语法**（只读查询）。本节说明数据查询语法。

```ts
/** 分页组件函数，用于分页
 * @param list 待分页的列表，可接收任何类型的列表
 * @param page 当前页数
 * @param size 每页显示的数量
 * @returns 返回分页后的列表和总数量
 *
 * 搭配数据查询语法使用
 * @example
 * PAGINATE(
 *    FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $
 *        .SELECT(() => ({student: Student}))
 *        ),
 *    1, 10) // 查询学生数据，分页显示
 */
declare function PAGINATE<T>(list: List<T>, page: Integer, size: Integer): { list: List<T>, total: Integer; };

/** 数据实体接口类型占位：完整成员见 spec-2-4.nasl--entity-method.md（FROM / JOIN 入参为实体接口实例） */
interface Entity<T> {}

/**
 * 数据查询语法
 * 作用：数据库只读查询；表的增删改见 spec-2-4.nasl--entity-method.md。
 * 使用数据查询语法要求把数据查询的结果赋值给一个临时变量，同时标记数据查询的返回类型。数据查询的返回类型取决于SELECT/AGGR_SELECT的使用情况。
 */
/**
 * 如果 Record 类型中只有一个属性，那么返回这个 PrimitiveType 的属性值
 */
type TakeValueOnlyOneKey<Obj extends Record<any, PrimitiveType>> = PrimitiveType;
type OrderByPair = [PrimitiveType, 'ASC' | 'DESC'];
interface QueryChain<R> {
    /**
     * WHERE Function: Used to specify the query conditions.
     * @param expression: The query condition expression.
     * @returns: The QueryChain instance.
     *
     * @note In the expression, you ONLY can use table fields, constants, and variables. variables can directly use, ** NO NEED ** to use `${variable}`.
     * @note All the expression shoule be in WHERE function, ** FORBIDDEN ** define expression outside WHERE function.
     * @note Only one WHERE function can be used in the QueryChain.
     * @note In the expression, you ONLY can use the following operators:
     * - Comparison operators: ==, !=, >, <, >=, <=
     * - Logical operators: &&, ||, !
     * - Arithmetic operators: +, -, *, /, %
     * - 操作函数: 例如STARTS_WITH, ENDS_WITH, LIKE, IN等
     */
    WHERE(condition: Boolean): this;
    /**
     * GROUP_BY Function: Used to specify the grouping fields.
     * @param groupBys: The grouping fields, which can be a single field or an array of fields.
     * @returns: The QueryChain instance.
     *
     * @note GROUP_BY 需要将希望选择的字段都放入，SELECT中只能使用GROUP_BY中的字段和聚合函数
     */
    GROUP_BY(...groupBys: List<any>): this;
    /**
     * @example 对于表字段排序，需使用 实体.字段名 的形式
     * ORDER_BY((resultItem) => [[Order.totalAmount, 'ASC'], [Order.createdTime, 'DESC']])
     * @example 对于分组字段和聚合字段，需现在SELECT中定义别名，然后在ORDER_BY中使用别名
     * GROUP_BY(Product.name).SELECT({name: Product.name, count: COUNT(Product.id)}).ORDER_BY((resultItem) => [[resultItem.count, 'DESC']])
     * @example 数据查询外部指定字段名(sort)和顺序变量(order)，可用下面的方式实现自定义排序，会自动解析字段名到实际字段
     * @declare: 传入的 order 变量值必须为 'asc' | 'desc'，否则会报错
     * ORDER_BY((resultItem) => [[resultItem[sort], order]])
     */
    ORDER_BY(fn: (resultItem: R) => List<OrderByPair>): this
    /**
     * AGGR_SELECT Function: Used to select aggregation fields in the situation of ** NO GROUP_BY **.
     * @param resultItem The fields to be queried, only can be a expression, which can be divided into the following two cases:
     * 1. Single aggerate function: `aggregateFunction(fieldReference)`. The return type is the result type of the aggregate function.
     * 2. Multiple aggerate functions: `{ aggregateField1: aggregateFunction(fieldReference), ... }`. The return type is `{ aggregateField1: type, ... }`.
     *
     * @note Using this function only in the case of ** NO GROUP_BY **.
     * @note In queryFields, you only can use tableReference and fieldReference, and ** FORBIDDEN ** to use arithmetic operations, logical operations, and other functions.
     */
    AGGR_SELECT<R1>(resultItem: R1): QueryChain<R1>;
    /**
     * SELECT Function: Used to specify the fields to be queried.
     * @param queryFields The fields to be queried, only can be a expression, which can be divided into the following cases:
     * 1. Query entire Data Model Class: `{ transformedPropertyName: DataModelClassReference, ... }`
     *    - Return Type: `List<{ transformedPropertyName: DataModelClassType, ... }>`
     * 2. Query partial fields: `{ transformedPropertyName: { transformedFieldName: fieldReference }, ... }`
     *    - Return Type: `List<{ transformedPropertyName: { transformedFieldName: fieldType }, ... }>`
     * 3. Single grouping field: `groupingFieldReference`
     *    - Return Type: `List<groupingFieldType>`
     * 4. Mixed grouping/aggregation: `{ groupingField: fieldReference, aggregateField: aggregateFunction(...), ... }`
     *    - Return Type: `List<{ groupingField: type, aggregateField: type, ... }>`
     *
     * @note resultItem 属性命名请严格遵循以下规范:
     * - **For table aliases**:
     *   Convert the FIRST letter of the Data Model Class name to lowercase, preserve the rest (including underscores and casing).
     *   Example:
     *   - `Device_Info → device_Info`
     *   - `TVChannel → tVChannel`
     * - **For field names**:
     *   Convert the FIRST letter of the original field name to lowercase, preserve the rest exactly as is ! (including underscores and casing).
     *   Example:
     *   - `NAME → nAME`
     *   - `IP_Address → iP_Address`
     *   - `totalCount → totalCount`
     *   - `name → name`
     *   - `user_age → user_age`
     *
     * @note Field Reference Constraints:
     * - **Allowed**:
     *   - `tableReference`: 数据模型类引用（如`Student_Info`）
     *   - `fieldReference`: 字段直接引用（如`Student_Info.id`）
     * - **Strictly Forbidden**:
     *   - 算术运算：`Student_Info.age + 1`
     *   - 逻辑表达式：`Student_Info.score > 60`
     *   - 函数调用：`CONCAT(Student_Info.firstName, ' ', Student_Info.lastName)`
     *
     * @note **局部列查询规范**:
     * - When selecting **partial fields** from tables, you **MUST** use a two-level nested structure:
     *   - **Outer Key**: Transformed table name (Data Model Class name with first letter lowercase)
     *   - **Inner Object**: Field mappings with transformed field names (field name with first letter lowercase)
     * - This structure **MUST** be used even if querying only partial fields from tables.
     *
     * @note 如果SELECT前有GROUP_BY，SELECT中只能使用GROUP_BY中的字段和聚合函数，禁止使用其他字段
     * @note The SELECT method can select an entire table, for example, `{ student_Info: Student_Info }` retrieves all fields of the `Student_Info` table.
     */
    SELECT<R1>(resultItem: R1): QueryChain<R1>;
    HAVING(fn: (resultItem: R) => boolean): this;
    INNER_JOIN<T, R1>(Entity: Entity<T>, fn: (entity: T) => QueryChain<R1> | QueryChain<R1>[]): QueryChain<R1>[];
    LEFT_JOIN<T, R1>(Entity: Entity<T>, fn: (entity: T) => QueryChain<R1> | QueryChain<R1>[]): QueryChain<R1>[];
    RIGHT_JOIN<T, R1>(Entity: Entity<T>, fn: (entity: T) => QueryChain<R1> | QueryChain<R1>[]): QueryChain<R1>[];
    OUTER_JOIN<T, R1>(Entity: Entity<T>, fn: (entity: T) => QueryChain<R1> | QueryChain<R1>[]): QueryChain<R1>[];
}
declare function $<R>(): QueryChain<R>;
declare function ON<R>(condition: Boolean): QueryChain<R>;
/**
 * FROM Function: Use the query chain to select data from the specified table.
 * @param entity: The data entity interface instance.
 * @param fn: The callback function, which is used to specify the query conditions, grouping fields, aggregation fields, and select fields.
 *
 * @returns: The query result, which can be divided into the following cases:
 * - When not grouping
 *   - When using AGGR_SELECT
 *     - When the parameter R has only one attribute, only the value of TakeValueOnlyOneKey<R> is returned;
 *     - When the parameter R has multiple attributes, R is returned;
 *   - When using SELECT, always return List<R>;
 * - When grouping
 *   - When R has only one attribute, only the value of TakeValueOnlyOneKey<R> is returned;
 *   - When R has multiple attributes, R is returned;
 *
 * @note In FROM, input param of callback function must be the same as the table name, including underscores if the class name contains them.
 * @example:
 * FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $)
 * FROM(app.dataSources.defaultDS.entities.Student_InfoEntity, Student_Info => $)
 * FROM(app.dataSources.defaultDS.entities.Device_ConfigEntity, Device_Config => $)
 * FROM(app.dataSources.defaultDS.entities.Product_SaleEntity, Product_Sale => $)
 *
 * @note all operation in QueryChain should be in the callback function.
 * @note There only can be one WHERE, GROUP_BY, ORDER_BY, AGGR_SELECT, SELECT in the QueryChain. JOIN can be multiple.
 * @note The function return is query result instead of the QueryChain, you ** CAN NOT ** use the QueryChain after FROM.
 */
declare function FROM<T, R>(Entity: Entity<T>, fn: (entity: T) => QueryChain<R> | QueryChain<R>[]): List<R> | List<TakeValueOnlyOneKey<R>> | R | TakeValueOnlyOneKey<R>;

/** SQL函数: 只能用于数据查询的 WHERE | HAVING | ORDER_BY 中，其他语句禁止使用SQL函数
 * NASL支持的函数包括：CONCAT，LENGTH，SUBSTR，SUBSTRING，INSTR，RIGHT，LEFT，REPLACE，LOWER，UPPER，ASCII，NOW，CURRENT_DATE，CURRENT_TIMESTAMP，CURRENT_TIME，DATE_FORMAT，STR_TO_DATE，DATE_ADD，DATE_SUB，TO_DAYS，DATE，TIME，YEAR，MONTH，DAY，HOUR，MINUTE，SECOND，TIMESTAMPDIFF，DATEDIFF，TIMEDIFF，ROUND，TRUNCATE，MOD，IF，IFNULL，COALESCE，CAST
 * 函数的参数类型和返回值参考Mysql函数定义
 * 除上述函数之外，还有额外定义的SQL函数：前缀匹配 STARTS_WITH(str, prefix), 后缀匹配 ENDS_WITH(str, suffix), 模糊匹配 LIKE(str, pattern), 范围匹配 IN(value, list), 是否为空 IS_NULL(value)
 * @note LIKE不需要使用%进行通配符匹配，只需要传入匹配的字符串即可
 * @note 在数据查询外，禁止使用SQL函数，请使用nasl.util中的函数
 */

/* 用于SELECT | AGGR_SELECT | HAVING | ORDER_BY中的聚合函数 */
declare function COUNT(arg: any): Integer;
declare function COUNTD(arg: any): Integer;  // COUNT DISTINCT
declare function SUM<V extends Integer | Decimal>(arg: V): V;
declare function AVG(arg: Integer | Decimal): Decimal;
declare function MIN<V extends PrimitiveType>(arg: V): V;
declare function MAX<V extends PrimitiveType>(arg: V): V;

/** 数据查询语法举例
 *
 * @example 单实体查询：查询特定姓名的学生信息，按sort排序，顺序为order(sort和order为外部变量，order值必须为 'asc' | 'desc')
 * 注意: 单实体中 .SELECT 中字段格式需为: { 实体名称首字母小写: 实体名称 }。
 * 注意: 目前不支持同一个实体联表查询。禁止在一次查询中对同一实体设置多个别名(eg: **禁止 .SELECT({department: Department,parentDepartment: ParentDepartment})**)。你可以进行两次数据查询实现
 * let studentQueryResult: List<{ student: Student }> = FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
 *     .WHERE(Student.name == filterName)
 *     .SELECT({
 *         student: Student,
 *     })
 *     .ORDER_BY((resultItem) => [[resultItem[sort], order]])
 * );
 *
 * @example 单实体+局部列：查询特定姓名的学生编号、姓名和年龄, 先按年龄升序排序，再按姓名降序排序
 * let partialStudentResult: List<{student: {id: Integer, name: String, age: Integer}}> = FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
 *     .WHERE(Student.name == filterName)
 *     .SELECT({
 *         student: {
 *             id: Student.id,
 *             name: Student.name,
 *             age: Student.age,
 *         },
 *     })
 *     .ORDER_BY((resultItem) => [[Student.age, 'ASC'], [Student.name, 'DESC']])
 * );
 *
 * @example 多实体：查询特定姓名的学生信息和学校信息，支持自定义排序(存在外部变量sort和order)
 * 多实体中 .SELECT 中字段格式需为: { 实体名称首字母小写: 实体名称, ... }
 * let joinedResult: List<{student: Student, school: School}> = FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
 *     .INNER_JOIN(app.dataSources.defaultDS.entities.SchoolEntity, School => ON(Student.schoolId == School.id)
 *         .WHERE(Student.name == filter.name)
 *         .SELECT({
 *             student: Student,
 *             school: School,
 *         })
 *         .ORDER_BY((resultItem) => [[resultItem[sort], order]])
 *     )
 * );
 *
 * @example 多实体+局部列：查询特定姓名的学生编号、姓名和年龄以及学校编号和名称，按学校名称和学生姓名升序排序
 * let complexJoinResult: List<{student: {id: Integer, name: String, age: Integer}, school: {id: Integer, name: String}}> = FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
 *     .INNER_JOIN(app.dataSources.defaultDS.entities.SchoolEntity, School => ON(Student.schoolId == School.id)
 *         .WHERE(Student.name == filter.name)
 *         .SELECT({
 *             student: { id: Student.id, name: Student.name, age: Student.age },
 *             school: { id: School.id, name: School.name },
 *         })
 *         .ORDER_BY((resultItem) => [[School.name, 'ASC'], [Student.name, 'ASC']])
 *     )
 * );
 *
 * @example 单实体+单聚合：查询3年内入学且年龄大于等于12的学生的平均年龄
 * let avgAge: Decimal = FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
 *     .WHERE(Student.admissionDate >= DATE_SUB(NOW(), 'INTERVAL', 3, 'YEAR') && Student.age >= 12)
 *     .AGGR_SELECT({
 *         avgAge: AVG(Student.age),
 *     })
 * );
 *
 * @example 单实体+多聚合：查询年龄大于等于20的学生的平均年龄和人数
 * let avgAgeAndCount: {avgAge: Decimal, studentCount: Integer} = FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
 *     .WHERE(Student.age >= 20)
 *     .AGGR_SELECT({
 *         avgAge: AVG(Student.age),
 *         studentCount: COUNT(Student.id),
 *     })
 * );
 *
 * @example 单实体+单分组：查询不重复的学校ID
 * let groupedSchoolIds: List<Integer> = FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
 *     .GROUP_BY(Student.schoolId) // 保证选出的学校ID不重复
 *     .SELECT({
 *         schoolId: Student.schoolId,
 *     })
 * );
 *
 * @example 单实体+多分组：对年龄大于等于20的学生根据学校ID和班级ID分组，按照学校ID和班级ID升序排序
 * let schoolAndClassList: List<{schoolId: Integer, classId: Integer, avgAge: Decimal}> = FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
 *     .WHERE(Student.age >= 20)
 *     .GROUP_BY(Student.schoolId, Student.classId, Student.name)
 *     .SELECT({ // 因为上面有GROUP_BY，所以这里只能是SELECT, 不能是AGGR_SELECT
 *         name: Student.name,
 *         schoolId: Student.schoolId,
 *         classId: Student.classId,
 *         avgAge: AVG(Student.age),
 *     })
 *     .ORDER_BY((resultItem) => [[resultItem.schoolId, 'ASC'], [resultItem.classId, 'ASC']])
 * );
 *
 * @example 单实体+分组+聚合：根据学校和班级分组并返回人数大于10的学校和班级, 根据人数降序排序
 * let schoolAndClassList: List<{schoolId: Integer, classId: Integer, count: Integer}> = FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
 *     .WHERE(Student.name == filter.name)
 *     .GROUP_BY(Student.schoolId, Student.classId)
 *     .SELECT({
 *         schoolId: Student.schoolId,
 *         classId: Student.classId,
 *         count: COUNT(Student.id),
 *     })
 *     .HAVING((resultItem) => resultItem.count > 10)
 *     .ORDER_BY((resultItem) => [resultItem.count, 'DESC'])
 * );
 * @attention 注意！！`WHERE` / `HAVING` 中，**可空实体/结构体属性与表字段直接比较**时不必手写判空，平台会忽略空值（见下 @good / @bad）。**例外**（不享受上句，见下条）：对入参先作局部变量或预处理、再与表字段做 `==` / `IN` 等。
 * @good .WHERE(Student.name == filter.name && Student.age > filter.age)
 * @bad .WHERE((filter.name == null ? true : Student.name == filter.name) && (filter.age == null ? true : Student.age > filter.age))
 * @bad .WHERE(filter.name && Student.name == filter.name && filter.age && Student.age > filter.age)
 * @bad .WHERE((nasl.util.HasValue(filter.name) ? Student.name == filter.name : true) && (nasl.util.HasValue(filter.age) ? Student.age > filter.age : true))
 *
 * @attention （Logic/服务端；可选筛选项）入参经**预处理**（含先赋给局部变量）再参与 `==` / `IN` 时，该值在条件中视为已确定，易将整表滤空。未选维度视为不应用：`undefined`、空字符串、**空列表**；`IN` 的列表为空时勿再带该 `IN`。**须**拆查询时，在 `FROM` 外 `if (nasl.util.HasValue(...)) { 含该维度的完整 FROM } else { 不含的完整 FROM }`；`WHERE` / `HAVING` 内仍禁三元与 `nasl.util`。
 *
 * @attention 注意！！数据查询 FROM 和 JOIN 中是一种类似 for-comprehension 展开式的语法，$() 和 ON() 后面不要立即闭合 )，需要换行继续写。
 * @good FROM(T1Entity, T1 => INNER_JOIN(T2Entity, T2 => ON(T1.id == T2.id).WHERE(...).SELECT(...))); // 正确用法, 后续查询都在INNER_JOIN的回调函数中进行
 * @good FROM(T1Entity, T1 => INNER_JOIN(T2Entity, T2 => ON(T1.id == T2.id).INNER_JOIN(T3Entity, T3 => ON(T3.id == T2.id).WHERE(...).SELECT(...)))); // 正确用法, 后续查询都在INNER_JOIN的回调函数中进行
 * @bad FROM(T1Entity, T1 => INNER_JOIN(T2Entity, T2 => ON(T1.id == T2.id)).WHERE(...)..SELECT(...)); // 错误用法, INNER_JOIN的回调函数必须是完整的QueryChain
 */

/**
 * 注意：单实体 SELECT 中都为 { student1: Student1 } 格式，不支持 SELECT(Student1) 这种写法。
 * @bad case:
 * let result = PAGINATE(FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
    .SELECT(Student)), 1, 10);
 *
 * @good case:
 * let tempResult = PAGINATE(FROM(app.dataSources.defaultDS.entities.StudentEntity, Student => $()
    .SELECT({
        student: Student,
    }), 1, 10);
 * let result = { list: ListTransform(tempResult.list, (item) => item.student), total: tempResult.total };
 */
```

<attention>
- **审计字段与 LcapUser 联表**：`createdBy`/`updatedBy` 为平台自动写入的当前用户登录名，与 `LcapUser.userName` 一致；需 `JOIN LcapUser` 时关联条件用 `userName`，**禁止**用 `userId`。
- In NASL, you can use FROM to query database. Your can build QueryChain in FROM callback function. There are some rules in FROM and QueryChain:
  - 所有查询结果 **必须** 通过赋值给变量的方式返回，变量类型必须要显示声明。
  - In the FROM and JOIN callback functions, the parameter name MUST exactly match the Data Model Class name (i.e., the table name), including case sensitivity and underscores. FROM 和 JOIN 回调函数的参数名 **必须** 完全匹配数据模型类名（即表名），包括大小写和下划线，但不要 Entity 后缀。
  - You only can use WHERE/GROUP_BY/ORDER_BY/AGGR_SELECT/SELECT/INNER_JOIN/LEFT_JOIN/RIGHT_JOIN/OUTER_JOIN/HAVING in the QueryChain.
  - Only one WHERE/GROUP_BY/ORDER_BY/AGGR_SELECT/SELECT/HAVING can be used in the QueryChain and JOIN can be multiple.
  - You ** MUST ** use SELECT or AGGR_SELECT to specify the fields in the QueryChain and only one SELECT or AGGR_SELECT can be used in the QueryChain.
  - You can directly use external variables in the QueryChain, such as `LIKE(table.field, variable_name)`
  - QueryChain are **FORBIDDEN** to use function in `nasl.util`.
  - Only in QueryChain, you can use `table.field` to reference the field of the table, you ** CANNOT ** use `table.field` outside the QueryChain.
  - When using GROUP_BY, you should use SELECT instead of AGGR_SELECT.
  - GROUP_BY 应包含 SELECT 中要查询的所有表字段.
  - SQL 函数只能在 WHERE/HAVING/ORDER_BY 中使用，禁止在数据查询其他函数和数据查询外使用 SQL 函数。
  - In SELECT, 禁止使用算数运算符，聚合函数，字符串连接符等操作符和函数对字段进行操作，只能使用字段引用。
  - In SELECT, you cannot use alias for fields, but you can alias groupby fields or aggregation fields
  - In SELECT, if you want select several fields, you should use `{table_name: {field_name: field_reference}}` format, you ** CANNOT ** use `{field_name: field_reference}` format.
  - In SELECT, specify that certain fields must be use a specific format: {<table name>: {<field name>: <field reference>}}. eg. {student: {id: Student.id, name: Student.name}}
  - In a SELECT statement, Strict naming rules for result properties: Convert the FIRST letter of the Data Model Class name or field name to lowercase, preserve the rest (including underscores and casing). eg. `Device_Info → device_Info`, `NAME → nAME`, `IP_Address → iP_Address`, `totalCount → totalCount` (no change if already lowercase first letter), `weekly_rank → weekly_rank`, `TVChannel → tVChannel`.
  - 数据查询中不支持使用nasl.util的内置函数，请使用 SQL 的相关函数。
  - Entity class(eg. StudentEntity) are already defined in the platform, you can use them directly without defining them again.
  - When using Entity class, you should add namespace before the entity name, such as app.dataSources.defaultDS.entities.StudentEntity
  - Enum class usage: app.enums.<enum_name>["<enum_key>"] when enum_key is string, app.enums.<enum_name>[enum_key] when enum_key is number.
</attention>

<reference>
- **NASL 基础类型**：请参考 nasl-book/K002-nasl--types.md 文件
- **NASL 逻辑 - 基本知识**：请参考 nasl-book/K004-backend-logic--basic.md 文件
- **NASL 逻辑 - 内置工具函数**：请参考 nasl-book/K006-backend-logic--utils.md 文件
</reference>
