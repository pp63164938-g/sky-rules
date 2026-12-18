# JS/TS 语言规范

> **归属维度**：语言层规则。约束 JavaScript / TypeScript 语言本身的写法（注释、类型、相等运算、枚举分支、函数抽象、命名），与端无关。
> **生效条件**：当前项目事实语言为 JS/TS 时生效——前端项目、Node 后端项目均适用。判定依据：项目存在 `package.json` / `.ts` 源码 / project-catalog.json 登记。
> **来源**：个人意向（存量规则均为个人沉淀，非企业文档）。
> **边界**：Vue 组件、模板、路由、样式等前端专属规则在 `rules/frontend/`；服务端接口契约、持久化、鉴权等端规则在 `rules/backend/`。语言层规则只收录在本目录，禁止在 frontend/ 或 backend/ 中重复新增。

# 注释规范

## 变量名、函数名 JSDoc 注释规范

- **格式**：使用 `/** xxx */` 的方式添加注释
- **适用场景**：变量声明、函数定义、类型定义、接口属性（包括函数内部的变量定义）
- **目的**：鼠标移入时可以看到描述，提升代码可读性和开发体验
- 函数内部通过 `const` / `let` 声明、且后续会被 `if` 判断、接口调用、弹窗确认、提交参数、组件 props 或模板引用的业务变量，也必须在声明上方使用 JSDoc 注释说明业务含义。
- 禁止只给函数、表单字段或顶部状态加注释，而让内部承载关键业务结果的中间变量裸露。
- 极短作用域且无业务含义的临时变量可不机械注释；但承载业务判断、展示文案、接口参数、权限状态、提交数据的变量必须注释。

## 代码行内注释规范

- **格式**：使用 `// xxx` 的方式添加注释
- **适用场景**：函数内部的逻辑说明、步骤解释、条件分支说明
- **目的**：解释代码执行逻辑，便于阅读理解

## 注释位置与内容分层规范

**核心原则**：注释应贴近它解释的代码。顶部/块级注释只说明“这是什么”，具体分支、状态判断、兜底逻辑的业务原因，应写在对应判断过程里，避免把细节规则堆在远离代码的顶部注释中。

**分层要求**：

- **顶部注释 / JSDoc**：说明变量、函数、组件、模块的业务身份，即“这是什么”。
- **过程注释 / 行内注释**：说明关键判断、特殊分支、兜底逻辑的业务原因，即“为什么这样做”。
- **禁止规则漂移**：不要在函数顶部写一大段具体业务规则，而实际判断只留一行代码；规则变化时这类注释最容易过期。
- **注释紧贴代码**：如果注释解释的是某个 `if`、`return`、`v-if`、兜底值或特殊状态，注释必须放在该代码附近。
- **函数注释不替代过程注释**：函数名或 JSDoc 只说明函数用途；当函数内部存在关键条件分支、接口选择、跨系统调用、数据组装、兜底返回等逻辑时，必须在对应代码附近添加过程注释，说明该分支为什么这样处理。
- **字段级处理细节必须贴近字段**：函数 / 变量顶部注释只描述整体业务身份、整体输入输出或稳定职责；字段转换、接口格式、兼容逻辑、兜底策略、特殊枚举处理等细节，必须写在对应赋值、判断、`map`、`return` 分支附近。禁止把多个字段级细节堆到函数顶部，导致后续拓展时无法判断每条说明对应哪一段逻辑。
- **过程注释必须贴近判断**：不要只在函数顶部写“获取业务员下拉”之类的总说明，而让内部 `if`、`return []`、接口选择逻辑没有任何解释。
- **if 分支说明写在 if 上方**：当注释解释的是某个 `if` 分支代表的业务场景、接口来源、枚举含义或进入该分支的原因时，注释应紧贴写在 `if` 语句上一行，而不是写在 `{}` 内第一行。
- **枚举分支注释聚焦当前命中场景**：当分支条件依赖枚举、状态码或类型字段时，使用“真实业务名称（字段 = 枚举值）：处理原因或业务结果”的短句，只说明当前分支为什么这样处理。完整枚举表、字段类型及其他分支含义应统一放在类型、Options、常量或接口契约处，禁止在单个分支注释中重复展开。
- 多个枚举值共用同一结果时，注释只写业务结果；禁止写成“统一使用同一字段”“已收口”等本次改动交代。
- **枚举默认值注释只说明实际兜底项**：当 `??`、`||`、默认参数或初始化赋值只为某个枚举字段提供一个已确认默认值时，注释只说明兜底触发场景、默认项的真实业务名称和具体值，不展开完整枚举表、其他枚举项或字段类型。完整枚举定义应继续归属于类型、Options、常量或接口契约。
- **多个枚举分支按处理结果组织**：不同枚举值对应不同业务结果时，每个实际存在的分支分别说明；多个枚举值共用同一结果时，合并说明命中范围；未知值存在兜底分支时，明确说明真实兜底行为。禁止为了注释完整而补写代码中不存在的业务分支。
- **禁止使用占位业务名称**：正式代码注释必须使用维护者可直接理解的真实业务含义，禁止使用“类型A”“状态B”“场景一”等需要反查的占位名称。规则文档中的抽象示例也应使用“人工处理”“自动处理”等可直接理解的通用语义。
- **分支内部步骤写在分支内部**：当注释解释的是进入分支后的某个具体操作、转换、兜底或副作用时，注释应写在分支内部对应代码附近。
- **多分支 / 多返回过程必须逐段说明**：当函数内部存在连续 `if`、多个 `return`、表格合并、数据过滤、状态转换、参数组装等多步骤过程时，禁止只给函数名或 JSDoc 写总说明。必须在每个关键分支、关键返回值或关键步骤附近添加过程注释，说明该分支对应的业务表现、输入输出或副作用，方便后续维护者不用反推代码意图。
- **JSDoc 不豁免分支注释（交付前自检触发）**：函数顶部已有 JSDoc 不代表注释已完备。只要函数内有 2 个及以上承载业务判断的 `if` / `return` / 分支，交付前必须逐个确认其过程注释是否补齐；“已写顶部 JSDoc”“函数用途已说明”都不作为跳过分支注释的理由。纯结构性早退（如 `if (!formRef) return`）不承载业务语义，可不强制。
- **内联判断必须说明关键分支含义**：当三元表达式、布尔表达式或内联条件同时承担业务判断和兜底含义时，必须在表达式附近写明每个关键分支的业务含义，尤其要说明 `undefined`、空数组、空字符串、`false` 等值代表“无规则 / 不限制 / 异常 / 兼容”等哪一种场景，禁止只靠表达式让读者猜。
- **复杂数据结构变量必须说明功能、结构和关键含义**：当变量承载 Map/Record/缓存/索引表/分组结果/多状态集合等复杂结构，或会被多个步骤复用时，必须在声明处使用 JSDoc 写明业务用途、数据结构和关键值含义。数据结构应说明 key/value 代表什么，例如 `{ 收件/抄送邮箱: 允许发件邮箱交集 }`；关键值含义仅在存在空值、空数组、枚举值、特殊状态时补充，例如 `undefined = 无规则`、`[] = 有规则但无共同可用数据`。如果只是一次性局部临时变量，保持简洁即可，避免机械注释。
- **复杂函数注释必须说明关键入参和返回含义**：当函数包含布尔开关、枚举参数、可选参数、联合返回值，或 `undefined/null/[]` 等具有业务含义的返回值，并会影响 UI 状态、提交拦截、缓存写入等关键流程时，必须在函数 JSDoc 中说明关键入参含义和返回值含义。不要机械给所有简单函数补 `@param/@returns`；只有参数或返回值脱离实现过程不易理解时才补充。

```ts
// ❌ 不推荐 - 在单个分支中重复字段类型和整套枚举
// 处理模式 mode 为 String（'manual'=人工处理，'auto'=自动处理）；人工处理需要保留确认步骤。
if (mode === 'manual') {
    retainConfirmation()
}

// ✅ 推荐 - 每个实际分支只说明自己的业务场景、真实值和处理原因
// 人工处理（mode = 'manual'）：保留人工确认步骤。
if (mode === 'manual') {
    retainConfirmation()
}

// 自动处理（mode = 'auto'）：直接进入执行流程。
if (mode === 'auto') {
    executeAutomatically()
}

// 未识别处理模式：不套用任何已知流程。
return
```

```ts
// ❌ 不推荐 - 当前代码只兜底人工处理，却展开字段类型和全部枚举
// 处理方式为 string：人工处理（mode = 'manual'）、自动处理（mode = 'auto'）；历史数据未返回时默认人工处理。
mode: data.mode ?? 'manual'

// ✅ 推荐 - 只说明当前代码实际使用的默认枚举项
// 历史数据未返回处理方式时，按人工处理（mode = 'manual'）回显。
mode: data.mode ?? 'manual'
```

## 转换类注释规范

