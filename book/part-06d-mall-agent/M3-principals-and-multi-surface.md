# M3 · 三类主体与多端：一个运行时，三张门

> M2 把 claim 的形状定了。这一章往上走一层：claim 从哪来、谁签的、签的时候怎么知道你是谁、能看哪家店。
>
> 读完能回答三个问题：身份怎么传，租户隔离落在哪几层，三个产品面怎么共用一个运行时。

## 1. 结论：一个运行时，三个产品面，九个入口

| 产品面 | 入口 | 谁在用 | entry_type | principal_type |
|---|---|---|---|---|
| C 端 | App 客服 / 小程序 / H5 客服 | 买家 | `c_service` | `user` |
| 商家端 | 商家工作台 / 商家移动端 / 开放 API | 商家客服、运营、服务账号 | `b_workbench` | `staff` |
| 平台端 | 运营后台 / 审核台 / 质检台 | 平台运营、审核员、质检员 | `ops_console` | `operator` |

九个入口归成三个 `entry_type`，三个 entry_type 对应三种主体、三套主 Agent 配置。它们落到同一个 `/v1/runs`、同一个 RunManager、同一批 2512 张卡上。

"多端"在本书里的准确含义是：**一套运行时，三个 BFF，三段身份来源**。入口之间的差异只有四样东西：claim 由谁签、L0 选哪套主 Agent 配置、能看到哪些域包、要过哪条权限闸。这四样都是数据，不是分叉的服务。

如果真做成三套服务，代价不在多写三遍代码，而在三份版本要同时评测、三份发布要同步、三个池子各按自己的峰值买卡。2512 张卡是按一个总池的 7000 QPS 算出来的（第 13 章），切成三池就丢掉了错峰。

## 2. 一段验外部，二段验内部

```mermaid
flowchart LR
  subgraph C["C 端产品面"]
    C1["App / 小程序 / H5"] --> C2["C 端 BFF"]
  end
  subgraph B["商家端产品面"]
    B1["工作台 / 移动端 / 开放 API"] --> B2["商家端 BFF"]
  end
  subgraph P["平台端产品面"]
    P1["运营后台 / 审核台 / 质检台"] --> P2["平台端 BFF"]
  end
  C2 --> J["X-Internal-Context（JWS）"]
  B2 --> J
  P2 --> J
  J --> R["运行时 /v1/runs"]
```

第一段验的是各面的外部凭据，第二段验的是内部 JWS。外部凭据是各面的私事，内部 claim 是三方共享的契约：

| 产品面 | 外部凭据 | 谁验 | 关键字段 | 谁转成 claim |
|---|---|---|---|---|
| C 端 | 用户登录态（App、小程序、H5 各自签发） | 用户中心 | `user_id`、`app_id` | C 端 BFF |
| 商家端 | 商家 SSO | 商家账号中心 | `tenant_id`、`staff_id`、`role` | 商家端 BFF |
| 平台端 | 内部 SSO | 内部权限中心 | `operator_id`、`permissions` | 平台端 BFF |

三个 BFF 验的 token 各不相同，签出来的 claim 同一张表、同一套密钥体系（M2 §2 的七项验签）。运行时只认第二段，不碰外部凭据，也不问外部系统。

### 2.1 BFF 签 claim 前要做的四件事

1. **验外部凭据**，把账号解出来。
2. **定 `tenant_id`**，规则在下一节。
3. **装 `subject_units`**：拿本次入口和对象 id 去业务库查，这个账号有没有权访问这个对象。
4. **脱敏**：手机号、地址、支付尾号在这一步换成占位，不写进运行时日志。

第 3 件最容易漏。前端传一个 `order_id` 上来，BFF 直接把它塞进 `subject_units`——这等于让用户自报家门。`subject_units` 要由 BFF 反查业务库得出，不是收上来的。

同一个人可能戴两顶帽子：商家客服账号本人也是个买家。两顶帽子走两个入口、两份 token、两张 claim，不能拼起来。运行时按 `entry_type` 校验 `principal_type`，不匹配先于任何业务逻辑返回 `FORBIDDEN`：

| entry_type | 允许的 principal_type |
|---|---|
| `c_service` | `user` |
| `b_workbench` | `staff` |
| `ops_console` | `operator` |

这张表是运行时对 claim 的第一道检查：入口说你是谁，claim 里也必须是同一个身份。

## 3. tenant_id 从哪来

| 主体 | tenant_id 是 | 来源 | 例子 |
|---|---|---|---|
| C 端买家 | 这次对话所在的那家店 | 店铺客服入口带的 shop_id，BFF 向商家中心核对一次 | 从 A 店客服进来 → `t_a` |
| 商家员工 | 登录的商家 | 商家 SSO | `t_a` |
| 平台运营 | 平台租户 | 平台 SSO | `t_platform` |

**tenant 是商家，不是买家**。买家的 `user_id` 不挂在某个商家名下，他的一张订单才挂在商家名下。所以 C 端请求的 tenant 由"他要办的那张单属于哪家店"决定：从哪家店的客服入口进来，就套哪家店的配置、配额与隔离。

