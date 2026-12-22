# M5 · 域包与能力目录：120 个能力怎么找到 12 个

> M4 冻结了 35 份配置，可 120 个能力不会一起写进主 Agent 的 prompt。
>
> 这一章讲三件事：一个能力怎么描述，18 个域包怎么分，路由怎么从 120 里选出 12 个。评审时要能对上某个具体能力，说出它在哪个域、靠什么被召回、召回失败又会怎样。

## 1. 结论：120 个能力，主 Agent 一次只看见 12 个

| 数 | 值 | 它回答了什么问题 |
|---|---|---|
| 域包 | 18 | 能力按什么分组 |
| 能力 | 120 | 一个能力的描述有多长 |
| 主 Agent 可见能力 | ≤12 | 一次 dispatch/plan 看到多少 |
| 子 Agent 可见工具 | ≤8–12 | 一个子 Agent 一次能调多少工具 |
| 单 run 计划项 | ≤8，常态 3–5 | 一次 run 真的会用几个 |

按每个能力的元数据 100–150 token 算，120 条全量注入就是 1.2–1.8 万 token，占掉上下文预算的一半以上。裁到 top-12 之后是 1,200–1,800 token，差不多差一个数量级；每一轮 dispatch、每一次 replan 都省下这笔钱。

所以路由从第一章就存在：L0 定入口，L1 选 1–2 个域，L2 在域内召回 top-12，L3 给子 Agent 召回工具。四层里只有 L1 可能调一次小模型，其余都是规则加检索。

## 2. 三层对象，各有各的唯一来源

| 事实 | 唯一来源 | 为什么放这 |
|---|---|---|
| 实现存在、入参 schema、kind、风险等级 | 代码里的 `CODE_CAPABILITIES` | 保证实现真存在，schema 无法伪造 |
| 描述、触发例句、tags、域、状态、owner、评测集 | `app:capability_registry` 配置单元 | 可运营调整，可发布、可回滚 |
| 模型、prompt、工具白名单、限额 | `agent:<id>` 配置单元（M4 的 35 份） | 已有机制，不动 |

三份东西同名不同责：注册表回答"它是什么、何时用"，域包回答"这个域有哪些、阈值多少"，运行配置回答"跑起来用哪个模型、哪些工具"。改描述只动注册表，改话术只动配置单元，两者互不触发。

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
| 模型 | `display_name`、`description`、`dispatch_hint`、`trigger_examples` | 主 Agent 的 dispatch 投影 |
| 路由 | `domain_ids`、`tags`、`entry_types`、`attachment_kinds`、`priority`、`status` | L0 硬过滤与 L2 打分 |
| 权限 | `requires_write`、`risk_level`、`input_schema` | M6 的四层闸、PlanValidator、ToolGateway |
| 治理 | `config_unit`、`version`、`owner`、`eval_set_ref` | 发布、审计、评测 |

`description` 面向模型，一句话讲"做什么、输入什么、输出什么"；`dispatch_hint` 是路由用的短句，要互斥、要带用户的说法；`trigger_examples` 是 3–8 条典型表达，召回与评测两头都用。两个字段别写成一回事——`trigger_examples` 写得像用户，`description` 写得像接口。

`entry_types` 决定这个能力出现在哪个产品面。C 端的 `c.after_sale.view` 写 `["c_service"]`，商家端的 `b.after_sale.view` 写 `["b_workbench"]`，两条能力、两个域、两份评测集。M3 说过的"同名不同权拆两条能力"，在目录里的落点就是 `entry_types` 不同。