- **转换说明集中归属**：凡代码改变数据的结构、字段集合、层级、类型、格式、单位、精度、序列化形式、值集合或业务语义，都属于数据转换。原始格式、最终格式和具体示例必须由承载实际转换职责的函数、computed、派生变量或局部表达式集中说明；禁止只写“转换数据”“格式化列表”“处理接口参数”等无法看出转换结果的空泛说明。
- **抽象转换说明允许保留，但必须给出具体示例**：类型名、占位字段、抽象路径或概括性描述可以保留，用于说明通用规则；同时必须补充最小具体输入 / 输出示例。例如 `string[][] -> string[]` 说明结构，`[['1', '2']] -> ['1,2']` 说明实际值变化，两者共同表达路径分隔、层级保留或字段裁剪规则。示例使用抽象业务字段和普通测试值，禁止使用真实生产数据。
- **多形态输出必须逐形态给出最终产物示例**：当输出是提示文案、消息文本等最终展示产物，且存在多个业务形态（分支、开关、有无明细等）时，抽象说明或单一示例不足以消歧，必须按形态逐个给出最终产物完整示例，例如「部分命中：部分对象已跳过：【编码A】」「全部命中：所有对象均已跳过，本次未新增：【编码A】」，让维护者不读实现即可知道每种结果的最终形态。示例使用抽象业务值，禁止真实生产数据。
- **转换说明优先使用 JSDoc**：函数、computed、派生变量或独立转换结果承载完整转换职责时，应使用 `/** */` JSDoc 说明。字段赋值、请求参数、map 回调等局部转换，应使用贴近对应代码的行内注释，避免把字段细节堆到函数顶部。
- **抽象转换函数由函数注释承担细节**：转换已抽成具名函数时，函数 JSDoc 可以保留抽象的转换两端说明，但必须同时给出具体示例；调用处只说明当前业务用途和转换动作，例如“筛选值转换为接口路径”，禁止重复数组结构、分隔符、字段路径或示例。后续格式变化时，只修改转换函数注释。
- **简单转换使用简洁 JSDoc**：输入、输出和转换结果能够通过一句话完整表达，且不存在多数据源、复杂分支或特殊业务语义时，使用一行 JSDoc 写明 `原始格式 -> 最终格式` 和具体示例即可，不要求机械补充 `@param`、`@returns`。
- **复杂转换使用标准 JSDoc 标签**：存在多个输入参数、嵌套结构、树 / Map / Record 转换、多步骤处理、业务分支、字段裁剪或重命名、接口契约转换、单位 / 精度处理、空值语义变化，或仅看函数签名无法理解结果时，必须使用标准 JSDoc：
  - 使用 `@param` 分别说明每个输入参数的来源、作用和原始结构。
  - 使用 `@returns` 说明最终结构、返回语义和特殊值含义。
  - 当参数与返回值类型相同但内容规则发生变化，或仅靠 `@param` / `@returns` 仍难以理解时，使用 `@example` 展示最小前后结果；转换说明包含抽象结构时必须使用具体示例消除歧义。
  - 禁止在 JSDoc 正文中自造“输入：”“对照：”“输出：”等格式替代标准标签。
- **多输入转换禁止歧义表达**：注释中的 `+`、`合并`、`拼接`等词必须与代码真实操作一致。多个参数只是用于比较、识别差异或提供转换依据时，禁止写成 `输入A + 输入B -> 输出`。应通过多个 `@param` 分别说明参数作用，再通过 `@returns` 和必要的 `@example` 说明结果。
- **字段级转换必须贴近字段**：一个函数包含多项独立字段转换时，每项转换都必须在对应赋值、map、return 或请求字段附近说明转换动作和业务用途。字段直接实现转换、没有调用已说明清楚的具名转换函数时，字段注释必须自行说明转换两端并给出具体示例。
- **避免重复注释同一转换**：同一逻辑转换已经由所属函数、computed 或派生变量的 JSDoc 完整说明时，调用处不重复格式和示例，只保留当前业务动作。内部存在独立字段格式、单位、精度、序列化或空值语义转换时，仍须单独说明。
- **非运行时转换不按数据转换处理**：TypeScript 类型标注、`as Xxx` 类型断言，以及不改变结构和业务语义的直接透传、同结构 clone / spread，不属于运行时数据转换，无需编写转换注释。

## 注释表达可扫描规范

- **注释表达优先可扫描**：注释不是越多越好。已有注释难读时，应优先优化原注释的表达，而不是额外新增一行解释。注释推荐使用“对象 / 来源：含义”的短句结构，例如“业务对象回显：同步选中项”“回显字段：业务对象编号”“接口结果：业务对象选中项”。只有同一段代码里确实需要强区分多个来源时，才使用少量视觉标签；禁止为了制造层次感滥用 `【】`、长破折号、括号套括号或多行说明，导致注释比代码更费劲。

**注释可扫描示例**：

```ts
// ❌ 不推荐 - 信息堆在一行里，读者难区分对象、来源和用途
/** 接口返回的关联业务对象下拉选中项 **/

// ✅ 推荐 - 用“来源：含义”保持短句可扫描
/** 接口结果：业务对象选中项 **/

// ✅ 推荐 - 函数注释说明业务动作
/** 业务对象回显：同步选中项 **/

// ✅ 推荐 - TODO 行只说明联调替换点
// @todo-start 联调时替换本字段：业务对象回显查询参数
```

## 注释一次性交付门禁

- 开发或调整业务函数后，交付前必须主动回看本次新增 / 修改的函数，先判断哪些函数需要过程注释，再一次性补齐，禁止等用户逐个追问后才补。
- 对包含 `if`、`else if`、`switch`、三元表达式或提前 `return` 的业务函数，交付前必须逐个盘点实际分支；每个会改变业务结果的分支都必须在对应语句上一行说明业务原因，未知 / 异常兜底也必须单独说明。纯结构性早退且不承载业务语义的判断可不机械补注释。
- **改写既有代码块时，块内注释按新代码重查**：拆分、重写或替换既有代码块时，被改写范围内的注释视同本次新增代码，必须按当前注释规范重新检查（分支说明写在 `if` 上方、过程注释贴近分支等），禁止以「沿用旧代码原有写法」为由保留写在 `{}` 内第一行的分支说明等不合规模式；本次未触碰的老代码不在本条款范围内。
- **整段替换不得带走仍有效的注释**：替换函数体、分支或赋值块时，先盘点旧注释对应的业务事实是否仍由新代码承载。业务员来源、默认选中、部门回填等事实还在，必须按新代码位置补回；只有该事实已不存在，才删除对应注释。禁止因整段替换把仍有效的过程注释一起删掉。
- 需要补过程注释的函数包括：
  - 会修改多个响应式状态、表单字段、缓存快照或查询条件的函数；
  - 会触发表单校验、清理校验、弹窗关闭、刷新列表、路由跳转等副作用的函数；
  - 会调用接口并把接口结果映射成页面数据、表格行、详情回显或提交参数的函数；
  - 会按业务类型、状态、报表类型、来源等字段切换展示列、接口参数、计算口径或文案的函数；
  - 会计算展示派生值、比对百分比、金额 / 数量 / 比率等容易被误解来源的函数；
  - 会处理空值、缺字段、兜底、TODO、Mock 或待联调数据的函数。
- 不需要机械补复杂 JSDoc 的函数包括：
  - 输入输出和转换规则能够通过一句简洁 JSDoc 完整表达的简单转换函数；
  - 简单单字段 getter、同结构 clone / spread、直接透传和 TypeScript 类型断言；
  - 不存在业务分支、副作用、接口映射、派生计算或数据转换的简单函数。
- 简单转换可以不写 `@param`、`@returns`，但仍必须通过简洁 JSDoc 说明转换两端；复杂转换必须按“转换类注释规范”使用标准 JSDoc 标签。
- 过程注释必须贴近对应赋值、判断、接口映射、派生计算或副作用；禁止只在函数顶部写一段概括后让关键代码裸露。
- 如果某个函数被判断为“不需要过程注释”，最终自检时必须能说明原因：它是简单取值、无运行时转换或无业务副作用，而不是遗漏。

**转换类注释示例**：

```ts
// ✅ 简单转换 - 由函数注释集中说明格式和具体示例
/** ID 路径数组转逗号分隔字符串：string[] -> string，例如 ['1', '2'] -> '1,2'。 */
function getXxxPathValue(idPath) {
    return idPath.join(',')
}

// ✅ 复杂转换 - 使用标准 JSDoc 标签说明参数和返回结构
/**
 * 接口节点树转级联选项树。
 *
 * @param nodeList 接口节点树，结构为 { id, name, children }[]。
 * @param parentPath 当前节点的祖先 ID 路径，结构为 string[]。
 * @returns 级联选项树，结构为 { id, name, pathValue, children }[]。
 * @example
 * getXxxOptionTree([{ id: '1', name: '节点A', children: [] }])
 * // 返回 [{ id: '1', name: '节点A', pathValue: '1', children: [] }]
 */
function getXxxOptionTree(nodeList, parentPath = []) {
    // ...
}

// ❌ 错误 - “+”容易被理解为数组拼接
/** 当前值 + 上次值 -> 最终结果 */

// ✅ 正确 - 多个输入分别使用 @param 说明
/**
 * 根据当前结果与更新前结果生成同组单选结果。
 *
 * @param nextValues 当前选择结果，包含旧值和本次新值。
 * @param previousValues 更新前的选择结果，用于识别本次新值。
 * @returns 同组仅保留本次新值的选择结果。
 * @example
 * getXxxValues(['xxx-a', 'xxx-b'], ['xxx-a'])
 * // 返回 ['xxx-b']
 */
function getXxxValues(nextValues, previousValues) {
    // ...
}
```

