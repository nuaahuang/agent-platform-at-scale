# M5 · 域包与能力目录：选完域，就是 7 个能力

> M4 冻结了 35 份配置，可 120 个能力不会一起写进主 Agent 的 prompt。
>
> 这一章讲三件事：一个能力怎么描述，18 个域包怎么分，怎么从 120 个里缩到 4–18 个。评审时要能对上某个具体能力，说出它在哪个域、靠什么被选中、选错域又会怎样。

## 1. 结论：选域这一刀已经砍到位，不用再排序

| 数 | 值 | 它回答了什么问题 |
|---|---|---|
| 域包 | 18 | 能力按什么分组 |
| 能力 | 120 | 域均 6.7 个，最少 4、最多 9 |
| 选域后候选 | 1–2 个域，4–18 个 | 主 Agent 一次看到的能力全集 |
| 主 Agent 可见能力 | 所选域全量，≤18 | 没有 top_k |
| 子 Agent 可见工具 | ≤8–12 | 白名单直接注入 |
| 单 run 计划项 | ≤8，常态 3–5 | 一次 run 真的会用几个 |

算账：每个能力的元数据 100–150 token，120 条全量注入 1.2–1.8 万 token。L1 选完域，平均 6.7 个，700–1,000 token；最坏是两个 9 个能力的域并上，18 个，1,800–2,700 token。省下的那十倍，在选域这一步就已经发生。

剩下的 4–18 个不再排序。再排一次要从 18 个压到 12 个，省不到 900 token，换来的是 embedding 模型、向量索引、一套阈值、一份召回评测，按 M2 的 800ms 预算还要占 10–30ms。这个规模下不划算，所以 L2 召回不设：L0 硬过滤、L1 选域、整域注入、工具白名单，就这四步。

四步里只有 L1 调模型：`agent:route_classifier` 读 18 个域的目录——域名、一句话，加上该域 120 个能力的名字——自己判断选哪 1–2 个，不用关键词规则。目录由注册表按域渲染，加一个能力就多一行。

门槛留给以后：单域超过 20 个能力（整域注入超过约 3,000 token），或者跨域并集超过 25 个，再回来看域内排序（第 9 节）。

## 2. 三层对象，各有各的唯一来源

| 事实 | 唯一来源 | 为什么放这 |
|---|---|---|
| 实现存在、入参 schema、kind、风险等级 | 代码里的 `CODE_CAPABILITIES` | 保证实现真存在，schema 无法伪造 |
| 描述、触发例句、tags、域、状态、owner、评测集 | `app:capability_registry` 配置单元 | 可运营调整，可发布、可回滚 |
| 模型、prompt、工具白名单、限额 | `agent:<id>` 配置单元（M4 的 35 份） | 已有机制，不动 |

三份东西同名不同责：注册表回答"它是什么、何时用"，域包回答"这个域有哪些、补哪句话"，运行配置回答"跑起来用哪个模型、哪些工具"。改描述只动注册表，改话术只动配置单元，两者互不触发。

加载时做三方一致性校验，任何一条不过这个能力就置 `excluded` 并告警：注册表里的 `capability_id` 得在代码里存在且 kind 对得上；得有对应的已发布配置单元；`requires_write=true` 的 `risk_level` 得是 `MUTATION_CRITICAL`；声明了 `attachment_kinds` 的得是视觉能力；所属 `domain_id` 得在域包里；`status=active` 的得配了 `owner` 与 `eval_set_ref`。

## 3. CapabilityMeta：一个能力的十九个字段

```json
{
  "capability_id": "c.after_sale.view",
  "kind": "subagent",
  "config_unit": "agent:c.after_sale",
  "domain_ids": ["c.after_sale"],
  "display_name": "售后单查询",
  "description": "按售后单号查一个退款或退货的进度：当前状态、最近节点、预计完成时间",
  "dispatch_hint": "问售后进度、退款到哪了、退货物流",
  "trigger_examples": ["我的退款到哪了", "售后单 AS-77104 什么状态"],
  "tags": ["退款", "售后", "退货", "进度"],
  "entry_types": ["c_service"],
  "attachment_kinds": [],
  "requires_write": false,
  "risk_level": "READ_ONLY",
  "input_schema": {"type": "object", "properties": {"after_sale_id": {"type": "string"}}},
  "status": "active",
  "version": "v3",
  "owner": "after-sale-team",
  "eval_set_ref": "eval_routing_c_after_sale_v2",
  "priority": 90
}
```