## 4. DomainPack：一个域的清单和阈值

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
  "routing": {"top_k": 12, "min_score": 0.2, "max_domains": 2},
  "allowed_tenants": ["*"],
  "version": "v2"
}
```

域包管四件事：域内有哪些能力、优先级多少、路由阈值多大、这个域给模型补一句什么。`prompt_additions` 的合并顺序是全局 system、平台与租户规则、域包规则，后一层不能放宽前一层的红线。`allowed_tenants` 是灰度用的，先给 `t_pilot` 看，再放 `*`。

一个能力可以挂多个 `domain_ids`，比如 `c.promo.price_protect` 同时挂 `c.promo` 与 `c.after_sale`。域包只放 `capability_id` 与优先级，能力本体只在注册表里存一份；同一能力被两个域命中时，取最高分、记主域、只注入一次。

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

十八行加起来 120，和 M1 的预设一致：C 端 10 域 60 个，商家端 6 域 45 个，平台端 2 域 15 个。一个域平均 6.7 个能力——这个数比 `top_k=12` 还小，是故意的：单域请求的候选池本来就装不满 12 个，跨两个域才会接近上限。

域数只有 18，L1 的路由提示词只要放"域 id 加一句话描述"18 行，约 600–900 token。这条提示词是所有域共享的，不进用户的上下文预算——它只在 L1 那一次小模型调用里出现。

## 6. 四层：L0 硬过滤、L1 选域、L2 召回、L3 召回工具

```mermaid
flowchart TB
  Q["一次请求<br/>输入 · 主体 · 入口 · 附件"] --> L0["L0 入口预路由 · 确定性<br/>task_type / 租户订阅 / 角色 / 附件 kind"]
  L0 -->|"命中 fixed_flows[task_type]"| FF["固定 Flow，不进域路由"]
  L0 --> L1["L1 域路由<br/>18 个域选 1–2 个"]
  L1 --> L2["L2 能力召回<br/>域内候选 → top-12"]
  L2 --> CAT["模型可见目录 · ≤12 条"]
  CAT --> MA["主 Agent dispatch / plan"]
  MA --> L3["L3 工具召回<br/>子 Agent 的工具 ≤8–12"]
  L3 --> TG["ToolGateway"]
```

| 层 | 输入 | 做什么 | 输出 | 耗时 | 调模型吗 |
|---|---|---|---|---|---|
| L0 | `task_type`、`entry_type`、租户订阅、角色、附件 `kind` | 硬过滤，命中固定流程就短路 | 候选域池（≤18） | <1 毫秒 | 否 |
| L1 | 用户输入、附件概要、域清单 | 规则优先，退回一次轻量分类 | 1–2 个 `domain_id` | 规则 <1 毫秒；模型 60–120 毫秒 | 可能 1 次小模型 |
| L2 | 域内候选池、用户输入 | 硬过滤、词法、向量融合、保底 | ≤12 个候选带分数 | 10–30 毫秒 | 通常否 |
| L3 | 子 Agent 的 goal 与入参、工具元数据 | 同一套召回逻辑 | ≤8–12 个工具 | 5–15 毫秒 | 否 |

M2 的 800ms 预算里，"路由加模型首字"共 380ms。路由这一段的目标是 p95 ≤80ms，规则命中的路径 ≤5ms；L1 只有在规则没命中时才调一次小模型，它也算在 80ms 里。

## 7. 路由伪代码

```python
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

    # L1：规则先来；18 个域，规则命中不了才调小模型
    domains = rule_domains(run_ctx, pool) \
              or await domain_router(run_ctx.input, pool, k=ctx.max_domains)

    # L2：域内召回，硬过滤 → 打分 → 阈值 → top_k → 保底
    cand = []
    for d in domains:
        pack = packs[d]
        sub = [m for m in pool if d in m.domain_ids]
        cand += recall(run_ctx.input, sub, top_k=pack.routing.top_k,
                       min_score=pack.routing.min_score)
    cand = must_include(run_ctx, cand) + top_sorted(cand, k=ctx.top_k)[:ctx.top_k]
    return RouterDecision(domains=domains, candidates=dedupe(cand))