**代码示例**：

```javascript
// ❌ 不推荐 - 字段级细节堆在函数顶部，后续新增字段处理时容易混乱
/** 获取查询参数：业务字段A转逗号分隔，业务字段B兼容旧字段 */
function getXxxParams() {
    return {
        ...formData.value,
        fieldA: formData.value.fieldA?.map(fieldItem => fieldItem.join(',')),
        fieldB: formData.value.fieldB ?? formData.value.oldFieldB
    }
}

// ✅ 推荐 - 转换函数集中说明格式，调用处只说明业务动作
/** 获取查询参数 */
function getXxxParams() {
    return {
        ...formData.value,
        // 业务字段转换为请求路径。
        fieldA: getXxxPathValueList(formData.value.fieldA),
        // 兼容旧数据来源，后端新老字段语义一致
        fieldB: formData.value.fieldB ?? formData.value.oldFieldB
    }
}

/** 级联路径转请求路径：string[][] -> string[]，例如 [['1', '2']] -> ['1,2']。 */
function getXxxPathValueList(pathList) {
    return pathList?.map(pathItem => pathItem.join(','))
}
```

```javascript
// ❌ 不推荐 - 具体规则堆在顶部，和实际判断分离
/**
 * 底部实时竞猜动态挂载标识
 * 业务规则：活动未结束时挂载并常驻底部；活动结束后隐藏，避免与最终排行榜重复展示
 */
isTickerFooterVisible() {
    return this.campaignState !== 'ended'
}

// ✅ 推荐 - 顶部说明“是什么”，过程里说明“为什么”
/** 底部实时竞猜动态挂载标识 */
isTickerFooterVisible() {
    if (this.campaignState === 'ended') {
        // 活动结束页已展示最终排行榜，底部实时动态不再挂载，也不保留底部占位
        return false
    }
    // 活动未结束时挂载底部实时动态，组件内部负责无消息时常驻底栏
    return true
}
```

**判断标准**：

- 注释读起来像“字段/函数名称补充” → 放顶部或 JSDoc。
- 注释读起来像“这个分支为什么要这样处理” → 放到对应分支内部。
- 注释如果离开对应代码仍无法判断是否过期 → 应移动到具体代码附近。

# TypeScript 类型问题处理规范

**核心原则**：类型报错必须优先回到真实数据结构、函数签名、组件泛型和业务边界上解决，禁止为了“让 TS 不报错”而新增无业务语义的包装函数、运行时判型、类型断言或兜底转换。

**适用场景**：接口类型、组件 props / emits、Hook 返回值、扩展字段、可选字段、泛型约束导致的类型不匹配。

**硬性红线**：禁止用 `as any`、无依据断言、空值兜底、无业务语义包装函数掩盖真实类型问题；应优先修正源头类型或业务边界。

**禁止行为**：

- 禁止为了适配类型而新增没有业务语义的函数，例如只把 `name?: string` 包装成 `name: string` 再传给工具函数
- 禁止用 `as any`、`as unknown as Xxx`、无依据的 `as Xxx` 掩盖真实类型不匹配
- 禁止为了绕过类型错误新增运行时判型函数，但该判型不服务真实业务逻辑
- 禁止把页面业务字段加入通用基础类型，只为让某个页面的类型通过
- 禁止用默认值、空字符串、空数组等方式强行满足类型，却改变业务含义

**正确做法**：

- 如果运行时本来允许字段为空，应修改源头类型，例如 `name: string` 改为 `name?: string`
- 如果组件支持扩展字段，应通过泛型、扩展类型、`Omix` 或稳定扩展点表达，而不是写页面专属断言
- 如果函数返回值被推断得过窄或过宽，应显式声明返回类型，而不是新增中间函数
- 如果组件、Hook、下拉或页面方法消费接口响应数据，应优先从 API 层导入响应类型，或定义当前页面 ViewModel 类型；禁止在消费处用 `Omix`、`as Xxx` 或临时包装函数掩盖 API 响应类型缺失。
- 如果发现接口响应类型缺少当前代码读取的字段，应先回到对应 API 响应类型确认字段来源；字段属于当前接口则补类型，字段不属于当前接口则按跨接口字段归属规范处理，不能在组件侧强行扩展成正式字段。
- 如果类型暴露出业务状态建模不清晰，应先调整状态模型，例如用 `undefined` 表示“无状态”，不要新增 `default` 枚举再到处排除
- 如果确实需要类型断言，必须能说明外部系统、组件契约或前置校验已经保证该类型成立

## 类型定义语义与业务值说明规范

**核心原则**：类型定义除了承担类型约束，还必须让维护者能直接理解字段用途、业务值含义和扩展边界；业务数字 / 字符串不能只写抽象字面量。

**适用场景**：

- API 请求 / 响应 DTO 中的状态、类型、模式、来源等业务枚举；
- 页面表单、ViewModel、组件 Props / Emits、Hook 状态中的业务联合类型；
- `Options`、常量对象、字面量联合类型及其派生类型。

**硬性红线**：

- 禁止把有业务含义的类型写成无法解释的 `1 | 2 | 3`、`'01' | '02'`，却不说明每个值的真实含义。
- 已确认的 API 类型必须保持后端字段名、值类型和值语义；类型注释应写明字段用途及每个已知值的业务名称。
- 前端内部场景类型与 API 契约类型必须分层；前端语义值不得直接伪装成后端字段或直接提交，边界处必须有明确映射。
- 类型只用于约束、没有运行时展示或判断时，不得为了补注释机械创建常量对象；可保留联合类型，并在类型声明附近逐项说明值含义。
- 类型同时参与下拉展示、标签展示、默认值、提交或条件判断时，必须复用唯一的 `Options` / 映射 / 常量数据源，并从该数据源派生类型，禁止重复维护一套联合类型和一套枚举值。
- 接口文档、抓包或后端未确认的枚举值禁止脑补；必须使用 `TODO待联调_值_用途描述` 或暂停确认。
- 新增业务值时，必须同步检查类型声明、唯一数据源、展示映射和实际分支；未知值不得静默落入旧业务分支。

**统一格式**：

- 业务枚举类型的 JSDoc 统一使用“业务字段：值=业务含义；值=业务含义”格式。
- 字符串枚举值保留引号，例如“'01'=待审核”。
- 映射内容较长时使用多行 JSDoc，但仍保持一项一个“值=业务含义”。
- 字段引用已有业务类型时，只说明字段用途和缺省语义，不重复整套枚举值。
- 仅用于编译期约束时，使用联合类型，不为了补注释机械创建常量对象。
- 参与运行时展示、默认值、提交或条件判断时，使用唯一的 `Options` / 映射 / 常量数据源，并从该数据源派生类型。

**仅用于类型约束**：

```ts
// ❌ 禁止：只能看到数字，无法知道每个值的业务含义
type XxxProcessMode = 1 | 2 | 3

// ❌ 禁止：业务含义散落在行末，没有统一的悬浮提示格式
type XxxProcessMode =
    | 1 // 人工处理
    | 2 // 自动处理
    | 3 // 定时处理

// ✅ 正确：集中说明每个具体值
/** 业务处理方式：1=人工处理；2=自动处理；3=定时处理 */
type XxxProcessMode = 1 | 2 | 3

// ✅ 正确：字符串编码保留引号，直接体现值类型
/** 审核状态：'01'=待审核；'02'=已通过；'03'=已驳回 */
type XxxAuditStatus = '01' | '02' | '03'

type XxxRequest = {
    /** 处理方式；不传表示查询全部处理方式 */
    processMode?: XxxProcessMode
}
```

字段引用已有类型时，不再复制整套枚举说明。

**参与运行时展示或判断**：

```ts
// ❌ 禁止：Options 和联合类型重复维护
const xxxProcessModeOptions = [
    { label: '人工处理', value: 1 },
    { label: '自动处理', value: 2 },
    { label: '定时处理', value: 3 }
] as const

type XxxProcessMode = 1 | 2 | 3

// ✅ 正确：Options 是唯一数据源，类型从 value 派生
/** 业务处理方式选项 */
const xxxProcessModeOptions = [
    { label: '人工处理', value: 1 },
    { label: '自动处理', value: 2 },
    { label: '定时处理', value: 3 }
] as const

/** 业务处理方式取值 */
type XxxProcessMode = (typeof xxxProcessModeOptions)[number]['value']
```

新增业务值时，只修改 `xxxProcessModeOptions`，不再同步修改第二套联合类型或映射。

**未确认枚举值**：

```ts
// ❌ 禁止：没有接口依据时猜测正式值
type XxxTargetProcessMode = 1

// ✅ 正确：在实际使用位置显性预留
const isTargetProcessMode =
    optionItem.value === 'TODO待联调_值_目标处理方式'
```

**边界说明**：

- `string | undefined`、`number | null` 等纯技术空值联合，不需要为每个技术字面量补业务说明。
- ID、金额等普通字段不是枚举时，不因类型是 `number | string` 就机械拆成值说明；应按接口契约和字段业务含义注释。
- 具体枚举展示、`includes`、分支和兜底行为继续遵循本文件「枚举映射规范」「枚举条件分支判断规范」「条件分支编写规范」「兜底值使用规范」章节。

**判断标准**：

