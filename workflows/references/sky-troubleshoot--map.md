# 入口地图

回答「东西在哪」。只记事实，不记方法。

- 事实来源：2026-12 排查实证，后续每次排查按主工作流 §2 补充。
- 失效信号：MCP 连接名、库名、Nacos 服务名、本地路径变化时，更新本文件；禁止在业务代码或排查过程中静默兼容旧值。
- 允许写具体值（库名、表名、路径），禁止写密码 / Token / 密钥。
- 地图没有的入口 = 当前环境查不了，告知用户需要什么，不绕路。

## 目录

- MCP 连接
- Nacos 服务名（两套前缀）
- 数据源 ↔ base-mysql 子模块
- 二方包契约（Feign 参数类）
- 本地仓库
- 常用表速查
- 常用枚举速查

## MCP 连接

| MCP | 连接名 | 能查什么 | 注意 |
| --- | --- | --- | --- |
| `sky-mcp` | `mysql-06` | `itnio_account`（账户库：tbUserRechargeRcd / tbuser / tb_u_recharge_record 等） | |
| `sky-mcp` | `mysql-13` | `kunlun_fico` / `kunlun_srm` / `kunlun_crm` / `kunlun_qm` / `kunlun_sys` / `kunlun_workflow` + `itnio_account_slave` | fico = 财务中心库 |
| `sky-mcp` | `nacos-01` | 测试 Nacos，68 个服务配置 | 服务名两套前缀，见下 |
| `sky-mcp` | `mysql-05` | nacos / guard / xxl_job 元数据库 | 一般不碰 |
| `sky-mcp` | `mysql-08` | bigdata / voice studio 等 | 一般不碰 |
| `sky-mcp` | `mysql-11` | — | ENOTFOUND，连不上，别重试 |
| `sky-mcp` | `mysql-12` | — | caching_sha2_password，连不上，别重试 |
| `ops-logs` | — | 线上 Pod 日志 / ES / 告警 / 事件 / OOM / 慢 SQL / HPA | `query_logs`、`query_es_logs`、`query_incident_timeline`、`query_alerts`、`query_slow_query` |
| `sky-ops-release` | — | 发布单 / Pod / 服务日志 / Ingress / 工作负载 | `list_pods`、`query_logs`、`get_release_status`、`get_ingress` |
| `more-tool` | — | GitLab 分支 / MR / 流水线状态 / PingCode | `compare_branches`、`list_merge_requests`、`get_pipeline_status` |
| 无 | — | 生产库直连 | 需要时告知用户提供，不要猜 |

先用 `sky_list_modules` 确认连接名仍然存在，再查。

## Nacos 服务名（两套前缀，搜不到时换另一个）

- 昆仑侧：`skyline-kunlun-<模块>-web`（如 `skyline-kunlun-fc-web`、`skyline-kunlun-srm-web`）
- itnio 侧：`itnio-<域>-manager-web` / `itnio-<域>-customer-web` / `itnio-kunlun-<模块>-service`
- 账户服务（充值记录等下游）：`itnio-account-staff-kunlun-service`，**本地无源码**，但 Nacos 配置可用 `sky_nacos_get_config` 查。
- 网关：`skyline-kunlun-sys-getway-service`（注意拼写是 getway）。

## 数据源 ↔ base-mysql 子模块

看表结构先搜这里，比找 mapper 快。每个子模块 = 一个数据源，实体类 `@TableName` 直接给表名。

路径：`skyline-kunlun-base/skyline-kunlun-base-mysql/skyline-kunlun-base-mysql-<名>/src/main/java/.../`

accountslave · fico · srm · crm · csc · qm · sys · hrm · at · rpt · workflow · emailbox · download · operation · monitor · ca · oldcrm · oldsrm · oldsrs · oldemail · sms-operation · vos5000 · umami

- `accountslave`：itnio 账户库只读实体（`TbUserRechargeRcd`、`Tbcustomer`、`Tbuser` 等）
- `fico`：财务中心库（`VodAccount` 等）

