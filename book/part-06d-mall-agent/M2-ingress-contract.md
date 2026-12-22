# M2 · 接入契约：/v1/runs 与事件流

> M1 把三个平面和 33 个配置单元钉住了。这一章只讲平面之间那一条线：BFF 怎么把一次请求交给运行时，运行时怎么把结果送回。
>
> 读完应该能自己写一份给前端的接口文档：五个业务端点、一个信封、十四个事件、十六个错误码，不靠口头约定。

## 1. 结论：一个写入口，一条事件流

| 方法 | 路径 | 鉴权 | 返回 | 用途 |
|---|---|---|---|---|
| GET | `/health/live` | 无 | 200 | 进程存活，不依赖 PG、Redis、模型 |
| GET | `/health/ready` | 无 | 200 / 503 | 可接流量；draining 或未就绪时 503 |
| POST | `/internal/drain` | 仅内网 | 202 | 摘流，停止接新流量 |
| POST | `/v1/runs` | 内部 JWS | 200 + `text/event-stream`，带 `X-Run-Id` | 建 run，从 seq=1 开始推 |
| GET | `/v1/runs/{run_id}/stream` | 内部 JWS | SSE | 续看：`Last-Event-ID` 之后的事件 |
| POST | `/v1/runs/{run_id}/resume` | 内部 JWS | SSE | HITL（Human-in-the-Loop，人在回路）确认后继续跑 |
| POST | `/v1/runs/{run_id}/cancel` | 内部 JWS | 202 | 协作取消 |
| POST | `/internal/hitl/callback` | HMAC 签名 | 200 | 外部完成型确认的业务回调，不暴露公网 |

三条约定贯穿全章：

1. **run 是唯一的执行单位**。除了 `/v1/runs` 建 run，其他端点都围绕一个已经存在的 `run_id`；重连走 GET stream，不走 POST。
2. **事件流就是带游标的日志**。seq 从 1 连续递增，断线从游标补，执行器不动。
3. **身份只认签名**。body 里没有 `user_id`、`tenant_id`，全部来自 `X-Internal-Context` 的 claim；前端改不出一个有权的人。

## 2. 鉴权：BFF 签的是一份授权

两种模式。`AUTH_MODE=bff_jws` 是默认，BFF 校验外部用户 JWT 后签发内部 JWS，走 `X-Internal-Context`。`AUTH_MODE=dev` 只允许 `ENV=dev`，非 dev 环境配成 dev 会在启动时校验失败，fail-closed。

| 请求头 | 谁填 | 说明 |
|---|---|---|
| `X-Internal-Context` | BFF | HS256 JWS，签过名的 RequestContext |
| `X-Internal-Kid` | BFF | 密钥版本；缺省取 token 头的 kid，再缺省取 `BFF_CONTEXT_KID` |
| `X-Request-Id` | BFF | 可选；带了就要与 claim 里的 `request_id` 一致 |
| `traceparent` | 网关 | W3C Trace Context（追踪上下文），串整条链路 |
| `Idempotency-Key` | 客户端 | 同 key 重复提交，返回同一个 run |
| `Last-Event-ID` | 客户端 | 只在 GET stream 上用，续看的游标 |

验签有七个检查项，任何一项不过都是 401 或 403，先看成败再看业务：

| 检查项 | 规则 | 不过返回 |
|---|---|---|
| 算法 | 只接受 HS256；`none` 和其他一律拒 | 401 |
| 有效期 | `exp` 已过期，或 `iat` 在未来 | 401 |
| 时钟偏差 | ±60s，可配 `BFF_CONTEXT_CLOCK_SKEW_SECONDS` | — |
| iss / aud | 白名单，默认 `bff` 与 `mall-runtime` | 403 |
| TTL 上限 | `exp − iat ≤ 300s`（`BFF_CONTEXT_MAX_TTL_SECONDS`） | 401 |
| jti | 进程内防重放 | 401 |
| body_sha256 | 带了就要等于原始请求体的 SHA-256 小写 hex | 403 |