- 只看类型声明或其唯一数据源，能否直接知道字段用途和每个业务值代表什么；
- 是否区分了 API 契约类型与前端内部场景类型；
- 是否避免为了注释新增无运行时收益的常量；
- 新增枚举值后，是否有明确的类型、展示映射和分支维护路径；
- 未确认值是否显性标记，而不是被包装成正式类型。

## type 与 interface 选择规范

**核心原则**：新增手写类型默认优先使用 `type`；进入已有 `interface` 风格文件时沿用 `interface`，需要声明合并或开放扩展时再使用 `interface`。

**执行要求**：

- API DTO、表单模型、页面 ViewModel、Hook 返回模型等新增手写类型默认使用 `type`。
- 联合类型、交叉类型、工具类型、派生类型必须优先使用 `type`。
- 已有文件整体使用 `interface` 时，新增同类接口契约继续使用 `interface`，避免同文件风格混乱。
- 需要声明合并、开放扩展、全局对象扩展或类式实现契约时使用 `interface`。
- 禁止为了统一风格批量把旧 `interface` 改成 `type`，也禁止反向批量改旧 `type`。

```ts
// ✅ 推荐 - 新增手写 DTO 默认使用 type
export type XxxDetail = {
    /** 业务编号 */
    businessNo: string
}

// ✅ 允许 - 已有 resolver 文件统一使用 interface 时，继续沿用 interface
export interface XxxDetailResolver {
    /** 业务编号 */
    businessNo: string
}
```

**代码示例**：

```typescript
// ❌ 禁止 - 只是为了满足 name 必填而新增包装函数
function getTagUserString(emailItem: TagItem) {
    return getUserString({
        email: emailItem.email,
        name: emailItem.name ?? ''
    })
}

// ✅ 正确 - getUserString 运行时本来支持无 name，应该修正源头类型
export type UserInfo = {
    email: string
    name?: string
}

const text = getUserString(emailItem)
```

```typescript
// ❌ 禁止 - 接口响应结构已确认，组件侧仍用 Omix 接收并读取字段
function handleOptionChange(optionItem: Omix) {
    setForm({ businessNo: optionItem.businessNo })
}

// ✅ 正确 - 组件消费 API 响应类型，字段来源可追溯到接口
import type { XxxOption } from '@/api/xxx'

function handleOptionChange(optionItem: XxxOption) {
    setForm({ businessNo: optionItem.businessNo })
}
```

```typescript
// ❌ 禁止 - 为了解决 class 回调类型，新增没有业务必要的判型和断言
function getTagClass(item: TagItem) {
    if (!isBusinessItem(item)) return {}

    const businessItem = item as BusinessItem
    return {
        'tag--active': businessItem.status === 'active'
    }
}

// ✅ 正确 - 字段本身是可选扩展信息，直接声明返回类型，让无值自然为 false
function getTagClass(item: TagItem): TagClassValue {
    return {
        'tag--active': item.status === 'active'
    }
}
```

**判断标准**：

- 这个改动是否只服务 TS 通过，而没有业务意义；如果是，应回到类型源头修
- 新增的函数、判型、断言是否让调用方更理解业务；如果没有，不应新增
- 类型定义是否和运行时真实数据一致；不一致时优先修类型，不靠兜底绕过
- 通用类型是否被页面业务污染；如果是，应改为扩展点或业务侧扩展类型

# 枚举映射规范

**核心原则**：枚举展示和枚举判断必须避免三元表达式、散落硬编码和重复数据源。优先判断当前模块是否已经存在下拉 Options；有下拉时复用下拉数据源，没有下拉时再使用映射对象（Map/Object）作为唯一数据源。

**适用场景**：接口状态、类型、模式、错误码、业务枚举、按钮状态、样式状态、下拉展示、提交值和条件分支判断。

**硬性红线**：禁止用三元表达式承载业务枚举；禁止重复维护 options 与 map；接口真实值不确定时必须用 `TODO待联调_值_用途描述` 或先确认。

**有下拉 Options 的展示场景**：当枚举值已经以 `CommonEnum` / `xxxOptions` 形式存在时，展示 label 必须优先复用该 options 数据源，禁止为了展示再维护一份内容完全相同的映射对象。

```javascript
// ❌ 禁止 - options 和 map 内容重复维护
const businessTypeOptions = [
  { label: "供应商", value: 1 },
  { label: "客户", value: 2 },
];

const BUSINESS_TYPE_LABEL_MAP = {
  1: "供应商",
  2: "客户",
};

// ✅ 推荐 - 直接复用已有下拉 options
const businessTypeLabel = getListOptionLabel(businessType, businessTypeOptions);

// ✅ 可选 - 特殊场景直接查找 options
const businessTypeLabel = businessTypeOptions.find(businessTypeOption => businessTypeOption.value === businessType)?.label ?? "未知";
```

**枚举 Options 与值常量边界**：

- 当需求文档明确写出“枚举值：A、B、C”时，该字段默认按枚举字段处理：表单优先使用下拉 / 单选等枚举组件，列表展示必须通过统一 Options + `getListOptionLabel(value, xxxOptions)`，禁止把中文枚举值散落写死在模板、表格 formatter 或输入框展示里。
- 若需求只提供中文枚举展示值、没有提供接口 id/code，应先区分用途：
  - 仅用于纯展示，或需求 / 接口文档明确说明提交值就是中文枚举值时，才允许 `options.value` 暂用中文枚举值本身。
  - 只要该值会参与业务判断、状态分支、禁用规则、按钮显隐、接口参数分支、组件 `active-value/inactive-value` 等逻辑，禁止直接使用“启用 / 禁用 / 系统计算”等中文展示文案作为判断值或提交值。
  - 接口真实值不确定时，必须使用 `TODO待联调_值_用途描述` 占位，把“值”紧跟在 `TODO待联调_` 后面，明确这是给接口 id/code/value 预留的值，而不是字段名或展示文案。禁止写成 `TODO待联调_用途描述值` 这种把“值”放在末尾的形式。例如：`TODO待联调_值_业务状态启用` / `TODO待联调_值_业务类型目标项`。
- 只读场景如果必须使用输入框展示，也不能直接展示原始硬编码文本，应由枚举 Options 派生展示值。
- 禁止为每个枚举项机械拆分值常量。只有枚举值会被多处业务判断、接口分支、禁用规则或跨文件复用时，才单独抽值常量；仅用于 options 展示/提交时，直接在 options 中维护 `label/value`。
- 新增默认值优先从 options 中取值，例如 `xxxOptions[0].value`；如果默认项不是第一项或有明确业务名称，再单独声明“默认值”常量，不要把所有枚举项都拆成常量。
- 当接口枚举值在静态开发或联调前存在 string / number 类型不确定时，比较前必须用显式类型归一表达，例如 `String(xxxValue) === TODO待联调_值_业务类型` 或 `Number(xxxValue) === XXX_CODE`；禁止用模板字符串 `` `${xxxValue}` === XXX_CODE `` 做隐式转字符串。模板字符串只用于文案拼接，不能用来伪装类型处理。
- 类型已由接口文档、抓包或后端确认后，优先让字段类型和常量类型保持一致，直接同类型比较；不再保留无必要的 `String()` / `Number()` 包装。

**联合类型、常量对象与 Options 的选择边界**：

- **仅用于类型约束**：值本身语义清晰，且只用于限制字段、参数或组件 Props 的取值范围，不参与多处运行时业务判断时，直接使用联合类型。禁止为了形式统一机械创建常量对象。
- **参与运行时业务判断**：值是难以直接理解的 code，或会被多个判断、配置点、文件共同使用时，使用带业务名称的常量对象作为唯一数据源，并从常量对象派生联合类型。禁止同时手写常量对象和内容重复的联合类型。
- **同时用于下拉展示**：优先以 Options 作为唯一数据源，并从 Options 的 `value` 派生类型；禁止再维护一套内容重复的常量对象。
- 判断重点不是“是否属于联合类型”，而是值是否容易理解、是否参与运行时逻辑、是否跨位置复用。
- 规则正文负责说明选择联合类型、常量对象或 Options 的原因；代码注释只描述业务身份和值含义，禁止把“仅用于类型约束”“为了统一”等写法选择说明混进业务注释。

仅用于类型约束：

```ts
/** 任务执行方式 */
type XxxExecutionMode = 'manual' | 'automatic'
```

参与运行时业务判断：

```ts
/** 业务处理模式 */
const XXX_PROCESS_MODE = {
    /** 人工处理 */
    MANUAL: '01',
    /** 自动处理 */
    AUTOMATIC: '02'
} as const

/** 业务处理模式取值 */
type XxxProcessMode = (typeof XXX_PROCESS_MODE)[keyof typeof XXX_PROCESS_MODE]
```

同时用于下拉展示：

```ts
/** 业务状态选项 */
const xxxStatusOptions = [
    { label: '待处理', value: '01' },
    { label: '已完成', value: '02' }
] as const

/** 业务状态取值 */
type XxxStatus = (typeof xxxStatusOptions)[number]['value']
```

```javascript
// ❌ 禁止 - 用模板字符串隐藏类型归一意图
const matched = `${row.type}` === TODO待联调_值_业务类型

// ✅ 正确 - 类型暂未确认时，显式说明当前比较按字符串归一
const matched = String(row.type) === TODO待联调_值_业务类型

// ✅ 正确 - 类型确认后，字段和常量保持同类型再比较
const matched = row.type === BUSINESS_TYPE_A
```