十九个字段分成五组，各给一个读者：

| 组 | 字段 | 给谁看 |
|---|---|---|
| 身份 | `capability_id`、`kind` | PlanValidator、加载校验 |
| 模型 | `display_name`、`description`、`dispatch_hint`、`trigger_examples` | 主 Agent 的 dispatch 投影、L1 路由的例句 |
| 路由 | `domain_ids`、`tags`、`entry_types`、`attachment_kinds`、`priority`、`status` | L0 硬过滤、L1 选域、注入顺序 |
| 权限 | `requires_write`、`risk_level`、`input_schema` | M6 的四层闸、PlanValidator、ToolGateway |
| 治理 | `config_unit`、`version`、`owner`、`eval_set_ref` | 发布、审计、评测 |

`description` 面向模型，一句话讲"做什么、输入什么、输出什么"；`dispatch_hint` 是给主 Agent 的短句，要互斥、要带用户的说法；`trigger_examples` 是 3–8 条典型表达，路由目录里不展开它（会到万 token），路由 prompt 每个域抽 1 条做 few-shot，其余进评测集。几个字段别写成一回事——`trigger_examples` 写得像用户，`description` 写得像接口。

`entry_types` 决定这个能力出现在哪个产品面。C 端的 `c.after_sale.view` 写 `["c_service"]`，商家端的 `b.after_sale.view` 写 `["b_workbench"]`，两条能力、两个域、两份评测集。M3 说过的"同名不同权拆两条能力"，在目录里的落点就是 `entry_types` 不同。

## 4. DomainPack：一个域的清单

```json
{
  "schema_version": 1,
  "domain_id": "c.after_sale",
  "display_name": "退换退款",
  "owner": "after-sale-team",
  "status": "active",
  "capabilities": [
    {"capability_id": "c.after_sale.view", "priority": 100},
    {"capability_id": "c.after_sale.apply", "priority": 90},
    {"capability_id": "c.after_sale.return_ship", "priority": 80},
    {"capability_id": "c.after_sale.cancel", "priority": 70},
    {"capability_id": "c.after_sale.evidence", "priority": 60},
    {"capability_id": "c.after_sale.exchange", "priority": 50}
  ],
  "prompt_additions": {
    "dispatch": "本域只处理 C 端买家的售后单；商家审核走 b.after_sale 域。"
  },
  "selection": {"max_domains": 2, "inject": "whole_domain"},
  "allowed_tenants": ["*"],
  "version": "v2"
}
```

域包管三件事：域内有哪些能力、它们的 `priority`、这个域给模型补一句什么。`selection.max_domains` 管 L1 最多选几个域，`inject: whole_domain` 写死"整域注入，不截断"。

`prompt_additions` 的合并顺序是全局 system、平台与租户规则、域包规则，后一层不能放宽前一层的红线。`allowed_tenants` 是灰度用的，先给 `t_pilot` 看，再放 `*`。

`priority` 在整域注入下只决定 prompt 里的排列顺序，不决定"选不选"——一个域的能力全在，顺序对结果的影响有限。它留着是为了第 9 节那条域内排序的退化路径。

一个能力可以挂多个 `domain_ids`，比如 `c.promo.price_protect` 同时挂 `c.promo` 与 `c.after_sale`。域包只放 `capability_id` 与优先级，能力本体只在注册表里存一份；同一能力被两个域命中时，按 `capability_id` 去重，只注入一次。

## 5. 120 个能力怎么摊到 18 个域

