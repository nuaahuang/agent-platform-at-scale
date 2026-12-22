# M1 · 全景：三种主体、三个平面、一次请求

> Part VI-D 是这套书的第六个部分：不读别人的实现，从自己的约束出发，写一版商城 Agent 平台的方案。
>
> 全组 19 章，规模按一组数来定：**3 类主体、18 个域包、120 个能力、33 个 Agent 配置单元**。这一章先把坐标钉住，后面每章都从这张图往下走。

---

## 1. 结论：先记住四个数

| 数 | 值 | 它回答的问题 |
|---|---|---|
| 主体 | 3 | 谁在说话：C 端买家、商家员工、平台运营 |
| 域包 | 18 | 能力怎么分组：C 端 10、商家端 6、平台端 2 |
| 能力 | 120 | 选完域，一次请求看到其中 4–18 个 |
| Agent 配置单元 | 33 | 3 个主 Agent + 24 个子 Agent + 6 个平台级 Agent |

这四个数后面每一章都要用。33 个 Agent 不是 33 个进程、33 个模型、33 张卡——它是 33 行配置：每行有 prompt、模型、工具白名单、预算、评测集，由同一个运行时装载。一个域子 Agent 的"执行"，是主 Agent 的一次调用：传进去 `SubAgentRequest`，出来 `SubAgentResult`。

这条边界决定了扩容方式：加一个域包，加的是配置和评测集，不是一个服务。

## 2. 三个平面：谁决定、谁执行、谁记住

| 平面 | 管什么 | 什么时候被读 | 写在哪 |
|---|---|---|---|
| 控制面 | 配置、发布、能力目录、授权策略、模型注册表、评测门禁 | run 开始那一刻读一次，然后冻结 | 配置库、发布表 |
| 运行面 | RunManager、主 Agent、子 Agent、ToolGateway、护栏、记忆读写 | 每个事件、每一步 | 事件日志、run 状态 |
| 数据面 | run / event / confirmation / memory_job 四张表、记忆快照、对象存储 | 被运行面读写 | 自有存储 |

```mermaid
flowchart LR
  CP["控制面<br/>配置 · 发布 · 能力目录 · 授权策略"] -->|"run 开始读一次 release 快照"| RT["运行面<br/>RunManager · 主/子 Agent · ToolGateway"]
  RT -->|"事件 · 状态"| DP["数据面<br/>run / event / confirmation / memory"]
  DP -. "下一轮读回" .-> RT
```

这三个平面不是网络分层，是责任分层。三条边界：

1. 一条 run 在 `create_run` 时冻结 `config_refs`（配置单元版本、能力目录版本、授权快照）；此后的发布不影响在途 run。
2. 运行面是唯一能写 run 状态的地方；控制面改配置，产生的是一个新 release，不改某条 run。
3. 回滚是把 release 指回旧版本，不去改在途 run 的字段。

越界的代价很具体。运行中回查配置，一次发布会让在途 run 一半用旧 prompt、一半用新 prompt，同一个问题的答案对不上；模型直连数据库，权限校验没地方放，也没法在日志里还原它当时看到了什么。

## 3. 三种主体：tenant 是商家，不是用户

| 主体 | 从哪来 | 身份三件套 | 典型的第一句话 | 主 Agent 配置 |
|---|---|---|---|---|
| C 端买家 | App / Web / H5 客服 | `user_id` + 订单号 | 我的订单到哪了 | `flow:main_agent:c` |
| 商家员工 | 商家工作台（客服 / 运营） | `tenant_id` + `staff_id` + `role` | 帮我处理这批售后 | `flow:main_agent:b` |
| 平台运营 | 运营后台 | `operator_id` + 权限点 | 这条投诉怎么判 | `flow:main_agent:ops` |

算账本时，tenant 是商家。买家的 `user_id` 不挂在某个商家名下，但他发起的每一条订单挂在商家名下，所以一次请求的 subject 是 `(user_id, order_id)`，不是单独的 `user_id`。商家员工和买家看的是同一份能力目录，可见集不同：同一个退款动作，C 端看到的是提交申请，商家端看到的是审核通过或驳回。

隔离落在三处：

- 查询强制带 `tenant_id`，数据库行级安全（RLS，Row Level Security）兜底；
- subject 归属在进入 ToolGateway 之前校验；
- 写操作的确认记录里记归属，`/resume` 时再校验一次，跨人确认直接 403。