失败原因只写服务端日志，不回给客户端：签名错、过期、重放，对外都是 `UNAUTHORIZED`。密钥轮换靠 `BFF_CONTEXT_SIGNING_KEYS`（`kid → secret` 的 JSON），与主密钥合并查找。

密钥轮换不影响在途请求：验签先按 token 头的 `kid` 找密钥，找不到再回退到 `BFF_CONTEXT_KID` 对应的当前密钥。两套密钥可以同时生效一段时间，老 token 到期后自然只剩新密钥。

claim 是这张契约里信息密度最高的部分，每个字段都要能说清"谁签发、缺了会怎样"：

| claim | 必填 | 取值 | 说明 |
|---|---|---|---|
| iss / aud / iat / exp / jti | 是 | — | 上面七项验的对象 |
| request_id | 是 | — | 一次请求的 id，与 `X-Request-Id` 一致 |
| app_id | 是 | `mall-app` / `merchant-workbench` / `ops-console` | 应用 |
| tenant_id | 是 | — | 商家租户；平台侧入口填平台租户 |
| principal_type | 是 | `user` / `staff` / `operator` | 商城新增，三种主体靠它分 |
| account_id | 是 | — | 账号 id |
| user_id | user 必填 | 买家 id | 只能看自己的对象 |
| staff_id / role | staff 必填 | 员工 id、角色 | 角色决定能改什么 |
| operator_id / permissions | operator 填 | 运营 id、权限点 | 跨租户只读为主 |
| subject_id | 是 | 活动业务对象 id，可为空 | 售前无订单时为空 |
| entry_type | 是 | `c_service` / `b_workbench` / `ops_console` | 决定 L0 选哪套主 Agent |
| conversation_id | 否 | — | 多轮会话 id |
| locale | 否 | 默认 `zh-CN` | |
| subject_units | 否 | 数组 | 授权业务对象集合，缺省按单元素构造 |
| body_sha256 | 否 | 64 hex | 请求体摘要 |
| client_capabilities | 否 | 字典 | 客户端能力声明 |

三个字段最容易混：`principal_type` 说的是谁在说话，`entry_type` 说的是从哪个入口进来，`app_id` 说的是哪个客户端。同一个商家员工从工作台进来 `entry_type` 是 `b_workbench`，从运营台进来就是 `ops_console`，路由到的主 Agent 跟着变。

三种主体填同一张 claim 表，差别只在三个字段，其余字段同形：

| 主体 | principal_type | tenant_id | 必带身份 | entry_type |
|---|---|---|---|---|
| C 端买家 | `user` | 店铺入口取商家租户，平台客服入口取平台租户 | `user_id` | `c_service` |
| 商家员工 | `staff` | 该商家 | `staff_id` + `role` | `b_workbench` |
| 平台运营 | `operator` | 平台租户 | `operator_id` + `permissions` | `ops_console` |

每张表都要能反查：拿到一个 claim，应该能说出它是被哪个 BFF 签发的、用的哪把密钥、过期后客户端是跳登录还是重新要上下文。

`tenant_id` 的填法值得单独说：买家从店铺客服进来，tenant 是那家店；从平台客服进来，tenant 是平台。订单归属的商家记在业务对象上（`merchant_id`），ToolGateway 校验时同时看 `user_id` 和 `merchant_id`，只看其中一个都不够。

`subject_units` 是这个契约的授权边界。它长这样：

```json
[
  {"subject_id": "O-20261222-8812", "subject_type": "order", "relation": "self",
   "active": true, "authorized": true},
  {"subject_id": "AS-77104", "subject_type": "after_sale", "relation": "self",
   "active": false, "authorized": true}
]
```

四条规则：

- BFF 只下发当前账号看得到的对象，运行时强制 `subject_id ∈ subject_units`，越界返回 `FORBIDDEN` 或 `SUBJECT_AMBIGUOUS`。
- 指代解析归主 Agent：用户说"那个退款"时在集合内选一个，选不出来就澄清，不许凭空补。
- `relation`、收件人姓名这类字段只是展示元数据，不写日志、不当授权依据。
- `subject_id` 由业务系统签发，唯一、稳定、不复用；Agent 不生成、不推断、不改写。