| 域包 | 能力数 | 子 Agent | 代表能力 |
|---|---|---|---|
| `c.pre_sale` | 8 | 1 | `c.pre_sale.recommend`、`c.pre_sale.compare` |
| `c.product` | 7 | 1 | `c.product.params`、`c.product.review_summary` |
| `c.order` | 8 | 2 | `c.order.view`、`c.order.address_change` |
| `c.after_sale` | 8 | 2 | `c.after_sale.view`、`c.after_sale.apply` |
| `c.invoice` | 4 | 1 | `c.invoice.apply`、`c.invoice.reissue` |
| `c.promo` | 6 | 1 | `c.promo.coupon`、`c.promo.price_protect` |
| `c.member` | 5 | 1 | `c.member.points`、`c.member.level` |
| `c.payment` | 5 | 1 | `c.payment.fail`、`c.payment.method` |
| `c.complaint` | 4 | 1 | `c.complaint.create`、`c.complaint.progress` |
| `c.service` | 5 | 1 | `c.service.appointment`、`c.service.warranty` |
| `b.reception` | 9 | 1 | `b.reception.reply`、`b.reception.handoff` |
| `b.order` | 9 | 2 | `b.order.ship`、`b.order.batch_ship` |
| `b.after_sale` | 9 | 2 | `b.after_sale.approve`、`b.after_sale.amount` |
| `b.catalog` | 8 | 2 | `b.catalog.price_set`、`b.catalog.stock` |
| `b.marketing` | 6 | 1 | `b.marketing.campaign`、`b.marketing.coupon` |
| `b.analytics` | 4 | 1 | `b.analytics.daily`、`b.analytics.conversion` |
| `p.policy` | 9 | 1 | `p.policy.complaint_judge`、`p.policy.rule_lookup` |
| `p.risk` | 6 | 2 | `p.risk.signal`、`p.risk.case` |

十八行加起来 120，和 M1 的预设一致：C 端 10 域 60 个，商家端 6 域 45 个，平台端 2 域 15 个。单域 4 到 9 个，平均 6.7。选一个域，候选是 4–9 条；两个域并集，最坏 9+9=18 条。注入的提示量：单域 600–1,350 token，最坏 1,800–2,700 token。

域数只有 18，L1 的提示词放的是域目录：18 行，每行域 id、一句话，再接这个域的能力名（用 `display_name`，如"售后单查询""退款申请"）。120 个能力名全列上，整份目录约 1.2–1.6 千 token。它所有域共享，只在 L1 那一次调用里出现，不进主 Agent 的上下文预算。

为什么把能力名也放进去：只给 18 个域名，"退款到哪了"该归售后还是订单，模型只能猜；把 `c.after_sale` 下面"售后单查询、退款申请、退款进度"列出来，判定才有据。这些名字注册表里本来就有，不另写一份。

把 `top_k=12` 的账也算清：单域 6.7 个，12 比它还大，这个截断根本不会发生。真正会截断的只有跨两个 9 个能力的域时（18→12），砍掉 6 个、省 900 token——代价是可能砍掉该用的那个。不划算。

## 6. 四步：L0 硬过滤、L1 选域、整域注入、工具白名单

```mermaid
flowchart TB
  Q["一次请求<br/>输入 · 主体 · 入口 · 附件"] --> L0["L0 入口预路由 · 确定性<br/>task_type / 租户订阅 / 角色 / 附件 kind"]
  L0 -->|"命中 fixed_flows[task_type]"| FF["固定 Flow，不进域路由"]
  L0 --> L1["L1 域路由 · LLM<br/>读 18 域目录，选 1–2 个"]
  L1 --> INJ["整域注入<br/>所选域的全部能力 · 4–18 条"]
  INJ --> MA["主 Agent dispatch / plan"]
  MA --> TL["工具白名单<br/>子 Agent 的工具 ≤8–12"]
  TL --> TG["ToolGateway"]
```

| 步 | 输入 | 做什么 | 输出 | 耗时 | 调模型吗 |
|---|---|---|---|---|---|
| L0 | `task_type`、`entry_type`、租户订阅、角色、附件 `kind` | 硬过滤，命中固定流程就短路 | 候选域池（≤18） | <1 毫秒 | 否 |
| L1 | 用户输入、附件概要、域目录（18 域、120 个能力名） | 一次 LLM 结构化调用，在 18 个域里选 1–2 个 | 1–2 个 `domain_id` 加 confidence | p95 ≤200 毫秒 | 是，1 次 LLM（`agent:route_classifier`） |
| 整域注入 | 所选域的 `capabilities` | 全量取出，不排序、不截断 | 4–18 条描述 | <1 毫秒 | 否 |
| 工具注入 | 子 Agent 的 `tools` 白名单 | 直接投影 | ≤8–12 个工具 | <1 毫秒 | 否 |

M2 的 800ms 预算里，L1 这一跳给 200ms：拼目录、一次小模型调用、输出 ≤40 token、回来一次 schema 校验。它和后面那 380ms 的"主 Agent 首字"分开记账——路由用的模型是 `agent:route_classifier` 那一份配置，不是主 Agent 的。整域注入是查表拼接，不花时间。