**禁止使用展示文字做业务判断**：

- 禁止用页面展示文案、标签文案、按钮文案等 UI 文字直接做业务判断，例如 `row.status === '启用'`、`type === '系统计算'`。除非用户或接口文档明确说明该字段的真实提交值/接口值就是该文字，否则必须使用接口 id/code/value、枚举 Options 的 `value`、映射对象或常量集合判断。
- 禁止使用中文、英文或任何多语言展示文案做业务判断；`label`、`name`、按钮文案、标签文案、提示文案都只能用于展示，不能控制图标、按钮状态、提交分支、权限分支、样式状态或接口参数。
- 禁止用 `includes`、正则、大小写转换等方式从展示文案中推断业务场景，例如 `label.includes('目标文案')`、`name.toUpperCase().includes('IM')`。
- 静态开发阶段如果接口只给了中文枚举值，必须集中维护在当前页面必要范围内的 Options / 映射中，再由 `value` 驱动展示和判断；不要在模板和函数里散落重复中文判断。
- 如果接口暂时只返回展示文案而没有稳定 `id/code/value`，不得把展示文案包装成确定业务判断；必须使用 `TODO待联调_值_用途描述` 预留稳定标识，并反馈需要后端补充真实枚举值。
- 枚举仅在当前局部展示使用时，不要为了“看起来规范”强行抽到可复用文件；可以在当前函数或当前模块内维护最小映射，但判断入口仍应基于统一数据源。
- 模板中可以显式写 `if / else-if` 表达复杂业务分支，但分支条件必须基于接口值、枚举 value 或 TODO 待联调值，不能基于展示文案。

```javascript
// ❌ 禁止 - 展示文案不是稳定业务标识
const visible = optionItem.label.includes('目标文案')

// ✅ 正确 - 使用接口稳定标识
const visible = optionItem.value === TARGET_SCENE_CODE

// ✅ 正确 - 后端未提供稳定标识时显性预留
const visible = optionItem.value === 'TODO待联调_值_目标场景'
```

**无下拉 Options 的展示场景**：当当前模块没有现成下拉 options，或该映射本身就是稳定业务常量时，使用映射对象统一维护 value → label。

```javascript
// ❌ 禁止：业务枚举用多层三元
const statusText = status === 1 ? '状态A' : status === 2 ? '状态B' : '未知'

// ✅ 正确：使用唯一映射数据源
const STATUS_MAP = {
    1: '状态A',
    2: '状态B'
}
const statusText = STATUS_MAP[status] || '未知'
```

**多类型条件判断**：当两个及以上类型共享相同逻辑时，必须使用正向集合判断，禁止展开成 `x === A || x === B`。集合是否抽成常量，按复用范围和业务稳定性决定：

```javascript
// ❌ 禁止 - 硬编码单值判断，新增类型时容易遗漏
v-if="rule.type === TYPE_A"

// ❌ 禁止 - 多个命中值展开成或判断，新增类型时容易漏改
v-if="rule.type === TYPE_A || rule.type === TYPE_B"

// ✅ 推荐 - 单次局部判断直接使用正向集合
v-if="[TYPE_A, TYPE_B].includes(rule.type)"

// ✅ 推荐 - 多处复用或稳定业务集合抽成常量
const TARGET_TYPES = [TYPE_A, TYPE_B]
v-if="TARGET_TYPES.includes(rule.type)"
```

`includes` 因 `undefined` 或联合类型报错时，使用 `.some(item => item === value)` 保持正向集合，禁止为了迁就类型先写 `value !== undefined && includes(value)`。

**三元表达式使用限制**：

- 只有业务定义明确且必然只有两种互斥结果的纯二元场景，才允许使用三元表达式；必须确保不存在第三种状态，也不存在未来扩展其他状态的可能
- 允许范围包括明确的 Boolean 判断，以及固定映射为 `YES/NO`、`true/false` 的二值协议字段
- 使用三元表达式前，必须有用户明确确认、需求文档、接口文档或项目已有确定代码证明该场景永远只有两种结果；仅凭“当前只看到两个值”不能认定为二元场景
- 只要存在扩展第三种结果的可能，禁止使用三元表达式
- 三元只表达永久互斥的 A / B。禁止用 `value === A ? 结果A : 结果B` 把所有非 A 都当成 B；已知值必须显式判断，未知值单独兜底。`if` 的最终 `return` 同样禁止把未判断的剩余值当成另一个已知业务结果
- 只要无法确定是否可能扩展，禁止使用三元表达式
- 如果 `null`、`undefined`、未知值或异常值具有独立业务含义，则属于第三种状态，禁止使用三元表达式
- 状态、类型、模式、错误码、业务枚举或可扩展接口标识，必须使用映射对象、明确分支或常量集合
- 三元表达式不能承载业务状态命名转换，例如把 `configured/conflict` 转成 `primary/danger`，业务状态和样式状态必须分层处理

```ts
// ✅ 正确：业务已明确且永久只有“包含 / 不包含”两种结果
requestData.binaryFlag = hasTargetCapability ? 'YES' : 'NO'

// ❌ 禁止：当前虽然只有两个状态，但未来可能扩展
const statusText = status === STATUS_A ? '状态A' : '状态B'

// ❌ 禁止：无法确定未知值或空值是否具有独立业务含义
const result = interfaceFlag === 'YES' ? enabledResult : disabledResult
```

**判断标准**：

- **有下拉 Options 的枚举展示**：禁止重复维护 Map/Object，必须优先复用 `getListOptionLabel(value, xxxOptions)` 或 `xxxOptions.find(...)`
- **无下拉 Options 的枚举展示**：禁止使用三元运算符，必须使用映射对象（Map/Object）统一维护
- **多状态判断**：禁止使用三元运算符，必须使用映射对象或明确分支
- **多类型共享逻辑**：两个及以上值共用同一结果时，必须使用正向集合 + `includes` / `some`；禁止 `===` 展开。多处复用或属于稳定业务协议时抽成常量，单次局部判断可直接内联集合。
- **固定纯二元场景**：明确、必然且永久只有两种互斥结果时，允许使用三元表达式
- **可能扩展**：只要可能增加第三种结果，禁止使用三元表达式
- **无法确定**：无法证明永久只有两种结果时，一律禁止使用三元表达式
- **存在第三种语义**：空值、未知值或异常值具有独立含义时，禁止使用三元表达式
- **业务枚举**：状态、类型、模式、错误码等业务枚举不得使用三元表达式承载分支

## 枚举条件分支判断规范

**核心原则**：当条件字段是枚举类型时，必须显式判断每个已知枚举值，禁止只判断其中一个值，再把剩余情况默认当作另一个枚举值处理，除非该默认分支确实是业务兜底并写明原因。

**跨语法一致要求**：

- 业务枚举、状态、类型、来源、模式、权限、按钮状态、图标类型、样式状态等条件分支，不区分写在 Vue template、JS / TS、TSX / JSX、computed、formatter、render 函数或映射函数中，都必须遵守同一套分支规则。
- 禁止只判断一个已知业务值，再用 `else`、`v-else`、`switch default`、三元表达式的 `:` 分支、映射对象的默认值、`??` / `||` 兜底，把其他未枚举值默认渲染成另一个已知业务表现。
- 已确认枚举值必须逐个显式判断；未知值只能走“未知 / 空渲染 / 禁用 / TODO 待确认 / 异常提示”等真正兜底分支，不能静默复用某个业务分支。
- `else`、`v-else`、`default` 只允许用于真实二元 UI 状态，例如有数据 / 无数据、加载中 / 非加载中、展开 / 收起、选中 / 未选中；如果条件来源是业务枚举或状态值，则默认不按真实二元处理。
- `switch default` 只能表达未知或异常兜底，禁止把 default 当作某个确定业务类型处理。
- TSX / JSX 中的三元渲染同样受限：禁止写成 `type === TYPE_A ? <IconA /> : <IconB />` 来承载业务枚举；应显式判断 `TYPE_A`、`TYPE_B`，未知值返回 `null` 或明确兜底 UI。

```javascript
// ❌ 禁止：只判断 A，剩余情况默认当 B
if (targetType === TARGET_TYPE_A) {
    return getAOptions()
}

return getBOptions()

// ✅ 正确：已知枚举逐个判断，未知类型单独处理
if (targetType === TARGET_TYPE_A) {
    // 类型 A 使用 A 数据源
    return getAOptions()
}

if (targetType === TARGET_TYPE_B) {
    // 类型 B 使用 B 数据源
    return getBOptions()
}

// 未识别类型，避免未来新增枚举时误走旧逻辑
return []
```

```tsx
// ❌ 禁止 - TSX 三元把非 A 都渲染成 B
return type === TYPE_A ? <IconA /> : <IconB />

// ✅ 正确 - TSX 中同样显式判断已知枚举
if (type === TYPE_A) {
    return <IconA />
}

if (type === TYPE_B) {
    return <IconB />
}

return null
```

```vue
<!-- ❌ 禁止 - Vue template 中用 v-else 吞掉未知业务类型 -->
<XxxIconA v-if="type === TYPE_A" />
<XxxIconB v-else />

<!-- ✅ 正确 - 已知枚举显式判断 -->
<XxxIconA v-if="type === TYPE_A" />
<XxxIconB v-if="type === TYPE_B" />
```