为什么这层校验放在 claim 而不是运行时现查？一次 run 会跨多个工具调用和多次模型调用，现查会让同一次执行在中途换授权；冻结一份快照，整条链路看到的权限才是同一份。

## 3. 请求信封：body 里没有身份字段

`POST /v1/runs` 的 body 只有这些字段：

| 字段 | 必填 | 约束 | 说明 |
|---|---|---|---|
| `input` | 条件必填 | 0–8000 字符；无附件时非空 | 用户输入 |
| `trade_context` | 否 | 对象，单对象上下文 | 订单、物流、售后、会员摘要 |
| `trade_contexts` | 否 | 数组，按 `subject_id` 区分 | 多对象时的上下文 |
| `attachments` | 否 | 数组，数量与 kind 受 `app:multimodal` 限额 | 图片引用 |
| `task_type` | 否 | 白名单 | 固定 Flow 路由；不在白名单 → `INVALID_REQUEST` |
| `task_inputs` | 否 | 结构由 task_type 定 | 固定 Flow 的入参 |

`input` 的「条件必填」说的是：带了 `attachments` 时允许只有图没有字，其余情况 `input` 不能为空。空输入的空跑在入口就被 400 拦住，不占后面的算力。

`trade_context` 是随请求带上的交易快照，形状如下：

```json
{
  "subject_id": "O-20261222-8812",
  "subject_type": "order",
  "context_version": "v1",
  "scope": ["order", "logistics", "after_sale", "member"],
  "sections": {
    "order": {"status": "已签收", "items": 2, "paid": "128.00"},
    "logistics": {"last_node": "已签收", "updated_at": "2026-12-22T10:00:00+08:00"},
    "after_sale": {"status": "退款审核中"},
    "member": {"level": "V3", "coupons": 2}
  }
}
```

四条约定：

- 按请求传递、不落库；落库的是 run 的最小输入快照，见 M9。每个 `trade_contexts` 元素的 `subject_id` 都落在 `subject_units` 里且 `authorized=true`。
- 信封只做提示，不当判据：退款金额、库存、券门槛一律以 ToolGateway 调 OMS、库存、会员系统拿回来的值为准。BFF 组装信封时拿到的是三分钟前的快照，拿它算钱会出错。
- 每段带 `context_version`；结构变了就升版本，老版本客户端不炸。
- `attachments` 的 `image_url` 只收 https、≤2048 字符、无内嵌凭据、非私网字面量，拒 `data:` 和 Base64；不合规则 `INVALID_REQUEST`。

`task_type` 是白名单路由：只接受 `flow:main_agent.orchestration.fixed_flows` 里注册的固定流程，不接受任意 `flow_id`、图定义或提示词；传了但没注册，按 fail-closed 返回 `INVALID_REQUEST`。

响应头三件：每个响应带 `X-Request-Id` 与 `X-Trace-Id`，`/v1/runs` 额外带 `X-Run-Id`。`run_id` 由服务端生成，形如 `run_<16 位 hex>`，同时出现在响应头和 `run.started` 事件里。带 `Idempotency-Key` 时，同租户同 key 返回同一个 run，不重复执行；保留窗口与 run 的归档周期一致（M9）。

## 4. 事件流：十四个事件，一条 seq

SSE 的线上格式长这样，`id:` 就是 seq：

```text
id: 9
event: message.delta
data: {"text":"您的退款正在审核，"}

id: 10
event: tool.updated
data: {"step_id":"st_4","tool_name":"after_sale.get","status":"succeeded",
  "risk_level":"READ_ONLY","duration_ms":180,"summary":"查到售后单 AS-77104"}
```

