# sky Java 实践总结

> **来源**：开发 sky Java 项目时总结的写法，不是企业文档原文。
> **生效条件**：当前任务是 sky Java 项目。判定依据：项目存在 `pom.xml` / `build.gradle`，且任务归属 sky。
> **优先级**：用户最新确认 > `enterprise/sky/lang/java.md` 与 `enterprise/sky/backend/` 的企业原文 > 本目录 > `rules/lang/` 个人通用规则。
> **边界**：本目录只补企业原文没写的写法。与企业原文冲突时，不覆盖原文，交付中说明冲突点和执行依据。

## 项目能力与惯例查证规范

**核心原则**：在 sky 后端项目实现任何通用能力或接口形态前，必须先查项目是否已有依赖、封装、惯例用法；有就复用，没有才允许手写或自定。同时**已有写法不等于正确写法**：查到的惯例如果本身不规范，不得直接沿用，必须判断后决定。禁止看到手边的工具类就用，也禁止看到老代码这么写就跟着写。

**适用场景**：

- **基础能力**：分布式锁、异步任务、线程池、限流、重试、缓存、ID 生成、JSON 处理。
- **接口形态**：分页、排序、导入导出、批量操作、统一响应包装、参数校验。

**触发信号**：准备写 `new ThreadPoolExecutor`、手写 Lua、手写 `setnx`/`expire`、写 `@Async`、写重试循环、写工具类静态方法、写分页 Controller、写 `@RequestParam` 接分页参数。

**硬性红线**：

- 禁止只看当前类、当前模块就决定实现方式。至少 grep 整个项目：`pom.xml` 有没有现成依赖（如 Redisson、Guava、Hutool），有没有同能力的封装类（`XxxUtil`、`XxxHelper`、`@Xxx` 注解），同类能力有几处在用。
- 禁止手写已被成熟组件覆盖的能力。项目已引入该组件时，手写等价逻辑视为重复造轮子。
- 禁止用「手写更可控」「组件太重」作为不复用的理由而不说明具体差异。
- 禁止把「老代码这么写」当成沿用依据。查到的惯例若有明显缺陷（类型不安全、绕过代理、易出错、和主流写法冲突），不得沿用，必须选择更规范的写法并向用户说明。

**正确做法**：

1. **查依赖**：`grep pom.xml` 看有没有 Redisson、Guava、Hutool、Resilience4j 等基础库。
2. **查封装**：grep `RedissonClient`、`RLock`、`@Lock`、`XxxUtil`、`XxxHelper`，找项目现成入口。
3. **数用法**：同类能力有 3 处以上在用某一方案时，新代码默认对齐；但若该方案有缺陷，按第 5 条处理。
4. **判断惯例质量**：对查到的惯例问三个问题——类型是否安全？是否绕过了框架机制（代理、事务、校验）？新人容易写错吗？任一为「是」即视为不规范。
5. **不规范时不沿用**：选择更规范的写法（通常是框架原生或主流社区的写法），并在交付时说明：项目惯例是什么、为什么不沿用、本次用了什么。
6. **都没有才手写**：手写时在代码附近说明为什么不复用（哪个组件不满足、哪个语义不同）。
7. **交付时说明查证结果**：复用了什么、沿用了什么惯例、否决了什么惯例及原因。未说明时视为查证未完成。

**代码示例**：

```java
// ❌ 禁止 - 项目已引入 Redisson 并有 5 处在用，却手写 Lua 续期锁
private static final String RENEW_IF_OWNER_SCRIPT =
    "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('expire', KEYS[1], ARGV[2]) else return 0 end";

// ✅ 正确 - 复用 Redisson，看门狗自动续期
RLock lock = redissonClient.getLock(lockKey);
if (!lock.tryLock(0, TimeUnit.SECONDS)) { return; }
try { ... } finally { lock.unlock(); }
```

```java
// ❌ 禁止 - 项目其他分页接口都用 @RequestBody Query<T>，这里却用 @RequestParam 单接分页参数
@PostMapping("/page")
public ResultData<IPage<XxxVO>> page(@RequestBody XxxQueryDTO query,
                                      @RequestParam("current") long current,
                                      @RequestParam("size") long size) { ... }

// ✅ 正确 - 对齐项目惯例
@PostMapping("/page")
public ResultData<IPage<XxxVO>> page(@RequestBody Query<XxxQueryDTO> query) {
    return ResultData.ok(xxxService.page(query));
}
```

```java
// 惯例不规范时的处理：项目某处用 @Async 且同类内部自调用（绕过代理，实际同步执行）
// 不得因为「项目这么写过」就跟写；改用显式线程池提交，并说明原因
```

**判断标准**：

- 新写的每个通用能力或接口形态，能否说出「查了哪些依赖、哪些封装、几处在用、惯例是否规范」。
- 沿用的惯例，能否说出它为什么值得沿用。
- 否决的惯例，能否说出它哪里不规范。
- 手写方案旁边有没有「为什么不复用」的说明。

## 业务取值承载规范

**核心原则**：类型、状态、查询方式等会进接口、会分支、会有文案的业务取值，必须复用项目已有枚举；没有才新增枚举。禁止在 Service、Helper 里再写一套 `private static final int`。

**适用场景**：sky Java 项目新增或修改接口入参、出参、Service 分支，且取值表示业务类型、状态或查询方式。

**硬性红线**：

- 禁止把会进接口、会分支的业务取值写成类内 int 常量。
- 禁止把枚举类型直接写进接口字段。接口继续传 `Integer` 或 `String`。
- 已有枚举值对不上当前分组时，禁止套用残缺枚举，也禁止补一套未确认的值。