```

`must_include` 有三类保底：用户显式说了能力名，附件 `kind` 唯一对应一个视觉能力，以及安全拒答或转人工的兜底能力。保底的能力先占位，剩下的名额才给分数排序。保底最多占 2 个名额，否则它会把 top-12 填满，等于又回到全量。

## 8. 三个集合分清楚，否则会出一个很难查的 bug

| 集合 | 内容 | 进 Prompt 吗 | 模型能在计划里选吗 |
|---|---|---|---|
| `model_selectable` | 本次召回 top-K 加保底 | 是 | 是，`PlanValidator` 按它校验 |
| `internal_flow_ids` | `forced_flow_id`、`fallback_flow_id`、`fixed_flows` | 否 | 否，由入口或降级路径确定性触发 |
| 全量白名单 | `flow:main_agent.orchestration.subagents` | 否 | 否，只是召回池与权限上限 |

三者最容易混的是中间那个。`fallback_flow` 得一直在运行时可解析的投影里（降级要用），又不能写进主 Agent 的 prompt 让它随意选；`PlanValidator` 用 `model_selectable` 做二次校验，模型幻觉出的、没被召回的能力会被拒；`fast_path` 的目标能力不在 `model_selectable` 里时，升级到 `complex_path`，不硬走。

有一点要说透：召回只缩小候选范围，不管安全边界。`ToolGateway` 的授权、`ToolGrant` 的读写字、HITL 确认、前置护栏一条都不动。召回错了，能造成的后果是被拒或者走澄清，不会变成越权。

## 9. 召回打分与阈值

分数是四项的加权和：词法匹配（`tags` / `display_name` / `dispatch_hint` 对 query 的 BM25）、向量相似度（query 对 `trigger_examples` 的余弦）、结构化加分（附件 `kind` 精确匹配、`task_type` 映射、用户点名），以及归一化后的 `priority`。一项典型配比是 0.45 词法、0.45 向量、0.10 优先级，结构化加分单独加 0.3。

`min_score` 是 0.2：低于它的不进候选，哪怕候选数还没到 12。宁可召回少于 12 个，也少见一批不相关的能力。数量不够时按 `priority` 补，仍然不够就接受空位——空位比噪声安全。

阈值不是拍出来就定的。它靠下面的评测集校准：召回率要过线，误召回率也要压在 30% 以内。改阈值要重新跑一遍评测，改完不能只看召回率，还要看 dispatch 准确率和 token 用量。

## 10. 没召回怎么办：四条路，外加一个回退开关

| 情况 | 动作 | 不做的事 |
|---|---|---|
| 候选为空 | 走 `clarify`，或者 `direct_answer` | 不把全量目录兜底塞回 prompt |
| 召回数 1–2 个、语义模糊 | 加一个默认域包的 top-K | 不扩成 3–4 个域 |
| 执行中才发现要另一个域 | 带 observations 重调一次路由，最多扩 1 次 | 不让子 Agent 自己去找能力 |
| 域路由置信度低于阈值 | 取两个域做并集，域总数仍 ≤ `max_domains` | 不直接取全量域 |
| 要把路由整个关掉 | `routing.enabled=false`，行为退回全量白名单 | 不做一半开一半关 |

`routing.enabled=false` 是回退开关：上了新路由出了事，改一个字段、发一次配置单元就回去了，行为回到改动前。这个开关的代价是 120 个能力又全进 prompt 了，所以它只当救急用。

## 11. 路由评测：540 条用例，四种规模

评测集 `eval_routing` 共 540 条，一条用例五个字段：`input`、`attachments`（`kind` 列表）、`expected_domains`、`expected_capabilities`、`catalog_scale`。其中单域 360 条，跨域 120 条，无关或该澄清的 60 条。

| 指标 | 目标 | 怎么算 |
|---|---|---|
| 域路由准确率 | ≥95% | 预测域集合与期望的交并比 |
| 召回率 Recall@12 | ≥98% | 期望能力里进了 top-12 的比例 |
| dispatch 准确率 | ≥92% | dispatch 选中的能力与期望一致 |
| 非法计划率 | ≤0.5% | 计划里出现未召回能力的 run 占比 |
| 路由耗时 | p95 ≤80ms，规则路径 ≤5ms | 从收到请求到返回 `RouterDecision` |

同一次评测跑四个目录规模：20、50、100、500。观察的规律是"规模一上去，召回率下降、TTFT（Time To First Token，首 token 延迟）变差"。下降超过 3–5 个百分点，就算是触到边界，需要改阈值、改召回，或者进到下一个形态。

在线看两个日志：`agent.capability_routed` 带 `domain_ids`、`catalog_size`、`candidate_count`、`strategy`、`latency_ms`；`agent.plan.validation_failed` 看非法能力生成率。告警线：召回兜底率突增、clarify 率突增、路由 p95 超过 100ms。日志只记能力 id 与计数，不记用户输入。

## 12. 失败模式

| 现象 | 根因 | 修法 |
|---|---|---|
| 新能力上了白名单，却永远选不到 | 只改了白名单，注册表与域包里没加 | 三处同改：注册表、域包、白名单 |
| 该用的能力没被召回 | 缺 `trigger_examples`、阈值过高、跨域漏选 | 补例句与 tags；提高 top_k；跨域走并集 |
| 召回失败后有人把全量目录塞回去 | "兜底"写成了全量注入 | 只允许 clarify、默认域包 top-K、扩域一次 |
| "退款"被路由到 `c.order` | 域规则和例句没分开写 | 在 `c.after_sale` 例句里补"退款到哪了"；规则优先 |
| 一个能力在两个域重复注入 | 没去重，两个域包都写了 | canonical 去重，取最高分，记主域 |
| 租户没订阅的能力被召回出来 | L0 没过滤，L2 才想起来权重 | 先过滤再召回，不许把未授权能力描述注入 prompt |
| 召回 12 条里一半不相关 | `min_score` 太低 | 阈值调到评测校准点，少召回优于多召回 |
| top-12 被保底占满 | `must_include` 没有上限 | 保底最多 2 个名额 |
| 元数据与代码不一致 | 改了代码没改注册表，或者反过来 | 启动时三方校验，失败标 `excluded` 并告警 |
| 例句里出现真实用户对话 | 复制了几条真实会话 | 例句只收构造过的；不写用户数据 |
| `fallback_flow` 在 prompt 里被模型选了 | 把内部流程当成了候选 | 三个集合分开；`PlanValidator` 只认 `model_selectable` |
| 路由延迟超了预算 | L1 每次都被调用 | 规则命中短路；域只有一个时跳过 L1 |

## 13. 否决与推翻条件

否掉的做法：全量目录注入（120 个就吃 1.2–1.8 万 token，500 个直接爆掉）；一开始就上向量库与持久化索引（120 个能力，进程内快照够用，等 500 再上）；一开始就上域协调 Agent（120 个还用不到第二层）；让 L1 直接选能力（120 条里错选率高，先选域把池子缩到 7 个再选）；让召回失败降级成全量目录（把刚省下的 token 还回去）；把召回结果当权限（召回错了顶多被拒，不能变成安全边界）；每请求查一次注册表（run 开始冻结快照，请求路径只读内存）。

推翻条件：

1. 能力超过 500，或单域超过 50 条，再评审 Domain Coordinator，受控两级委派。
2. Recall@12 跌破 95% 且加阈值不起作用，先扩 top_k 到 20，再考虑第二级。
3. 域数超过 40，L1 的提示词装不下，改成分层域组先选组再选域。
4. 路由 p95 超过 100ms，L1 改成纯规则，或者对 query 哈希做短缓存。
5. 注册表在 500–1000 条之后，把 `app:capability_registry` 搬到 `pgvector`，运行时 API 的只读快照形状不变。

## 14. 验收

1. 说出 CapabilityMeta 的四个字段组，各给谁看；`trigger_examples` 与 `description` 有什么差别。
2. 说出 `model_selectable`、`internal_flow_ids`、全量白名单三个集合的区别，各举一个用错它会产生什么后果。
3. 给定一句"我的退款到哪了"，写出 L0 到 L2 的每一步过滤，并说出它命中的能力 id。
4. 说出召回失败的四条路，哪一条被否掉了、为什么。
5. 说出评测集的一个字段、一个指标目标和一个告警线。

## 15. 复盘卡

```
我原来以为能力越多就要加一层 Supervisor。实际先把 120 个能力放进 18 个域包、
再召回 top-12 就够了，主 Agent 仍是唯一编排者。
我原来以为召回是给模型"多给点选项"。实际它是在缩：缩到 12 条，
越权与幻觉还要靠 PlanValidator 与 ToolGateway 二次拦。
```

## 16. 延伸

- **M4 控制面**：[M4](M4-control-plane-config-release.md) 讲 `app:capability_registry` 与 `app:domain_packs` 这份快照怎么发布与冻结。
- **M6 能力权限**：召回之前还有四层闸。
- **M11 主 Agent 三路分流**：dispatch 拿到 12 条候选之后怎么选。
- **M12 Plan IR**：`PlanValidator` 怎么用 `model_selectable` 校验。
- **M14 ToolGateway**：L3 工具召回之后的授权与限流。
- **M19 从 120 到 500+**：什么时候引入域协调器。
- **第 20 章 上下文**：[20](../part-06-harness/20-context-assembly.md) 讲上下文预算怎么切。

一句话收口：目录可以涨到 500，模型每一眼看到的仍然是 12 条候选、8 个工具、8 步计划——这三道闸不会随规模放宽。