**判断标准**：

- 先判断这个条件是不是业务枚举 / 状态 / 类型 / 来源；如果是，就按枚举分支规则处理。
- 不看语法形式，看业务含义；`v-else`、`else`、`default`、三元 `:`、映射默认值，本质上都是“剩余分支”。
- 枚举值有明确含义时，每个已知值都要显式判断。
- 禁止用“非 A 即 B”的写法处理业务枚举。
- 默认分支只能用于真正的未知/兜底场景，并且必须有过程注释说明原因。
- 未来新增枚举值时，应新增独立分支，而不是复用旧默认逻辑。
- 新增一个枚举值时，页面是否会自动误入旧业务 UI；如果会，说明写法不合格。
- 未知值是否被显性处理；如果未知值悄悄展示成 A/B/C 中某一种，说明写法不合格。

# 条件分支编写规范

**核心原则**：优先使用扁平的 `if → return` 提前退出风格，避免 `if-else` / `if-elseif-else` 链式嵌套。

**适用场景**：业务状态判断、接口选择、权限 / 按钮显隐、异常兜底、提交前校验、枚举分支。

**硬性红线**：能明确判断的业务枚举必须逐个显式判断；禁止把“剩余情况”默认等同于某个具体业务类型。

**目的**：减少嵌套层级，提高可读性，新增分支时只需在末尾 `return` 前插入新的 `if` 块。

**最终 `return` 只做兜底**：函数末尾的最终 `return` 只承接“前面所有已知分支都没命中”的情况，例如未知值、异常值、非目标场景。每一个已知业务结果都必须有自己的 `if`，不能因为“当前只剩这一种情况”就省掉判断，直接放到最后返回。最终 `return` 前必须写注释，说明它兜的是什么。

**唯一例外：绝对的永久二元**：条件在逻辑上必然互补、不可能出现第三种结果时，才允许 `if (条件) return 结果A` 后直接 `return 结果B`，例如布尔值的真 / 假、两个值的相等 / 不相等。“当前只有两个枚举值”“当前只有两种模块 / 来源 / 状态”“目前只看到两种返回”都不属于永久二元，必须逐个 `if` 判断后再写兜底 `return`。无法证明是绝对二元时，一律按非二元处理。

## 相等运算符选择规范

## 正则分段渲染：用游标，不用 rest 切片 + matchAll

**核心原则**：把一段文本按正则切成「普通文本 + 高亮片段」时，**必须在原字符串上用游标推进**，禁止一边 `matchAll` 一边 `rest = rest.slice(...)`——迭代器的 `match.index` 是原字符串的索引，`rest` 变了它不变，会把后面的内容重复输出。

```ts
// ❌ 禁止 - 迭代器和 rest 脱节，数字会输出两遍（「已等待 31s1231s」）
let rest = text
for (const match of rest.matchAll(pattern)) {
  parts.push(rest.slice(0, match.index)) // match.index 是原字符串的，不是 rest 的
  parts.push(<span>{match[0]}</span>)
  rest = rest.slice(match.index! + match[0].length) // 越切越乱
}

// ✅ 正确 - 在原文上收集所有匹配，游标顺序推进
let cursor = 0
for (const match of text.matchAll(pattern)) {
  const start = match.index ?? 0
  if (start > cursor) parts.push(text.slice(cursor, start))
  cursor = start + match[0].length
  parts.push(<span key={start}>{match[0]}</span>)
}
if (cursor < text.length) parts.push(text.slice(cursor))
```

## 相等运算符选择规范

**核心原则**：JavaScript / TypeScript 默认使用 `===` 和 `!==`。`==`、`!=` 只有在明确需要抽象相等语义时才允许使用，禁止用宽松比较掩盖类型不确定。

- 类型已确认时，必须使用严格相等。
- 只包含 `undefined` 时使用 `=== undefined` / `!== undefined`；只包含 `null` 时使用 `=== null` / `!== null`。
- 同时包含 `null` 和 `undefined` 时，优先使用严格判断或项目已有 `isNil` / `isNotNil`。
- 确实需要将 `null` 与 `undefined` 视为同一空值时，允许使用 `value == null` / `value != null`，但类型必须明确包含两者；意图不明显时需在附近说明依据。
- 禁止因为接口值可能是字符串或数字，就使用 `==` 自动转换；应先确认契约，再显式归一类型并使用严格相等。
- 如果宽松比较只是为了消除 TypeScript 报错，应修正源头类型或控制流收窄，不得用 `==` / `!=` 绕过。

```ts
// ✅ 类型只包含 undefined，使用严格判断
if (xxxId !== undefined) {
    handleXxx(xxxId)
}

// ✅ 同时处理 null 和 undefined，默认仍优先严格表达
if (xxxValue === null || xxxValue === undefined) return

// ✅ 允许 - 外部契约明确两种空值语义相同
// 外部回调可能返回 null 或 undefined，二者都表示未提供值。
if (externalValue == null) return
```

**判断标准**：

- 当前比较是否能由变量类型或接口契约证明；不能证明时先确认类型，禁止用宽松比较试探运行时。
- 宽松比较是否明确依赖 `null` / `undefined` 同义等抽象相等语义；没有该需求时改用严格相等。
- string / number 等类型归一是否显式完成，避免 `0 == '0'` 这类隐式转换进入业务判断。

**代码示例**：

```javascript
// ❌ 不推荐 - if-else 链式嵌套
function getFilteredItems(type, items) {
  if (type === "a") {
    return items.filter((item) => item.parentId === 1);
  } else if (type === "b") {
    return items.filter((item) => item.value === 2);
  } else {
    return items;
  }
}

// ✅ 推荐 - 扁平 if + 最后 return
function getFilteredItems(type, items) {
  // 业务类型 a：只保留目标父级下的条目
  if (type === "a") {
    return items.filter((item) => item.parentId === 1);
  }
  // 业务类型 b：只保留目标值条目
  if (type === "b") {
    return items.filter((item) => item.value === 2);
  }
  // 未识别类型（兜底）：不做过滤，返回全部
  return items;
}
```

```javascript
// ❌ 禁止 - 已知结果 B 没有判断，直接当成最终 return
function getXxxResult(type) {
    if (type === TYPE_A) {
        return handleA()
    }
    return handleB()
}

// ✅ 正确 - 已知结果逐个判断，最终 return 只兜未知值
function getXxxResult(type) {
    // 业务类型 A：xxx
    if (type === TYPE_A) {
        return handleA()
    }
    // 业务类型 B：xxx
    if (type === TYPE_B) {
        return handleB()
    }
    // 未识别类型：不套用任何已知处理
    return undefined
}

// ✅ 允许 - 绝对的永久二元：相等 / 不相等必然互补
function getXxxAction(targetName, currentName) {
    // 目标与当前一致：直接进入
    if (targetName === currentName) return 'pass'
    // 目标与当前不一致：改道到目标
    return 'redirect'
}
```

**判断标准**：

- 每个分支独立判断，用 `if` + 提前 `return` 处理
- 每个已知业务结果都有自己的 `if` 和过程注释
- 最终 `return` 只承接未命中所有已知分支的情况，并写明兜底含义
- 删除最终 `return` 前的任一 `if` 后，最终 `return` 不应变成“替那个分支干活”
- 只有绝对的永久二元可以省略第二个 `if`；无法证明时一律补齐
- 新增场景时只需在最终 `return` 前插入新的 `if` 块，兜底不需要改

## 明确分支优先规范

**核心原则**：当业务条件可以明确判断时，必须显式写出对应分支，禁止为了省代码量用默认分支吞掉其他可明确判断的场景。兜底分支只用于未知、异常、兼容历史脏数据等确实无法提前枚举的情况。

**正向精准判断优先**：

- 当业务规则命中的是某几个明确枚举值 / 状态值时，必须用正向集合列出这些值，例如 `[A, B].includes(value)`；禁止写成 `value === A || value === B`，也禁止用 `value !== X`、`!isXxx`、“非 A” 等取反方式，把剩余值偷懒归为同一业务场景。
- 正向判断不是只针对字段名像 `status` / `type` 的变量。只要条件表达的是“命中某个明确业务场景 / 业务分支 / 业务能力 / 业务来源”，无论字段名是 `source`、`mode`、`flag`、`code`、`key`、`bringType` 还是其他业务字段，都必须优先正向判断命中的明确值；禁止用 `!==`、`!isXxx` 或“非目标值”把未枚举的其他业务场景静默吞掉。
- 只有业务本身明确是“排除某类后的全部剩余情况”，或需求 / 接口文档明确写明“除 X 外均按 Y 处理”时，才允许使用取反判断；代码附近必须写明依据和影响范围。
- 枚举值未确认时，禁止通过反向判断绕过缺失枚举；必须先确认真实 value，或用 `TODO待联调_值_用途描述` 标记后再做正向判断。
- 多个明确类型共享同一逻辑时，优先使用正向集合表达命中范围；多处复用或属于稳定业务协议时抽成有业务语义的常量集合，单次局部判断可直接内联集合。后续新增枚举时只扩展集合，禁止让新增枚举自动落入旧的取反逻辑。
- **早退判断同样受约束**：`if (条件) return`、`if (条件) continue`、`if (条件) throw` 是取反判断最常见的藏身处。当函数真实业务意图是“满足某条件时执行某动作”，禁止写成“不满足该条件就提前返回”。取反早退只适用于真正的排除语义或结构性防御，不适用于表达单一命中条件。
- **取反形态不限于函数和运算符**：`!==`、`!isXxx`、`!value`、`?.length !== N`、`!array.includes(x)`、`Object.keys(x).length !== N` 都属于取反表达。判断是否违规看语义方向——条件表达的是“命中”还是“排除”，而不是看用了哪个运算符或工具函数。
- **交付前必须按 diff 审计取反判断**：本次改动完成后，必须在修改文件中定向搜索 `!==`、`!isXxx`、`!value`、`?.length !==`、`if (!` 开头的早退。逐条确认它表达的是排除语义或结构性防御；如果实际意图是“命中某条件才做某事”，必须改为正向。无法改正向时，须在代码附近写明排除依据。
- **交付前必须审计最终 `return`**：逐个检查本次改动中，含 `if` 提前返回的函数末尾的无条件 `return`。它返回的如果是某个具体业务结果（放行、某个已知类型的处理、某个已知页面），说明这个结果没有单独判断，要补上对应的 `if`，让最终 `return` 回到兜底的位置。只有条件属于绝对的永久二元时才可保留，并在最终 `return` 前注释说明它是互补结果。