| 事件 | 什么时候发 | 关键字段 |
|---|---|---|
| `run.started` | run 被接受后的第一件 | `run_id` / `entry_type` / `release_id` / `config_release_refs` |
| `status.updated` | 阶段变化 | `stage` / `message` |
| `plan.updated` | 计划新建或修订 | `plan_id` / `revision` / `items[]`（含 status、detail） |
| `step.started` | 一步开始 | `step_id` / `parent_step_id` / `kind` / `title` / `summary` |
| `step.completed` | 一步结束 | `step_id` / `status` / `summary` |
| `tool.updated` | 工具调用状态变化 | `step_id` / `tool_name` / `risk_level` / `status` / `duration_ms` / `summary` |
| `message.delta` | 文本增量 | `text` |
| `card.updated` | 结构化卡片 | `card_id` / `card_type` / `payload` |
| `confirmation.required` | 写操作待确认 | `confirmation_id` / `subject_id` / `goal_id` / `summary` / `expires_at` |
| `confirmation.resolved` | 确认结果 | `confirmation_id` / `status` / `summary` |
| `run.completed` | 正常结束或取消 | `run_id` / `status`（`completed` 或 `cancelled`） |
| `run.failed` | 失败或部分失败 | `run_id` / `error`（ErrorEvent） |
| `system.draining` | 实例要下线 | `message` / `reconnect_after_ms` |
| `heartbeat` | 默认每 15s | `ts`，不占 seq |

十四个事件里只有 `message.delta` 会高频出现，一轮回答几百条；其余事件数量级在几十条以内。前端按事件名字符串分派，不认未知事件，遇到不认识的记日志后忽略。

六条规则：

1. seq 从 1 开始，正整数，一次 run 内严格递增不跳号；SSE 的 `id:` 行就是 seq。
2. `heartbeat` 没有 id，不占 seq，不影响游标。
3. 事件只带用户可读摘要与引用：不带原始报文、完整 prompt、隐式思维链、密钥、模型原始输出。`tool.updated` 的 summary 是"查到售后单 AS-77104"这种一句话，不是工具的完整返回。
4. 带 `subject_id` 的事件，多对象场景下 `subject_id` 与 `goal_id` 两个都要带。
5. 文本与卡片分通道：`message.delta` 只放自然语言；结构化内容走 `card.updated`，`payload` ≤64KB、卡片数 ≤20，未闭合或校验不过不发半截 JSON。
6. 终态事件与 run 状态同事务写：`run.completed` 和 `run.failed` 落库成功才推得出去。

## 5. 断线、确认、取消：三件事别混

```mermaid
sequenceDiagram
  participant C as 客户端
  participant B as BFF
  participant R as 运行时
  C->>B: POST /v1/runs
  B->>R: 带 X-Internal-Context
  R-->>C: 200 SSE，X-Run-Id
  R-->>C: run.started（seq 1）
  R-->>C: message.delta（seq 9）
  Note over C: 断线
  C->>R: GET /v1/runs/run_x/stream，Last-Event-ID: 9
  R-->>C: seq 大于 9 的历史回放，再接实时
  R-->>C: confirmation.required（seq 14），流正常结束
  C->>R: POST /v1/runs/run_x/resume
  R-->>C: 新流，seq 15 起
  R-->>C: run.completed（seq 20）
```

同一个"流没了"，在契约里是四种不同的状态，客户端要按事件名分别处理：

| 场景 | 客户端发什么 | 服务端做什么 → 结果 |
|---|---|---|
| 断线重连 | `GET /v1/runs/{id}/stream`<br>`Last-Event-ID: 9` | 只回 seq>9 的事件并续推 → 执行器不动 |
| 等待确认 | 不发请求 | 写 `waiting_confirmation` → 流在 `confirmation.required` 后结束 |
| 确认或拒绝 | `POST /v1/runs/{id}/resume` | 校验归属、pending、过期 → 返回新流，seq 接续 |
| 取消 | `POST /v1/runs/{id}/cancel` | 202，下一个检查点停 → `run.completed(status="cancelled")` |
| 重复提交 | 同一 `Idempotency-Key` | 同租户同 key 返回同一个 run → 不重复执行 |
| 实例下线 | 收到 `system.draining` 后重连 | 带 `reconnect_after_ms` 关流 → 重连别的实例 |

时序图里有一个容易看漏的点：`confirmation.required` 是 14 条 seq 里的一条，它带 seq、占游标；但它之后流就关了。客户端 `resume` 回来的新流，seq 从 15 接上，不从 1 重来。

三点容易踩空：