**正确做法**：

- 判断侧使用 `XxxEnum.ITEM.getCode().equals(value)`。
- 常量只承载单个类内部、不进接口、不给前端、不参与业务分支的技术值。
- 找不到完整枚举时，保持原集合，并在交付中说明缺口。

```java
// ❌ 禁止 - 查询方式会进接口、会分支，却在类里再写一套常量
private static final int QUERY_TYPE_CODE = 1;

if (Objects.equals(queryType, QUERY_TYPE_CODE)) {
    return queryByCode(keywords);
}

// ✅ 正确 - 接口仍传 Integer，判断侧用枚举
if (XxxQueryTypeEnum.CODE.getCode().equals(queryType)) {
    return queryByCode(keywords);
}
```

**判断标准**：

- 这个值是否会进接口、参与分支或对应文案。会，就用枚举。
- 接口字段是否仍是 `Integer` 或 `String`。
- 复用的枚举是否覆盖当前全部分组。不覆盖，就不能套用。

## 接口文档版本注解规范

**核心原则**：接口入参或出参发生变化时，必须用当前开发版本号标注本次契约。禁止把后续变更继续留在旧分类或旧版本里，导致文档只能看到最初那一版。

**适用场景**：sky Java 项目新增接口，或修改已有接口的请求参数、响应字段、字段类型、字段含义。

**版本来源**：

- 版本号取当前开发分支的 `vx.x.x`。例如分支是 `feature/v4.1136.0`，版本号就是 `v4.1136.0`。
- 分支名对不上、存在多个候选版本，或用户指定了别的版本时，先问用户，禁止自行挑选。

**正确做法**：

- 在发生契约变化的方法上追加版本 tag，沿用项目已有写法：`@ApiOperation(value = "业务名称", tags = "v4.1136.0")`。
- 版本 tag 只写 `vx.x.x`，不写 `vx.x.x_分类`。
- 同一个版本可以标注多个接口，也可以跨不同业务分类。
- 未改入参、出参的方法不补版本 tag。
- 类上的业务分类 tag 保持原分类，不用版本号替换分类名。

```java
// ❌ 禁止 - 入参已变，仍留在旧分类，文档看不到本次版本
@ApiOperation("查询业务列表")

// ✅ 正确 - 当前分支 feature/v4.1136.0，只标本次变化的方法
@ApiOperation(value = "查询业务列表", tags = "v4.1136.0")
```

**判断标准**：

- 本次是否改了入参或出参。没改，不加版本 tag。
- 版本号是否来自当前开发分支，或用户已确认。
- 是否只写 `vx.x.x`，没有拼分类名。

## 外部化配置项定义规范

**核心原则**：新增或修改 Nacos 配置项（`@ConfigurationProperties`、`@Value`、`@ConditionalOnProperty` 等）时，前缀命名、字段名、默认值、是否必填必须先查现有配置和同类 Properties 后再定，禁止凭代码上下文自行拍板。配置中心是运行时唯一事实来源，代码里写的默认值只是兜底，不是依据。

**适用场景**：新增 `@ConfigurationProperties` 类、给已有 Properties 加字段、在 Service 里用 `@Value` 取值、新增 Nacos data_id。

**触发信号**：准备写 `@ConfigurationProperties(prefix = "...")`、准备给配置类加字段、准备在 `bootstrap.yml` 加 `shared-configs`。

**硬性红线**：

- 禁止未读现有 Nacos 配置就定义配置项。至少要知道：该服务现有 data_id 里同一前缀下已有什么、命名是 kebab-case 还是 camelCase、有没有已被占用的 key。
- 禁止凭「这个默认值看起来合理」就写死默认值。默认值必须有来源：产品确认、历史配置、或同项目同类配置的惯例；三者都没有时先问用户。
- 禁止用代码里的默认值反推线上配置。上线前 Nacos 没配、走默认值，不代表线上就该是这个值；确认线上要不要配是独立决策，必须单独问。

**正确做法**：

1. 先读配置中心：`sky_nacos_get_config` 读目标 data_id；读不到（404 / 连接不对）时，明确告诉用户「读不到 xx 配置，无法确认现有 key」，停下等用户决定，禁止跳过这步直接写代码。
2. 再看同类：grep 项目里其他 `@ConfigurationProperties`，对齐前缀层级、字段命名风格、默认值写法。
3. 字段定义完成后，交付时单独列出「新增配置项」清单：前缀、字段、默认值、每个默认值的来源；来源是「自己定的」必须标注并说明理由，让用户能一眼否决。
4. 发布时 Nacos 步骤的内容必须来自「现有配置 + 本次增量」，禁止从代码默认值生成完整配置段。增量模式下也必须先读到现有值才能写 `config_changes`。

**代码示例**：

```java
// ❌ 禁止 - 没读 Nacos，前缀和默认值都是自己拍的
@ConfigurationProperties(prefix = "xxx.mail")
public class XxxMailProperties {
    private Long intervalMs = 1_000L;  // 为什么是 1000？没依据
}

// ✅ 正确 - 交付时标注来源，让用户能否决
// 新增配置项（前缀 xxx.mail，来源：Nacos 现有 xxx.sms 前缀类推）
// - intervalMs=1000：自己定的，参考 xxx.sms.interval 的 500，邮件比短信慢一倍
// - enabled=true：产品确认上线即开启
```

**判断标准**：

- 新增配置项的前缀、字段名、默认值，能否每个都说出「来自哪里」。
- 读不到 Nacos 时，是停下来告诉用户，还是跳过继续写。
- 发布单的 Nacos 步骤，是基于现有配置增量，还是从代码默认值生成。