```javascript
// ❌ 禁止 - 用“非 C”偷懒覆盖 A/B，未来新增 D 会误入旧逻辑
function isTargetScene(type) {
    return type !== TYPE_C
}

// ✅ 正确 - 正向列出当前确认命中的业务类型
const TARGET_SCENE_TYPES = [TYPE_A, TYPE_B]

function isTargetScene(type) {
    return TARGET_SCENE_TYPES.includes(type)
}
```

```javascript
// ❌ 禁止 - 当前只确认“目标来源”需要刷新，却用反向判断吞掉其他来源
if (source !== TARGET_SOURCE) return
refreshList()

// ✅ 正确 - 明确命中目标业务来源时才刷新
if (source === TARGET_SOURCE) {
    refreshList()
}
```

```javascript
// ❌ 禁止 - 业务意图是“候选唯一时才赋值”，却写成“不等于 1 就返回”
function syncXxxDefault() {
    const optionList = getXxxOptionList()

    if (optionList?.length !== 1) return

    return setXxx(optionList[0].id)
}

// ✅ 正确 - 条件方向与业务意图一致；其余情况自然不赋值，无需额外 return
function syncXxxDefault() {
    const optionList = getXxxOptionList()

    // 候选唯一时才自动赋值，其余情况留空由用户处理。
    if (optionList?.length === 1) {
        return setXxx(optionList[0].id)
    }
}
```

`optionList?.length !== 1` 会把“0 个”和“多个”两种不同业务语义合并成一个分支；正向写法保留了后续给这两种情况分别加处理的空间。

```javascript
// ❌ 禁止 - 只写一个明确分支，其余全部默认处理
if (targetType === TARGET_TYPE_SUPPLIER) {
    return getSupplierOptions()
}

return getCustomerOptions()

// ✅ 正确 - 能明确的分支逐个写清楚
if (targetType === TARGET_TYPE_SUPPLIER) {
    return getSupplierOptions()
}

if (targetType === TARGET_TYPE_CUSTOMER) {
    return getCustomerOptions()
}

// 未知类型才走兜底，避免后续新增类型时误走客户逻辑
return []
```

**判断标准**：

- 能通过枚举、状态码、类型字段明确判断的分支，必须显式判断。
- 禁止把“剩余情况”默认等同于某个具体业务类型。
- 兜底分支必须表达未知/异常/兼容场景，并在代码附近写明原因。
- 后续拓展新类型时，应新增独立分支，而不是复用旧兜底逻辑。

## 兜底值使用规范

**核心原则**：兜底值必须有明确业务目的，禁止为了消除报错、让页面看起来正常、让校验通过而随手使用 `??`、`||` 或默认枚举值。兜底不能掩盖接口缺字段、历史脏数据或业务状态异常。

**兜底必须告知用户**：任何兜底逻辑完成后都必须在最终回复中明确告知用户，不能只写在代码里，也不能等用户审查 diff 才发现。告知内容至少包括兜底位置、兜底值或兜底策略、依据、影响范围和后续是否需要后端 / 用户确认。

**使用兜底前必须先判断目的**：

1. **新增初始化**：允许使用明确业务默认值，例如新增表单默认选中第一个类型
2. **纯展示占位**：允许使用 `value ?? '-'`、`list ?? []` 等不影响提交和业务判断的占位
3. **可选字段默认**：允许对非必填、非关键字段做空值兜底，例如 `remark ?? ''`
4. **历史脏数据兼容**：必须写明兼容原因，并通过提示、禁用提交、异常状态或上报让问题可感知
5. **必填字段 / 枚举 / ID / 金额 / 状态 / 提交参数**：禁止静默兜底，必须校验缺失并显式处理异常
6. **接口字段链式兜底**：只有接口文档、后端说明、历史兼容说明或明确业务规则证明多个字段语义等价时，才允许 `a ?? b ?? c` 这类链式兜底；否则禁止为了“看起来有值”跨字段兜底

**禁止行为**：

- 禁止在编辑详情回显时，把接口缺失的必填枚举默认成第一个选项
- 禁止接口字段缺失时用本地默认值继续提交，导致错误数据被保存
- 禁止用兜底让表单校验“看起来通过”
- 禁止用 `||` 兜底可能为 `0`、`false`、空字符串的有效业务值
- 禁止把接口中语义相近但来源不同的字段串成兜底链，例如“轮次方案名称”缺失时兜到“流程当前方案名称”再兜到“流程方案名称”，除非文档明确说明三者可替代
- 禁止用兜底掩盖接口缺字段、缺轮次、缺状态等联调问题；缺失时应暴露为空、标记 `TODO无此联调字段_用途描述`，或反馈后端确认
- 禁止在注释中只写“兜底展示”，必须说明兜底依据，例如“兼容旧接口无 xxx 字段”或“后端确认 A/B 字段语义一致”
- 禁止只在代码注释里说明兜底，不在最终回复里告知用户
- 禁止用静态示例值、默认日期、默认数量、默认名称等让页面看起来完整；没有真实数据时必须暴露缺口或使用 TODO 标记

**代码示例**：

```typescript
// ✅ 允许 - 新增表单初始化，业务明确默认供应商
const formData = {
    businessType: businessTypeOptions[0].value
}

// ❌ 禁止 - 编辑回显缺少类型时静默兜底为供应商，会掩盖接口异常
formData.value = {
    businessType: data.businessType ?? businessTypeOptions[0].value
}

// ✅ 正确 - 编辑回显必填枚举缺失时显式暴露问题，避免错误提交
if (data.businessType === null || data.businessType === undefined) {
    ElMessage.error('详情缺少类型，无法编辑')
    return
}

formData.value = {
    businessType: data.businessType
}

// ❌ 禁止 - 没有文档证明这些字段语义等价
const status =
    latestRoundRecord?.actionTypeName ??
    disposalRecord?.currentActionTypeName ??
    disposalRecord?.actionTypeName

// ✅ 正确 - 只取当前业务明确的数据源；缺失时让问题暴露
const latestStatus = latestRoundRecord?.actionTypeName
```

**最终回复格式**：

```md
兜底逻辑：
- 位置：xxx
  策略：缺少 xxx 时显示 / 提交 / 判断为 xxx
  依据：xxx
  影响：影响 xxx
  后续：无需处理 / 待后端补字段 / 待用户确认
```

**判断标准**：

- 兜底后是否会影响保存、查询参数、接口参数或业务分支；会影响则不能静默兜底
- 兜底值是否只是展示占位；只是展示占位才允许简单兜底
- 兜底是否会让接口缺字段、脏数据、异常状态看起来正常；会掩盖问题则禁止
- 必填字段缺失时必须显式报错或阻断流程，不能用默认值绕过
- 链式兜底中的每个字段是否有明确等价依据；没有依据时必须删除兜底或反馈确认
- 最终回复是否已明确列出本次新增或调整的所有兜底逻辑；未说明则视为交付不完整

# 函数抽象边界规范

**核心原则**：禁止为了“看起来结构化”而把简单表达式、单行字符串拼接、单次使用且无业务语义的逻辑强行抽成函数。函数抽象必须带来明确收益：复用、隔离复杂逻辑、表达稳定业务概念、封装外部差异或降低主流程认知成本。

**适用场景**：页面方法、事件处理、参数组装、接口调用包装、工具函数、常量抽离、公共函数复用。

**硬性红线**：禁止套壳函数、无业务语义二次包装、单次简单表达式抽函数；抽象必须让调用处更清晰或减少真实重复。

**禁止行为**：