- `confirmation.required` 之后流结束是协议规定的暂停，不是断线。前端拿它和 `run.completed` 一样看到流关闭，但前者要弹确认卡。把暂停当断线去 GET stream，会看到流立刻结束、拿不到确认入口。
- 跨实例的事件靠轮询事件表兜底，间隔 0.3s（`RUN_EVENT_POLL_INTERVAL_SECONDS`）；本实例产生的流走进程内通知立即推。跨实例重连多出一次轮询的等待是已知代价。
- `POST /v1/runs` 不接受 `Last-Event-ID` 去重放旧 run。重放只走 `GET .../stream`，创建与续看是两个动作。

## 6. 错误协议：一张结构，两处落地

HTTP 错误和流内错误是同一个 `ErrorEvent` 结构：HTTP 层用它当 4xx 的响应体，流内用它当 `run.failed.error`。

```json
{"error": {"code": "DEPENDENCY_UNAVAILABLE", "user_message": "库存服务暂时繁忙，请稍后重试",
  "retryable": true, "retry_after_ms": 3000, "trace_id": "tr_9c2f",
  "scope": "work_item", "scope_id": "wi_02"}}
```

十六个错误码，判 retryable 只看一件事：同样的请求过一会儿再发，有没有可能成功。

| code | 什么时候 | retryable | 客户端怎么办 |
|---|---|---|---|
| `UNAUTHORIZED` | 验签失败、过期、jti 重放、claim 缺失 | 否 | 重新向 BFF 拿上下文 |
| `FORBIDDEN` | 对象不在 `subject_units`，角色无权限 | 否 | 提示无权限 |
| `INVALID_REQUEST` | body 校验失败，task_type 未注册 | 否 | 改输入，别原地重试 |
| `SUBJECT_AMBIGUOUS` | 多对象指代歧义，或对象越界 | 否 | 让用户澄清是哪个订单 |
| `SAFETY_RED_FLAG` | 输入命中红线，如诱导骗取赔付 | 否 | 给固定文案 |
| `SAFETY_REFUSAL` | 模型拒答 | 否 | 给固定文案 |
| `HITL_REQUIRED` | 写操作没走 prepare_write，或没有有效确认 | 否 | 走确认流程 |
| `HITL_EXPIRED` | 确认过了 `expires_at` | 否 | 重新发起确认 |
| `DEPENDENCY_UNAVAILABLE` | OMS、物流、支付等下游不可用 | 是 | 按 `retry_after_ms` 重试或换流程 |
| `RATE_LIMITED` | 触发限流 | 是 | 按 `retry_after_ms` 退避 |
| `MODEL_DEGRADED` | 模型超时，或结构化输出失败 | 是 | 可重试；连续两次走兜底文案 |
| `PARTIAL_FAILURE` | 多目标里部分失败 | 否 | 展示已完成的部分 |
| `STREAM_DISCONNECTED` | 推送链路断了 | 是 | 带 `Last-Event-ID` 重连 |
| `SERVICE_UNAVAILABLE` | draining、未就绪、配置缺失或未发布 | 是 | 退避重试，换实例 |
| `INTERNAL_ERROR` | 未预期异常 | 否 | 带 `trace_id` 报障 |
| `AGENT_BUDGET_EXCEEDED` | 步数、工具调用、重规划或超时超限 | 否 | 提示换个说法，别原地重试 |

四条落地规矩：内部堆栈、底层 HTTP 状态、模型名、限流阈值只写日志，客户端只拿得到 `code`、`user_message`、`retryable`、`retry_after_ms`、`trace_id`、`scope` 六项；`retryable=true` 一定要带 `retry_after_ms`；`scope` 取 `run` / `work_item` / `step` 之一，`scope_id` 指到具体那一项；取消不新增错误码，用 `run.completed(status="cancelled")` 表达。

## 7. 延迟预算：800ms 怎么分

全书的三条 SLO 是 TTFT（Time To First Token，首 token 延迟）p95 ≤800ms、TPOT p95 ≤50ms、端到端 p95 ≤9s。接入这一段只在 TTFT 的 800ms 里占：