## 二方包契约（Feign 参数类 / 返回类）

本地搜不到源码时，去本地 Maven 仓库解 jar：

1. 路径：`D:\mavenRepository\com\itniotech\<域>\<artifact>\<版本>\`
2. 版本以**引用方 pom** 为准，不是目录里最新的（例：fc-web 引用 `itnio-account-feignapi-staff` 4.1345.0-SNAPSHOT，不是 5.7.0）
3. 解压后 `javap -p <Class>.class` 看字段；`javap -v` 可看 Feign 的 `@PostMapping` 路径

常用 artifact：`itnio-account-feignapi-staff`（账户服务 staff 侧接口）、`itnio-account-base-entity`（账户库实体）、`skyline-kunlun-feignapi-*`（昆仑各服务 Feign）。

## 本地仓库

| 仓库 | 路径 | 职责 |
| --- | --- | --- |
| fc-web | `D:\Project\KunlunJava\skyline-kunlun-fc-web` | 财务中心：充值记录 / 发票 / 到款 / 退款 |
| srm-web | `D:\Project\KunlunJava\skyline-kunlun-srm-web` | 供应商资料 / 账号绑定 / 归属人 |
| eam-web | `D:\Project\KunlunJava\skyline-kunlun-eam-web` | 设备 / 租赁 / 押金单 / 销售单 |
| crm-web | `D:\Project\KunlunJava\skyline-kunlun-crm-web` | 客户 / 合同 |
| qm-web | `D:\Project\KunlunJava\skyline-kunlun-qm-web` | 取码 |
| base | `D:\Project\KunlunJava\skyline-kunlun-base` | 实体 / 枚举 / mapper xml / 多数据源 |
| feignapi | `D:\Project\KunlunJava\skyline-kunlun-feignapi` | 昆仑各服务 Feign 契约 |
| 主前端 | `D:\Project\KunlunUI\skyline-kunlun-ui-main-1` | `views/<模块>/routes.ts` 反查页面 |

接口文档（测试）：`https://gw-kunlun.tyhtest.com/doc.html#/home`，无需登录。

## 常用表速查

| 表 | 库 | 关键字段 / 说明 |
| --- | --- | --- |
| `tbUserRechargeRcd` | itnio_account | 平台充值记录。`type` 1 消费用户 / 2 供应商；`idxUserId` 充值账号 ID；`userAlias` 别名；`account_type` 账号类型；`recharge_type` 充值类型 |
| `tb_u_recharge_record` | itnio_account | U 平台充值记录 |
| `finance_vos_recharge_record` | itnio_account | 语音充值记录 |
| `srm_supplier_account` | kunlun_srm | 供应商 ↔ 账号绑定。`supplier_id` 资料层供应商 ID；`account_id` 账号层 ID；`account_type` 见枚举 |
| `srm_customer_owner` | kunlun_srm | 供应商归属人（`supplier_id` → `staff_id`） |
| `vod_account` | kunlun_fico | VOD 账户主表。`account_alias` 唯一；`staff_id` 归属人 |
| `tb_vod_account` | — | **不存在**，VOD 主表是 `vod_account`（fico 库），别在 account 库找 |

## 常用枚举速查

| 枚举 | 位置 | 值 |
| --- | --- | --- |
| 供应商账号类型 | srm-web `SupplierAccountTypeEnum` | 1 短信 / 2 语音 / 3 AI 语音 / 4 DID / 5 社媒 / 101 VOD / 201 TVS / 301 取码 |
| VOD 充值类型 | fc-web `RechargeExpEnum` | 43 VOD 收款 / 44 VOD 退款 / 45 VOD 消费 / 46 VOD 转移 |
| 充值记录账号类型 | `tbUserRechargeRcd.account_type` | 7 = VOD（与 SRM 的 101 **不是同一套编码**，这是常见对不上的来源） |