买家跨店，`user_id` 不变；每个店的订单、售后单、身份关系各自一份。**一次 run 只挂一个 `tenant_id`**。用户问"A 店和 B 店哪个便宜"，只能选一家再建 run，一个 run 里跨两家店是配置、配额、RLS 都没法算的。

平台运营跨租户走另一条路：claim 里带 `scope_tenants`（这次被授权的租户集合）和 `permissions` 里的 `platform.cross_tenant.read`；查询带 `target_tenant_id`，运行前校验它落在 `scope_tenants` 内。每次跨租户读落一条审计：谁、何时、查了哪个租户、哪个工单号。默认关闭——开的是权限点，不是把 operator 设成超级租户。

```json
{"permissions": ["platform.cross_tenant.read"],
 "scope_tenants": ["t_a", "t_b"],
 "target_tenant_id": "t_a",
 "ticket_id": "TK-2201"}
```

平台客服代客查单还要一层 `act_as`：

```json
{"principal_type": "operator", "act_as": {"user_id": "u_88", "ticket_id": "TK-2201"}}
```

- `principal_type` 仍是 `operator`，`tenant_id` 仍是平台租户；`act_as` 只收窄视野：可见对象取"该用户自己的对象 ∩ 客服权限"，能力名单也取交集。
- 不能借 `act_as` 变成买家身份：改地址、退款到别处这类写操作仍需走 `confirmation.required`（M15），确认人还是平台客服，不是那位买家。
- `act_as` 的有效期不晚于工单关闭时间；工单关了，claim 也不认。

## 4. 租户隔离落在八层

以为租户隔离是表上加一个 `tenant_id`、SQL 里写一个 where。实际是八层各做一遍，缺哪一层都会串号：

| 层 | 机制 | 漏了会怎样 |
|---|---|---|
| 入口 | BFF 只从登录态取 tenant_id，不从 body 与 query 取 | 改一个参数就能看别家店 |
| 运行 | run 开始冻结 grant 快照（tenant_id + subject_units + 授权） | 在途改权、越权 |
| 工具 | ToolGateway 每次调用校验 tenant_id 与对象归属 | 一次工具调用把数据拉出来 |
| 存储 | 每张业务表有 tenant_id 与 RLS；`app.tenant_id` 没设 → 0 行 | 一条漏写 where 的 SQL 读全表 |
| 缓存 | 缓存 key 带 tenant 前缀 | 热点 key 命中别家的结果 |
| 检索 | 向量检索带 tenant 过滤，索引按租户分区 | 召回别家的商品与会话 |
| 推理 | prefix cache 的缓存键带 tenant salt | 别的租户的 KV 前缀被复用 |
| 对象存储 | 对象 key 前缀 `tenant_id/`，签名 URL 带租户校验 | 换个 id 就能看别家的图 |

存储这层的 RLS 长这样：

```sql
CREATE POLICY tenant_isolation ON run
  USING (tenant_id = current_setting('app.tenant_id', true));

BEGIN;
SET LOCAL app.tenant_id = 't_a';
SELECT ... FROM run WHERE run_id = $1;
COMMIT;
```

`SET LOCAL` 只在事务里有效，连接还回池里不会把租户带错。这是连接池场景下最容易踩的一个坑：写成 `SET`（不是 `LOCAL`）改了会话变量，下一条请求会带着上一个租户的上下文跑。

RLS 是兜底，不是主防线。它挡的是"漏写 where"这类 bug；"这个动作能不能做"的判定在应用层（M6）。两层加起来才叫隔离。

没设 `app.tenant_id` 时，`current_setting(..., true)` 返回 NULL，谓词恒假，查询 0 行。这是 fail-closed：查不到，不是查全。看见 0 行先看日志里有没有设租户上下文，别急着改 where。

## 5. 同一个能力，三个面长得不一样

| 场景 | C 端能力 | 商家端能力 | 平台端能力 |
|---|---|---|---|
| 查退款进度 | `c.after_sale.view` | `b.after_sale.view` | — |
| 提退款申请 | `c.after_sale.refund_apply` | — | — |
| 审退款 | — | `b.after_sale.refund_review` | — |
| 改价 | — | `b.catalog.price_set` | — |
| 判投诉 | — | — | `p.policy.complaint_judge` |

同名不同权，就拆成两条能力，不是一条能力加一个 role 参数。`c.after_sale.refund_apply` 与 `b.after_sale.refund_review` 是两条记录：风险等级不同、评测集不同、可见样本不同。把它们塞进一个 capability 用 role 分支，评测集就得混着跑，过不过来也说不清。

商家端的角色是 L2 商家配置里的一份默认值，精确到能力的判定在 M6 的四层闸：

| 商家角色 | 默认可见域包 | 能写什么 | 默认不能 |
|---|---|---|---|
| 客服 | `b.reception`、`b.order`（读）、`b.after_sale`（读） | 会话回复 | 退款审核、改价 |
| 运营 | `b.catalog`、`b.marketing`、`b.analytics` | 活动报名、商品信息 | 退款审核 |
| 管理员 | `b.*` | 配置与授权 | 跨租户读 |