| 段 | 预算 | 卡在哪 |
|---|---|---|
| 接入 + 验签 | ≤20ms | 同机房，验签是本地计算 |
| 前置护栏 | ≤200ms P95 | 规则 ≤50ms；guard 模型超时 150ms，超时退规则 |
| L1 域路由 | ≤200ms | `agent:route_classifier` 读 18 域目录（约 1.2–1.6k token），输出 ≤40 token |
| 主 Agent 首字 | ≤380ms | 分流调用出首字 |
| 合计 | ≤800ms | 端到端实测的 TTFT p95 |

这是上界的切分，不是 p95 相加——第 1 章算过，分段 p95 相加会把端到端算大。每段给自己设的是上界，端到端以实测为准。L1 域路由是 LLM 判定，要 200ms；这笔钱从护栏里匀，护栏 400ms 降到 200ms（规则 100ms→50ms，guard 超时 300ms→150ms）。护栏低下来的召回由 `guard_degraded=true` 标出来，退的是规则，请求不丢。

这三个数是上界，不是预算的加法。实测时按段打点：`http.request.received` 到 `guard.completed` 的差值得护栏耗时，`guard.completed` 到 `route.completed` 得 L1 路由耗时，`route.completed` 到 `llm.first_token` 得主 Agent 首字。打点缺一段，预算就没法对账。

前置护栏 200ms，和 L1 路由一样大，各占四分之一。guard 用超时 150ms 的本地小模型，超时退回确定性规则，结果标 `guard_degraded=true`，不阻塞首字。被护栏拦下的请求走 `run.started → run.failed`，`error.code` 是 `SAFETY_RED_FLAG` 或 `SAFETY_REFUSAL`，`retryable=false`，文案固定。

还有一条兜底：分流那次调用的首字窗口是 800ms（`FIRST_TOKEN_ACK_TIMEOUT_MS`）。到点还没出字，运行时先发一条 `message.delta` 的快速应答，不让用户对着空气等。

要压预算，先知道钱花在哪：把 TTFT 目标从 800ms 放到 2s，2512 张卡这张账就要重算（第 13 章）。这个方案沿用 800ms。

## 8. 配置项：这一章会碰到的几个

| 变量 | 默认 | 作用 |
|---|---|---|
| `BFF_CONTEXT_MAX_TTL_SECONDS` | 300 | 内部上下文最长有效期 |
| `BFF_CONTEXT_CLOCK_SKEW_SECONDS` | 60 | 时钟偏差容忍 |
| `HEARTBEAT_INTERVAL_SECONDS` | 15 | SSE 心跳间隔，小于网关 idle timeout |
| `DRAIN_GRACE_SECONDS` | 30 | 优雅停机等在途的上限 |
| `terminationGracePeriodSeconds` | 90 | K8s 给 Pod 的总时间 |
| `RUN_LEASE_TTL_SECONDS` | 30 | run 租约 |
| `RUN_HEARTBEAT_INTERVAL_SECONDS` | 10 | 租约续期间隔 |
| `RUN_EVENT_POLL_INTERVAL_SECONDS` | 0.3 | 跨副本事件轮询兜底 |
| `FIRST_TOKEN_ACK_TIMEOUT_MS` | 800 | 首字兜底窗口 |
| `RUN_EVENT_RETENTION_DAYS` | 30 | run / event 的保留天数 |

## 9. 失败模式

这一章能坏的地方集中在三条线：建 run、续看事件流、确认回调。

| 现象 | 根因 | 修法 | 章 |
|---|---|---|---|
| 用户点两次发送，跑了两次 | 前端没带 `Idempotency-Key`，后端没落唯一约束 | 同租户同 key 唯一索引，命中返回原 run | M7 |
| 重连后从 seq=1 重放，回答吐两遍 | 重连走了 `POST /v1/runs` | 重连只走 `GET /v1/runs/{id}/stream` | M2 |
| 重连后少一条消息 | 客户端只看 `event:`，不看 `id:` | 以 id 为游标去重 | M2 |
| 网关 60s 无数据断流 | 心跳没开，或被代理缓冲 | 15s 心跳 + `X-Accel-Buffering: no` + `Cache-Control: no-cache` | M17 |
| 确认后一直转圈 | 把 `confirmation.required` 当断线 | 该事件是流正常结束，等用户点再 `/resume` | M15 |
| 改了权限，在途 run 403 | 每次调用现查授权，没冻结 | 授权快照随 run 冻结，吊销才二次校验 | M4 |
| 用户看到堆栈和模型名 | 错误对象直接透传异常 | 只下发六项字段 | M2 |
| 429 重试把下游打爆 | `retryable` 错误没带 `retry_after_ms` | 强制带退避时间 | M17 |
| 附件 URL 是 `data:` | 校验只看了大小 | 只收 https URL，拒 `data:` 与 Base64 | M18 |
| 流一直不收尾 | 没监听 run 终态事件 | 终态事件与 run 状态同事务写 | M7 |