```json
{
  "tenant_id": "m_1024",
  "principal": {"type": "user", "user_id": "u_88"},
  "subject": {"type": "af_order", "id": "O-20261222-8812"},
  "input": {"text": "我的退款到哪了？"},
  "idempotency_key": "u_88:turn_7"
}
```

上面是 `/v1/runs` 的最小信封。它带了三件事：主体有 `principal.type`，subject 有归属，幂等键由客户端给。后面的 M2 展开它的全部字段。

## 4. 33 个 Agent 配置单元：3 + 24 + 6

| 类别 | 数量 | 名字示例 | 负责 | 不做 |
|---|---|---|---|---|
| 主 Agent | 3 | `flow:main_agent:c` / `:b` / `:ops` | 分流、出计划、汇总 | 不直调业务工具 |
| 域子 Agent | 18 | `agent:c.after_sale` | 本域内理解与回答 | 不跨域 |
| 审核子 Agent | 6 | `agent:c.after_sale.review` | 对涉钱、涉权结果独立复核 | 不出最终答复 |
| 平台级 Agent | 6 | `guard`、`route`、`memory_extract`、`session_summary`、`member_summary`、`eval_judge` | 横切整条链路 | 不属于任何域 |

24 个子 Agent = 18 个域各 1 个主理，加上 6 个涉钱涉权域各 1 个独立审核：`c.order`、`c.after_sale`、`b.order`、`b.after_sale`、`b.catalog`、`p.risk`。审核子 Agent 不信任主理的结论，自己读一遍输入再给通过或不通过。

一个能力要不要拆成子 Agent，看四条：领域隔离、独立权限、独立演进、独立评测。四条全中的（比如退换退款有自己的判断、有自己的权限点、自己的 prompt 版本和评测集）才拆；只中一两条的写成工具或固定流程。按这个门槛量，120 个能力里只有 24 个够格成为子 Agent，其余是工具。

| 主体 | 域包（括号里是能力数） | 能力合计 | 子 Agent |
|---|---|---|---|
| C 端 | `c.pre_sale` 8 · `c.product` 7 · `c.order` 8 · `c.after_sale` 8 · `c.invoice` 4 · `c.promo` 6 · `c.member` 5 · `c.payment` 5 · `c.complaint` 4 · `c.service` 5 | 60 | 12 |
| 商家端 | `b.reception` 9 · `b.order` 9 · `b.after_sale` 9 · `b.catalog` 8 · `b.marketing` 6 · `b.analytics` 4 | 45 | 9 |
| 平台端 | `p.policy` 9 · `p.risk` 6 | 15 | 3 |

## 5. 一次请求：七个节点，三个出口

```mermaid
flowchart TB
  A["POST /v1/runs<br/>BFF 鉴权 · 脱敏"] --> B["前置护栏<br/>规则 → guard 模型"]
  B --> C["RunManager<br/>建 run · 租约 · 事件"]
  C --> D{"主 Agent 分流"}
  D -->|direct_answer| E["直接流式回答"]
  D -->|fast_path| F["单步：子 Agent / Flow"]
  D -->|complex_path| G["Plan IR → 执行循环"]
  F --> H["子 Agent<br/>24 个域与审核 Agent"]
  G --> H
  H --> I["ToolGateway<br/>授权 · 幂等 · 限流"]
  I --> J["写操作 → confirmation.required"]
  J -->|"/resume"| G
  E --> K["run.completed"]
  G --> K
  F --> K
  K --> L["终态钩子<br/>memory_job 入队"]
  L --> M["Worker：事实抽取 + 会话摘要"]
  M -. "下一轮读" .-> C
```

买家在 App 里问「我的退款到哪了」。这句话依次经过七个节点：

1. **接入**。BFF 验签、脱敏后 `POST /v1/runs`，带 `Idempotency-Key`。返回 `run_id`，随后是一条 SSE（Server-Sent Events，服务器推送事件）流。
2. **前置护栏**。确定性规则的 P95 ≤50ms，guard 模型超时 150ms，前置整体 P95 ≤200ms。被拦下就 `run.failed`，带上命中规则。
3. **RunManager**。`create_run` 写 `status=queued`，冻结 `config_refs`；`claim_run` 领租约，fencing token 加一。此后这个 run 只归这个 worker。客户端断开不取消 run。
4. **L1 域路由，然后主 Agent 分流**。`agent:route_classifier` 读 18 个域的目录（域名、一句话、120 个能力名），选 1–2 个域，预算 200ms；选完整域注入 4–18 条能力。接着 `direct_answer` 直接流式回答；`fast_path` 是单步子 Agent；`complex_path` 先出 Plan 再循环。分流那一次调用的超时是 800ms，超时先发一个 ACK 兜底首字。
5. **执行**。complex_path 的每一步是一个 PlanItem：读项可并行（同批 ≤4），写项同批最多 1 个。子 Agent 走统一的 `SubAgentRequest → SubAgentResult`。
6. **ToolGateway**。每次调用校验授权、限流、幂等键。`MUTATION_CRITICAL` 的写只 `prepare_write`，写一条 `confirmation.required`，run 置为 `waiting_confirmation`，等 `/resume` 才 commit。
7. **收尾**。汇总后 `run.completed`；终态钩子往 `memory_job` 入队，Worker 异步做事实抽取与会话摘要。下一轮只读已提交的快照。