一个容易反过来的判断：以为 top_k 是省钱的那一步。实际省钱的是选域——120 到 7 已经发生完了；再从 7 个里选 5 个，省下的是几百 token。

## 7. 路由伪代码

```python
WHOLE_DOMAIN_LIMIT = 20   # 单域超过它才需要域内排序；120 规模下不触发
MAX_DOMAINS = 2

async def select_catalog(ctx, run_ctx, registry, packs):
    # L0：不调模型，先砍掉无权、入口不符、状态不对的
    if run_ctx.task_type in FIXED_FLOWS:
        return FixedFlow(FIXED_FLOWS[run_ctx.task_type])
    pool = [m for m in registry.capabilities
            if m.status == "active"
            and ctx.entry_type in m.entry_types
            and m.domain_ids & ctx.subscribed_domains
            and authorized(ctx, m)]
    if not pool:
        return clarify("这个需求暂时没有可用的能力")

    # L1：LLM 读域目录判定，不做关键词规则
    catalog = render_domain_catalog(pool, registry)   # 18 行，约 1.2–1.6k token
    d = await route_classifier(run_ctx.input, run_ctx.attachments, catalog,
                              k=MAX_DOMAINS)
    domains = d.domain_ids

    # 整域注入：所选域的候选全给，按 capability_id 去重
    caps = dedupe(m for d in domains for m in pool if d in m.domain_ids)
    if len(caps) > WHOLE_DOMAIN_LIMIT:
        caps = await rank_within_domain(run_ctx.input, caps, top_k=12)
    return RouterDecision(domains=domains, candidates=caps)
```

`route_classifier` 就是 M4 里 33 个配置单元中的 `agent:route_classifier`，有自己的一份模型、prompt 和 `limits`。它看到的是 L0 过滤后的域目录：没订阅、入口不匹配的域根本不在里面，所以它选不出无权的域。输出只有 `{domain_ids, confidence}` 两个字段；schema 不过或 200ms 没回来，按第 10 节那条退路走。

`dedupe` 按 `capability_id` 去重——一个能力可以挂两个域。`rank_within_domain` 在 120 的规模下永远不会进入，它是第 9 节那条退化路径，等某个域长到 21 条才启用。这份代码里没有 `min_score`、没有 `must_include`、没有分数：整域注入之后，不存在"没被召回"这回事。

## 8. 三个集合分清楚，否则会出一个很难查的 bug

| 集合 | 内容 | 进 Prompt 吗 | 模型能在计划里选吗 |
|---|---|---|---|
| `model_selectable` | 所选域的全部能力（经 L0 过滤） | 是 | 是，`PlanValidator` 按它校验 |
| `internal_flow_ids` | `forced_flow_id`、`fallback_flow_id`、`fixed_flows` | 否 | 否，由入口或降级路径确定性触发 |
| 全量白名单 | `flow:main_agent.orchestration.subagents` | 否 | 否，只是候选池与权限上限 |

三者最容易混的是中间那个。`fallback_flow` 得一直在运行时可解析的投影里（降级要用），又不能写进主 Agent 的 prompt 让它随意选；`PlanValidator` 用 `model_selectable` 做二次校验，模型幻觉出的、不在所选域里的能力会被拒；`fast_path` 的目标能力不在 `model_selectable` 里时，升级到 `complex_path`，不硬走。

有一点要说透：选域只缩小候选范围，不管安全边界。`ToolGateway` 的授权、`ToolGrant` 的读写字、HITL 确认、前置护栏一条都不动。域选错了，能造成的后果是被拒或者走澄清，不会变成越权。

## 9. 什么时候才需要域内排序

现在不排序不代表永远不。三个触发条件，任一满足就回来评审：

1. 单域 active 能力超过 20 条，整域注入约 3,000 token；
2. 一次请求的候选并集超过 25 条；
3. 整域注入的 token 超过总上下文预算的 30%。

到了那一步，排序按成本分两段上。先上词法（BM25 对 `tags`、`display_name`、`dispatch_hint`），一个倒排索引，没有 embedding 成本；`top_k` 12、`min_score` 0.2 也从那时才开始有意义。词法跑一轮 Recall@12 低于 95%，才引入向量：那时才会多出一个 embedding 模型、一份索引（内存矩阵或 pgvector）、一套版本管理，以及 `must_include` 的 2 个保底名额。

在那之前，唯一的"省事版排序"是拿 `priority` 截前 12 条。它能省 token，但会固定砍掉低优先的能力，而且要维护一份准确的优先级——那本身就是一份排序。不如把这笔钱和时间省下来。