十行里有六行的修法在别的章。这张表要背的是因果关系——哪条约定破了会出现哪种现象——不是一长串错误码。

## 10. 否决与推翻条件

这份契约没选的几个候选：

- **同步 HTTP 等完整答案**。首字要等整轮跑完，2–9 秒；客户端断线结果就丢。用 SSE，后台执行。
- **把 `Last-Event-ID` 也交给 `POST /v1/runs`**。创建与续看混成一个动作，重连会变成新建。拆成两个端点。
- **WebSocket**。这条链路是服务端单向推，SSE 的自动重连和 `id:` 游标已经够用；上双向要另做一套心跳与鉴权。
- **body 里带 `user_id`**。可伪造，还和签名 claim 成两个来源。身份只从 JWS claim 来。
- **把答案 JSON 拼进 `message.delta`**。前端要从文本里 `JSON.parse`，模型吐半截 JSON 界面就乱。文本与卡片分通道。

推翻条件：

1. 客户端要和服务端在同一连接上高频互发（语音流、协同编辑）→ 换 WebSocket。
2. 一次会话要同时订阅多个 run 的流 → 上多路复用网关；单 run 一条 SSE 会撞浏览器同域 6 连接的上限。
3. 单条 `input` 要支持超过 8000 字符的长文 → 改成上传物件引用，不往 body 里塞。
4. 需要推送与这个 run 无关的业务事件 → 另开推送通道。

## 11. 验收

读完这一章，应该能过下面五问：

1. 拿一份 claim 清单，说出每个 claim 谁签发、怎么验、缺了返回什么码。
2. 手写一条 `POST /v1/runs` 的 body，字段齐全、不含身份字段。
3. 画出 `run.started → … → run.completed` 的事件序列，标出哪些事件带 seq、哪些不带。
4. 给定「断线时最后收到 seq=9」，说出客户端下一个请求是什么，响应从第几条开始。
5. 给定五个错误码，说出 retryable 的取值和客户端动作。

一个自测：把第 5 节的时序图和第 4 节的事件表对照着读，能逐行说出每一步发了哪个事件、seq 是多少。

## 12. 复盘卡

```
我原来以为 SSE 断了要重新跑一次；实际是 GET /v1/runs/{id}/stream 带 Last-Event-ID，
从事件日志补 seq > 9 的事件，执行器不动。
我原来以为重连就是重新 POST；实际 POST 是建 run，GET 才是续看。
差在：断线是传输层的事，重跑是执行层的事。两者拆开，客户端才敢随便重连。
```

一句话：一个写入口、一条带游标的事件流、一份签名的身份，接入层就这三样东西。

## 13. 延伸

- **M3 三类主体与多端**：claim 里的 principal 由谁签发，租户隔离落在哪一层。
- **M4 控制面**：`run.started` 里的 `config_release_refs` 怎么冻结。
- **M7 RunManager**：租约、fencing、sweeper 怎么接住这个契约。
- **M9 状态与存储**：seq 落在哪张表，保留 30 天。
- **M12 / M13**：`plan.updated` 与 `step.*` 事件从哪来。
- **M15 HITL**：`confirmation.required` 之后发生什么。
- **M17 可观测**：这些事件的埋点怎么写。
- 流式协议的上位背景在 [第 25 章](../part-07-backpressure/25-backpressure-admission.md)；事件日志的机制在 [第 19 章](../part-06-harness/19-session-log-and-replay.md)。