每一步都有硬上限，超了由运行时收口，不等模型自己收敛：

| 上限 | 默认 | 卡在哪 |
|---|---|---|
| `max_steps` | 12 | 子 Agent 的 ReAct 循环 |
| `max_replans` | 3 | 一次 run 的重规划次数 |
| `max_plan_items` | 8 | complex_path 的计划项，常态 3–5 |
| `max_parallel_items` | 4 | 同批并行的 ready 项 |
| `max_tool_calls_total` | 20 | 一次 run 的调用总数 |
| `max_tool_calls_per_subagent` | 8 | 单个子 Agent |
| `task_timeout_ms` | 120000 | 整个任务 |

一个有 40 步还没结束的 run，一定在某个上限上被掐掉了。

## 6. 七条原则

| 原则 | 一句话 | 落在哪个组件 | 违反了会怎样 |
|---|---|---|---|
| LLM as Policy, Runtime as Engine | 模型只出结构化建议，状态机在代码里 | 状态机、预算、权限、确认、恢复 | 让模型决定要不要重试，预算就收不住 |
| 能力平铺、中心调度 | 主 Agent 只编排，不直调业务 | `SubAgentRequest` / `Result` | 主 Agent 直接 invoke 退款接口，权限没地方校验 |
| 在线读、后台写 | 在线只读已提交的快照，写记忆异步 | 终态钩子 → `memory_job` | 在请求里等摘要生成，首字延迟翻倍 |
| 状态可恢复 | 状态落库，事件按 seq 回放 | `run.state`、checkpoint | 状态只在内存，进程一挂这场会话就没了 |
| 并发与幂等 | run 级 lease + fencing，工具四层幂等键 | `claim_run`、ToolGateway | 两个 worker 同时跑一个 run，用户收到两次退款 |
| 安全红线 | PII 脱敏，不入日志，失败 fail-closed | BFF、日志、护栏 | 手机号进了 trace，日志被人导出 |
| 可观测 | `request_id` / `trace_id` / `run_id` 贯穿 | 事件字典 | 出问题找不到是哪一步 |

## 7. 账本：沿用全书四个数

这一组不另造规模：1.5 亿轮/日、峰值 7,000 QPS、2,512 张卡、0.517 分/轮。33 个配置单元是设计数，不是容量数——它们跑在同一组无状态 worker 上，容量由推理层的卡和调度决定（第 13 章）。

和账本有关的一次换算：120 个能力的目录按每条 100–150 token 算，全量注入是 1.2–1.8 万 token；L1 选完域，只把所选域的能力全部送进 prompt，单域平均 6.7 条、约 700–1,000 token，两个域最坏 18 条、1,800–2,700 token。差的这十倍，就是 L1 域路由存在的理由——选完域就整域注入，不再做二级排序：

| 层 | 输入 | 输出 | 谁做 |
|---|---|---|---|
| L0 入口预路由 | 主体、入口、附件、租户 | 主 Agent 配置 + 可用域包 | 确定性规则 |
| L1 域路由 | 用户输入 + 18 域目录（120 个能力名） | 18 个域里选 1–2 个 | LLM（`agent:route_classifier`），200ms |
| 整域注入 | 所选域的 `capabilities` | 可见能力 = 所选域全集，4–18 条 | 确定性，不排序 |
| 工具注入 | 子 Agent 的 `tools` 白名单 | 可见工具 ≤8–12 | 白名单直接投影 |

L0 还要顺手按权限裁掉整块域包：一个没开通退换退款的商家，`c.after_sale` 在目录这一层就被删掉，模型看不见它。

## 8. 章节地图：四组，19 章