## 10. 选错域怎么办：四条路，外加一个回退开关

| 情况 | 动作 | 不做的事 |
|---|---|---|
| 两个域都像 | 并集，域总数仍 ≤ `max_domains`（2） | 不扩成 3–4 个域 |
| 路由 LLM 的 confidence < 0.7 | 取它同一回答里给的两个域做并集（`max_domains`=2） | 不直接取全量 18 个域 |
| 路由超时、输出非法、模型不可用 | 退到入口配置的 `default_domains`（每入口两个），标 `route_degraded=true` | 不退成 120 条全量注入 |
| 执行中才发现要另一个域 | 带 observations 重调一次路由，最多扩 1 次 | 不让子 Agent 自己去找能力 |
| 候选为空 | 走 `clarify`，或者 `direct_answer` | 不把全量 120 条塞回 prompt |
| 要把路由整个关掉 | `routing.enabled=false`，回退为全量 120 条注入 | 不做一半开一半关 |

`routing.enabled=false` 是回退开关：上了新路由出了事，改一个字段、发一次配置单元就回去了，行为回到改动前。它的代价是 120 个能力又全进 prompt（1.2–1.8 万 token），所以只当救急用。

域选窄了的代价是"该用的能力不在所选域里"。出路只有两条：带 observations 扩域一次，或者澄清。禁止子 Agent 自己去找别的域——那会绕过 L1 的计数与审计。

## 11. 评测：540 条用例，按域内能力数扫

评测集 `eval_routing` 共 540 条，一条用例五个字段：`input`、`attachments`（`kind` 列表）、`expected_domains`、`expected_capabilities`、`catalog_scale`。其中单域 360 条，跨域 120 条，无关或该澄清的 60 条。

| 指标 | 目标 | 怎么算 |
|---|---|---|
| 域路由准确率 | ≥95% | 预测域集合与期望的 IoU |
| 整域覆盖率 | ≥99.5% | 期望能力落在所选域能力全集里的比例 |
| dispatch 准确率 | ≥92% | dispatch 选中的能力与期望一致 |
| 非法计划率 | ≤0.5% | 计划里出现 `model_selectable` 以外能力的 run 占比 |
| 路由耗时 | p95 ≤200ms | 从收到请求到 `route_classifier` 返回 `domain_ids` |
| 路由 token | 输入 ≤1.6k，输出 ≤40 | 一次 `route_classifier` 调用 |
| 注入 token | p95 ≤2,700 | 所选域全部能力描述，按 100–150 token 一条估 |

规模扫描换一个方向：病例不变，把某个域包的能力数从 4 加到 8、12、20、30（用合成的能力元数据），看注入 token、域内准确率与 TTFT（Time To First Token，首 token 延迟）。到了 20 条，注入 token 破 3,000、TTFT 可见变差，就是第 9 节的门槛。

在线看两个日志：`agent.capability_routed` 带 `domain_ids`、`candidate_count`、`strategy`（llm / union / expand / default）、`injected_tokens_est`、`latency_ms`；`agent.plan.validation_failed` 看非法能力生成率。告警线：clarify 率突增、注入 token p95 超过 2,700、路由 p95 超过 200ms。日志只记能力 id 与计数，不记用户输入。

## 12. 失败模式

| 现象 | 根因 | 修法 |
|---|---|---|
| 新能力上了白名单，却永远选不到 | 注册表与域包没加 | 三处同改：注册表、域包、白名单 |
| "退款"被路由到 `c.order` | `c.after_sale` 的能力名不够显眼，"售后单查询"里没有"退款"两个字 | 改 `display_name` 或 `description`；在路由 prompt 的 few-shot 里补一条；拿评测集回测 |
| 一个能力在两个域重复注入 | 没按 `capability_id` 去重 | dedupe，取一份 |
| 租户没订的能力被注入 | L0 过滤漏了 domain 维度 | 先过滤再注入；未授权能力描述不进 prompt |
| 域内能力涨到 30 条，上下文超了 | 没有整域注入的上限 | `WHOLE_DOMAIN_LIMIT=20` 告警，触发第 9 节排序 |
| 元数据与代码不一致 | 改了代码没改注册表，或者反过来 | 启动时三方校验，失败标 `excluded` 并告警 |
| 例句里出现真实用户对话 | 复制了几条真实会话 | 例句只收构造过的；不写用户数据 |
| `fallback_flow` 在 prompt 里被模型选了 | 把内部流程当成了候选 | 三个集合分开；`PlanValidator` 只认 `model_selectable` |
| 路由超时或输出不是合法 JSON | LLM 调用慢，或 prompt 让它写了废话 | 输出压到两个字段；超时退 `default_domains` 并标 `route_degraded=true`；对同一输入做短缓存 |
| 跨域并集把 18 个域都选了 | `max_domains` 没有硬上限 | 硬上限 2 |
| 以为"选进这个域就能用全部能力" | 把域当成了权限边界 | 权限看 M6 的四层闸与 `requires_write`，域只管可见性 |
| 代码里留着 `top_k=12` 却从不触发 | 120 规模没有截断场景 | 删掉那条路径，只留 `WHOLE_DOMAIN_LIMIT` 分支 |