## 6. 容量：不按面切池

三面共用一个池。2512 张卡、7000 QPS 是按总峰值算的；按面切池的代价是丢掉错峰——C 端的晚高峰与商家端的早高峰错不开，每个池都要按自己的峰值买单。

配额在请求侧做：租户级限流加入口级配额，配的是每秒请求数与 token 预算，不是卡。一个商家的大促流量把池子打满时，要看到的是 `RATE_LIMITED` 与 `retry_after_ms`，而不是别的商家跟着慢。

## 7. 失败模式

| 现象 | 根因 | 修法 | 章 |
|---|---|---|---|
| 买家能查到别家店的订单 | BFF 把前端传的 order_id 直接放进 `subject_units` | 由 BFF 反查业务库，只装本账号有权访问的对象 | M3 |
| 商家客服看到不属于本店的工单 | 角色只在前端隐藏了入口 | L4 快照 + RLS 兜底，不靠前端藏 | M6 |
| 向量检索召回别家商品 | 检索没带 tenant 过滤 | 查询强制 tenant_id，索引按租户分区 | M16 |
| 两个商家命中同一条缓存 | 缓存 key 没带 tenant 前缀 | key 以 tenant 开头 | M14 |
| 平台运营的只读权限在后台改了数据 | 只读只做到 UI 层 | L4 判读与写，写要审批 | M6 |
| 员工离职还能操作 | 授权只在登录时查一次 | 吊销清单 + 运行时二次校验 | M4 |
| 回答串出别家店铺的信息 | prefix cache 跨租户复用 | 缓存键带 tenant salt | 10B |
| 运营用商家入口调商家能力 | entry_type 与 principal_type 没做绑定校验 | 入口决定主体，不匹配直接 403 | M3 |
| 交接班后同一工单看到的不一样 | 每次请求现查角色，没有冻结 | 授权快照随 run 冻结 | M6 |
| 附件地址换一个 id 能看别家图 | 对象 key 用了全局 id | 前缀 `tenant_id/` + 签名 URL 校验 | M18 |

## 8. 否决与推翻条件

否掉的方案：

- **三个产品面各起一套运行时**。权限设计的麻烦被"隔离"掉了，代价是写三套评测、三份发布、三筐卡；2512 张卡切三池按各自峰值买，比合池贵。用一套运行时加三个 BFF。
- **把 `tenant_id` 放进请求 body**。客户端可改，且和签名 claim 成了两个来源。tenant 只能从登录态与入口来。
- **只靠 RLS**。RLS 挡漏写的 where，挡不住"该不该做这个动作"。授权在应用层，RLS 是兜底。
- **给 operator 一个跨租户的超级角色**。跨租户只能是按工单逐次的 `scope_tenants` + 权限点 + 审计。
- **一个能力加 role 参数、三个面共用**。同名不同权就拆成两条能力，评测与风险等级各自独立。

推翻条件：

1. 某个产品面有硬性的独立部署要求（数据驻留、等保隔离）才拆池；拆的时候把它的峰值单独算一遍。
2. 跨租户读超过一个阈值（每秒几百次）时，另设运营读库，不再走带 RLS 的在线库。
3. 平台运营要直接写（不只是看审），先补审批流与双人复核，再放开 L4。
4. 租户规模上到 1 万，要重测 RLS 每查询的代价，必要时改 schema-per-tenant 或分区表。

## 9. 验收

1. 给出九个入口中的一个，说出它的 entry_type、principal_type、主 Agent 配置与可见域包。
2. 说出租户隔离的八层，每层漏了会出现哪种现象。
3. 一句话说清为什么 tenant 是商家不是买家，以及一次 run 为什么只挂一个 tenant。
4. 给定一个 claim，说出这次能读写哪些对象、能不能跨租户。
5. 说出平台运营跨租户读的三个条件：权限点、`scope_tenants`、审计。

## 10. 复盘卡

```
我原来以为三个产品面是三个系统；实际是一个运行时加三个 BFF，
差在 claim、L0 选的主 Agent、可见域包与权限闸。
我原来以为租户隔离是数据库里加一个 where；实际是八层：入口、运行、工具、
存储、缓存、检索、推理、对象存储，每一层都要各做一遍。
差在：隔离是每一层都要负的责，不是数据库一层的活。
```

## 11. 延伸

- **M4 控制面**：租户级配置覆盖与发布。
- **M5 域包与能力目录**：域包的 principal 白名单。
- **M6 能力权限：四层闸**：L1–L4 怎么判。
- **M9 状态与存储**：RLS、连接池与事务里的 `app.tenant_id`。
- **M14 ToolGateway**：调用时的租户与对象校验。
- **M16 记忆引擎**：记忆的租户归属。
- **M18 多模态**：对象存储的租户前缀。
- **第 10B 章 KV 生命周期**：[10B](../part-03-inference/10B-kv-lifecycle.md) 讲前缀缓存的多租户。
- **第 39 章 威胁模型**：[39](../part-10-security/39-threat-model-gates.md) 讲越权路径的全景。