| 组 | 章 | 读完能回答 |
|---|---|---|
| 坐标 | M1–M2 | 三种主体、三个平面、请求怎么进来 |
| 控制面 | M3–M6 | 谁配、配什么、谁能用：多端、发布、目录、权限 |
| 运行面 | M7–M15 | 一次 run 怎么跑完，崩了谁接，写操作怎么确认 |
| 数据与上线 | M16–M19 | 记忆怎么读写，怎么观测，怎么扩到 500+ |

看权限，直接读 M3、M5、M6 三章；要看一次 run 的完整来路，按 M7 → M8 → M11 → M12 → M13 → M14 → M15 的顺序读。

## 9. 失败模式

| 现象 | 根因 | 在哪一章 |
|---|---|---|
| 买家看到了别人的订单 | subject 归属只在目录层校验，ToolGateway 没再查 | M6、M14 |
| 改了租户权限，在途 run 立刻 403 | 权限没随 run 冻结，每次调用现查 | M6 |
| 商家员工能用改价 | 目录按租户裁剪，没按角色裁剪 | M6 |
| 子 Agent 调了没授权的工具 | 只靠目录裁剪，ToolGateway 不验证 | M14 |
| 恢复了两次退款 | 幂等键没进四层键 | M14 |
| 一个 run 跑到 40 步 | `max_steps` / `max_tool_calls` 没设 | M8、M12 |
| 记忆读回已删除的偏好 | 删除只管当前快照，旧版本复活 | M16 |
| 主 Agent 选了未开通的能力 | 目录没按 `tenant_capability` 裁剪 | M6 |
| 发布后一半 run 用新 prompt | run 开始时没冻结 release | M4 |

## 10. 否决与推翻条件

这份方案明确否掉四个选项：

- **每个 Agent 一个独立服务**。33 个配置单元跑在同一个运行时，加一个域包只加一行配置。否掉的理由是运维成本：33 个服务的发布、扩缩、监控、值班是另一本书的量。
- **多层 Supervisor / Swarm**。主 Agent 是唯一编排者。120 个能力这个量级用不上第二级；到 500–1000 个能力或单域超过 50 条时，再评估 Domain Coordinator。
- **全量注入 120 个能力**。1.2–1.8 万 token 的目录，一次请求撑不住，改用 L0–L3 路由。
- **在线写记忆**。摘要要走模型，延迟不可控；改为终态入队、Worker 异步，在线只读快照。

推翻条件：

1. 能力数到 500–1000，或单域超过 50 条：引入 Domain Coordinator。
2. 主体只有一类（例如只做 C 端）：去掉 M3 的主体矩阵，权限从四层退化成两层。
3. 没有涉钱写操作：M15 的 HITL 可以省，但 ToolGateway 的授权和幂等不能省。
4. 全程无多轮：记忆与续看可以砍。

## 11. 验收

读完 M1，应该能回答五个问题，答不上来就回对应的章：

1. 三个平面各写哪张表？哪个平面在 run 开始后还会被读？
2. 33 个配置单元怎么分？24 = 18 + 6 的 6 是哪些域？
3. 一次买家请求从 POST 到 `memory_job`，经过哪七个节点？
4. L0–L3 每层的输入、输出是什么？
5. 权限四层闸，每层由谁配，没通过时怎么表现？

一个自测：在纸上画 §2 的三平面图和 §5 的请求图。两张图对得上，这一章就懂了。

## 12. 复盘卡

```
我原来以为 33 个 Agent 是 33 个服务；实际是一个运行时里的 33 行配置：
3 个主 Agent（每个主体一个）、18 个域子 Agent、6 个审核子 Agent、6 个平台级 Agent。
差在：拆 Agent 的门槛是领域隔离、独立权限、独立演进、独立评测四条，不是「这个功能有点复杂」。
```

一句话：先把 33 个配置单元摆到三个平面两张图上，再谈它们各自怎么跑。

## 13. 延伸

- **M2 接入契约**：`/v1/runs`、上下文信封、SSE 续看、错误码。
- **M3 三类主体与多端**：身份怎么传，租户隔离在哪一层。
- **M5 域包与能力目录**：18 个域包怎么长出 120 个能力，L1 怎么选域、为什么整域注入不排序。
- **M6 能力权限：四层闸**：谁能用哪个能力。
- 机制在 [第 18 章](../part-06-harness/18-runtime-overview.md) 与 [S1 两个实现](../part-06-harness/S1-two-truths.md) 里，这套方案只引用结论。