## 13. 否决与推翻条件

否掉的做法：全量目录注入（1.2–1.8 万 token）；在 120 规模做 BM25 加向量的域内排序（4–18 个候选里排序，省下的 token 抵不过一个 embedding 服务）；一开始就上向量库与持久化索引（同上）；一开始就上域协调 Agent（120 个还用不到第二层）；让 L1 直接选能力（120 条里错选率高，先选域把池子缩到 7 个）；选错域后退回全量 120 条（把省下的 token 还回去）；用关键词规则选域（每加一个能力都要补一条规则，漏一条就是一次路由事故）；把域当权限边界；每请求查一次注册表（run 开始冻结快照，请求路径只读内存）。

推翻条件：

1. 单域 active 能力 > 20（整域注入 > 3,000 token）或跨域并集 > 25 → 域内排序：先 BM25，Recall@12 不够再加向量。
2. 能力 > 500 或单域 > 50 → 评审 Domain Coordinator，受控两级委派。
3. 域数 > 40 → 分层域组，先选组再选域。
4. 路由 p95 连续两个发布 > 200ms → 先对输入哈希做短缓存、压短目录；仍超才谈退回规则，而且只做超时兜底，不是主路。
5. 注册表 > 500–1,000 条 → `app:capability_registry` 搬到 `pgvector`，只读快照的 API 形状不变。

## 14. 验收

1. 说出 CapabilityMeta 的五个字段组，各给谁看；`trigger_examples` 与 `description` 有什么差别。
2. 说出 `model_selectable`、`internal_flow_ids`、全量白名单三个集合的区别，各举一个用错它会产生什么后果。
3. 给定"我的退款到哪了"，写出 L0、L1、整域注入每一步看到的集合多大；并说清为什么这里不需要 top_k。
4. 说出域内排序的三个触发条件，以及为什么 120 个能力的规模下不启用它。
5. 说出评测集的一个字段、一个指标目标和一个告警线。
6. 说出 L1 交给模型的目录里有什么（18 行域、120 个能力名）、它输出几个字段、超时走哪条退路。

## 15. 复盘卡

```
我原来以为 120 个能力总要有一层召回。其实 L1 选完域只剩 4–9 个，
整域注入就是最优解；top_k=12 在单域里等于全选。
我原来以为 top_k 是省钱的那一刀。实际省钱的是选域：120→7，
再从 7 个里挑 12 个省不下什么，换来的是一套向量检索。
我原来以为 18 个域写 18 条关键词规则就够了。其实"退款到哪了"该进售后还是订单，
规则写不准；把 120 个能力名放进目录，让模型自己判，错了有评测集可回滚。
```

## 16. 延伸

- **M4 控制面**：[M4](M4-control-plane-config-release.md) 讲 `app:capability_registry` 与 `app:domain_packs` 这份快照怎么发布与冻结。
- **M6 能力权限**：选域之前还有四层闸。
- **M11 主 Agent 三路分流**：dispatch 拿到 4–18 条之后怎么选。
- **M12 Plan IR**：`PlanValidator` 怎么用 `model_selectable` 校验。
- **M14 ToolGateway**：工具白名单之后的授权与限流。
- **M19 从 120 到 500+**：什么时候引入域内排序与域协调器。
- **第 20 章 上下文**：[20](../part-06-harness/20-context-assembly.md) 讲上下文预算怎么切。

一句话收口：这一层只有一刀——选域。域没选错，域里的能力就全是你的；选错了，加一个 top_k 也救不回来。