- 单行表达式只使用一次，却额外抽函数
- 函数名只是重复代码行为，没有提供新的业务语义
- 为简单字符串拼接、简单取值、简单布尔判断单独建函数
- 抽函数后调用处仍然需要回看函数实现才能理解真实逻辑
- 为了添加函数注释而制造没有必要的函数
- 禁止新增“套壳函数”：函数内部只是调用另一个函数，没有新增业务判断、参数转换、副作用隔离、错误处理、复用语义或阅读收益时，应直接调用原函数。后续确实出现差异化逻辑时，再按真实变化新增函数，禁止为了“以后可能扩展”提前制造两层函数调用。
- 禁止在抽离公共函数后，再在调用方新增只负责转参、无额外业务语义的二次包装函数。公共函数已经表达稳定业务概念时，调用处应直接调用公共函数；只有调用方需要补充本页面独有的业务分支、兼容逻辑、副作用或能显著降低阅读成本时，才允许保留页面内包装函数。

**常量抽离判断顺序**：

1. **先判断确定性**：未确认的接口字段、请求参数、响应字段、枚举真实值或数据源，即使后续需要统一替换，也不能仅因为“待联调”而抽成普通常量；必须继续使用 `TODO待联调_` / `TODO无此联调字段_`、API Mock 或空 Options 显性暴露。
2. **再判断维护收益**：只有满足以下任一条件时才抽常量：同一已确认值被多个独立业务判断或配置点复用；需要跨文件复用；值本身形成稳定前端协议、项目约定或明确业务集合；集中维护后能真实降低遗漏风险。
3. **单次使用默认不抽**：只使用一次的场景标识、Tab 标识、状态值、请求值或普通文案，直接写在业务位置；不能因为名称较长、需要注释、带 TODO、以后可能复用，就提前抽常量。Mock 值按全局静态接口规范放在 API Mock 标记块或独立 Mock 文件中，不进入业务常量体系。
4. **Options 是枚举唯一数据源**：枚举只用于下拉展示、标签展示、默认值或接口提交时，直接在 `xxxOptions` 中维护 `label/value`，禁止把每个 value 再机械拆成独立常量。默认值优先从 Options 中取得。
5. **Mock 不做常量体系**：结构化 Mock 数据允许集中在独立 `.mock.ts` 文件中，但该文件只承载响应数据、响应工厂和必要场景取值；禁止为了联调替换方便建立跨业务的 `MOCK_*`、`TODO_*` 常量体系或通用临时映射层。极小响应继续直接保留在 API 的 `@mock-start` 块内。
6. **常量必须说明业务身份**：确实需要抽离的常量必须用 JSDoc 说明来源、具体值含义和使用范围；禁止只写名称相似但没有稳定业务概念的常量。

**简单枚举命中判断不额外封装**：

- 当判断只是“当前值是否等于类型 A / 类型 B”或“列表是否包含类型 A / 类型 B”这类简单枚举命中逻辑时，优先在当前响应式派生、分支或提交逻辑中直接写出判断条件，禁止再封装一层 `isXxxType` / `hasXxxType` / `getXxxVisible` 等函数导致阅读链路变长。
- 只有判断逻辑被多处复用、条件组合较复杂、需要隔离外部差异、或函数名能表达稳定业务概念时，才允许抽函数。
- 直接写判断时必须在附近写清楚业务注释，说明命中的具体类型、枚举值来源和对应业务表现，禁止留下无注释的裸枚举判断。

**重复业务判断统一入口**：

- 同一业务判断在同一组件或模块中重复出现 3 次及以上时，应抽成语义明确的谓词函数，统一供显隐、禁用、样式或脚本分支复用。
- “简单判断不额外封装”只适用于单次或少量使用；达到真实重复门槛时，统一判断入口优先，避免业务条件调整或联调字段替换时漏改。
- 判断依赖当前行、选项或其他入参时，使用接收入参的普通纯函数；禁止为了复用带参数判断建立外部响应式状态或参数化 `computed`。
- 待联调字段参与重复判断时，TODO 字段和值应保留在谓词函数的实际比较位置，便于后续统一替换；禁止为了抽离判断将其包装成无依据的正式字段或普通常量。
- 多处条件只有字段、枚举和命中语义完全一致时才共用同一谓词函数；语义不同的判断禁止为了减少代码强行合并。

```vue
<!-- ❌ 禁止 - 同一业务判断散落在多个模板属性中 -->
<XxxTag v-if="row.TODO待联调_业务状态 === TODO待联调_值_目标状态" />
<XxxButton :disabled="row.TODO待联调_业务状态 === TODO待联调_值_目标状态" />
<XxxPanel :class="{ 'is-target': row.TODO待联调_业务状态 === TODO待联调_值_目标状态 }" />

<!-- ✅ 正确 - 同一业务判断统一复用谓词函数 -->
<XxxTag v-if="isTargetBusinessRow(row)" />
<XxxButton :disabled="isTargetBusinessRow(row)" />
<XxxPanel :class="{ 'is-target': isTargetBusinessRow(row) }" />
```

```ts
/** 判断当前行是否命中目标业务状态 */
function isTargetBusinessRow(row: XxxRow) {
    return row.TODO待联调_业务状态 === TODO待联调_值_目标状态
}
```

```javascript
// ❌ 禁止 - 简单类型命中又封装一层，阅读时需要跳转确认函数内部
function hasTargetType(typeList) {
    return typeList.includes(TYPE_A) || typeList.includes(TYPE_B)
}

const visible = computed(() => hasTargetType(form.typeList))

// ✅ 正确 - 直接写出命中的业务类型，并用注释说明业务表现
const visible = computed(() => {
    // 类型 A / 类型 B：展示目标字段
    return form.typeList.includes(TYPE_A) || form.typeList.includes(TYPE_B)
})
```

**代码示例**：

```javascript
// ❌ 禁止 - 单次使用的简单拼接，不需要函数
function getInviteObjectKey(objectCode, objectCodeIndex) {
    return `${objectCode}_${objectCodeIndex}`
}

const row = {
    inviteObjectKey: getInviteObjectKey(objectCodeItem, objectCodeIndex)
}

// ✅ 正确 - 直接内联，调用处更清晰
const row = {
    inviteObjectKey: `${objectCodeItem}_${objectCodeIndex}`
}
```

```javascript
// ❌ 禁止 - 页面内函数只是给公共函数转参，没有新增业务语义
function getBusinessDisabled() {
    return getXxxDisabled({ businessType, loading, hasValue })
}

const isBusinessDisabled = computed(getBusinessDisabled)

// ✅ 正确 - 直接在响应式派生点调用公共函数
const isBusinessDisabled = computed(() => getXxxDisabled({ businessType, loading, hasValue }))
```

```javascript
// ❌ 禁止 - 只是套壳，没有新增任何处理
function handleXxx(dataList) {
    return fetchXxx(dataList)
}

// ✅ 正确 - 直接调用已有函数
fetchXxx(dataList)

// ✅ 可以新增函数 - 后续确实出现本页面独有处理时再抽
function handleXxx(dataList) {
    if (!isBusinessScene.value) return

    return fetchXxx(dataList)
}
```

```javascript
// ✅ 可以抽函数 - 存在稳定业务语义或复杂兼容逻辑
function getStaffGroupOptions(staffGroupItem) {
    const staffOptions =
        staffGroupItem.staffOptions ??
        staffGroupItem.staffList ??
        staffGroupItem.staffOptionList

    if (Array.isArray(staffOptions)) return staffOptions

    return []
}
```

**判断标准**：

- 只用一次、只有一行、没有业务命名价值 → 不抽函数
- 能直接看懂的简单表达式 → 优先内联
- 函数只是“换个名字调用另一个函数” → 不抽；等出现真实业务分支、参数整理、错误处理或复用需求时再新增函数
- 有复用、有复杂分支、有接口差异、有稳定业务概念 → 可以抽函数
- 抽函数后必须让主流程更清晰，而不是增加跳转成本
- 单次使用、语义清楚、没有稳定业务概念 → 不抽常量
- 仅因待联调、方便替换、可能复用 → 不抽常量
- 多个独立业务分支复用、跨文件复用或形成稳定协议 → 可以抽常量
- 仅用于 Options 展示和提交 → Options 自身作为唯一数据源，不拆枚举项常量
- 文案需要多处保持一致、跨文件复用，或是产品统一口径 → 可以抽常量，并用 JSDoc 说明业务含义和使用场景

# 变量命名规范

**核心原则**：在循环迭代（如 `map`、`forEach`、`find`）或复杂的业务逻辑方法中，**禁止使用含义不明的单字符变量名**（如 `s`、`t`、`i`、`item` 等）。必须使用完整、具有语义化的单词进行命名。

**目的**：解决复杂业务场景下变量指代不明、容易混淆的问题，同时便于后期全局搜索和维护。

**代码示例**：

```javascript
// ❌ 禁止 - 含义不明的单字符变量名
allSettlements.map((s, index) => {
  const tiers = parseAmountRange(s.amountRange || '')
  return tiers.map(t => ({ ... }))
})

// ✅ 推荐 - 语义明确的完整单词
allSettlements.map((settlementItem, index) => {
  const monthlyTiers = parseAmountRange(settlementItem.amountRange || '')
  return monthlyTiers.map(tierItem => ({ ... }))
})
```

**判断标准**：

- **禁止简写**：禁止使用 `s`、`t`、`v` 等缩写代替业务对象名
- **语义化**：变量名应准确描述其代表的数据内容（如 `settlementItem` 而非 `item`）
- **例外情况**：仅在极简的二行以内、逻辑单一的箭头函数中，且不涉及复杂对象属性访问时，才可视情况允许使用 `item` 或 `val`，但仍优先推荐完整命名。
