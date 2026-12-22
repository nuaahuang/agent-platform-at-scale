# M4 · 控制面：配置单元与发布

> M2 管入口，M3 管身份，都是在 run 建起来之前的事。这一章讲控制面交出去的那份东西：哪个版本的配置在跑，怎么定下来，错了怎么退回去。
>
> 读完能回答四个问题：配置以什么为单位改、一次发布原子到什么程度、一个 run 的配置什么时候冻结、回滚为什么管不到在途的 run。

## 1. 结论：不可变快照，加一个指针

| 名词 | 一句话 | 能不能改 |
|---|---|---|
| 配置单元 | `(unit_type, unit_id)` 两段定位，四类平级，互不继承 | 名字不变 |
| release | 一个单元的一份完整 JSON 快照，带 checksum | 发布后内容不可改 |
| active 指针 | `(tenant_id, unit_type, unit_id) → release_id`，一个单元一行 | 一次 UPDATE |
| bundle | 一次 run 解析出来的 `release_refs` 集合 | 绑在 run 上，不可改 |

三件事一句话说清：发布是插一条新 release 再拨指针；回滚是把指针拨回旧 release；冻结是在 run 创建时把这个租户所有单元的 active 一次读出来写进 run。前两件是写操作，第三件是读操作，它们都不碰已经在跑的 run。

现在有 35 个配置单元，发布最慢 30 秒生效，单份配置不超过 256KB。这三个数后面每节都会用到。

## 2. 35 个配置单元，四类平级

| unit_type | 数量 | 例子 | 谁来读 |
|---|---|---|---|
| `flow` | 4 | `flow:main_agent:c` / `:b` / `:ops`、`flow:preflight` | 主 Agent 编排入口、前置护栏 |
| `agent` | 29 | `agent:c.after_sale`、`agent:c.after_sale.review`、`agent:route_classifier` | 24 个子 Agent 加 5 个平台级 |
| `app` | 2 | `app:tool_gateway`、`app:memory_engine` | 网关策略、记忆治理 Worker |
| `worker` | 0 | 预留 | 暂无 |

把 33 个 Agent 配置单元数一遍就对上：3 个主 Agent 是三个 `flow:main_agent:*`，24 个子 Agent 是 18 域主理加 6 个审核，6 个平台级里 guard 是 `flow:preflight`，其余 5 个（route_classifier、memory_extract、session_summary、member_summary、eval_judge）是 `agent:*`。再加 2 个 app 策略单元，一共 35 个配置单元。

四条规则定了这套模型的形状：

- 四类平级，不互相引用。一个 flow 单元可以写 `subagents` 白名单，写的是 id，不是另一个单元的 release。
- 不做跨单元继承与合并。一次执行只读自己所属单元的那一份快照。
- 不设 node 单元。节点 prompt 放在所属 flow 或 agent 的 `prompts` 映射里，一个流程的节点不各自发布。
- 模型与 Provider 外置。单元里只写 `provider_ref` / `model_ref` / `params`，真正的地址、适配器、密钥引用在平台注册表（第 7 节）。

固定流程 `flow:<id>` 按需新增，不在 33 之列；`task_type` 白名单里登记的每条固定流程对应一个 flow 单元。

## 3. 一个单元的五块 JSON

```json
{
  "schema_version": 1,
  "model": {
    "provider_ref": "primary_llm",
    "model_ref": "mall_agent_200b",
    "params": { "temperature": 0.2, "max_tokens": 2048, "timeout_ms": 12000 }
  },
  "execution_mode": "react",
  "tools": ["c.after_sale.view", "c.after_sale.refund_apply", "c.order.view"],
  "prompts": { "system": { "version": "v7", "template": "..." } },
  "limits": { "max_steps": 6, "max_tool_calls": 6, "answer_max_chars": 1200 }
}
```

这是 `agent:c.after_sale` 的一份快照。五块各自归谁定，改了影响什么：

| 块 | 谁定 schema | 改它影响什么 | 典型改动 |
|---|---|---|---|
| `model` | 平台（三个注册表的引用） | 这次调用走哪个模型、什么参数 | 换成主力模型 |
| `tools` | 能力目录与权限（M5、M6） | 这个子 Agent 能看见哪些能力 | 新增 `c.after_sale.refund_apply` |
| `prompts` | 领域，每段带 version | 系统提示 | 改退款话术 |
| `limits` | 平台 | 步数、调用数、回答长度 | `max_steps` 从 6 提到 8 |
| `execution_mode` | 平台 | react 还是固定 flow | 把高频流程固化成 flow |

发布前有四条硬校验：`config` 是 JSON 对象且建议不超过 256KB；`schema_version` 若存在须是大于等于 1 的整数；`model` 块只允许三个字段，不许内嵌 endpoint、adapter 或密钥；字段名里出现 `password` / `secret` / `token` / `api_key` 一律拒绝，只接受 `*_ref` 与 `secret_ref`。

这些校验放在发布前，不放在运行时。运行时一天要解析 35 个单元、上亿次，校验一次的成本是每个 run 一次；而发布一周只有几十次。把判断挪到写入口，读路径只剩"按 id 取快照"。

## 4. 不继承、不合并：为什么是整单元

| 看起来更省的做法 | 省了什么 | 代价 |
|---|---|---|
| 字段级继承：全局 → 租户 → 单元合并 | 租户只写差异字段 | 拼出来的快照算不出稳定的 checksum；改全局一处，谁覆盖过它说不清；回滚不是原子 |
| node 级配置单元：每个节点一份 release | 只改一个节点 | 一条流程 8 个节点，改 3 个就是 3 次发布，中间态不能跑 |
| 把 model 与 provider 写进单元 | 少跳一次注册表 | 换模型要重发 33 个单元，密钥还可能被写进配置库 |

整单元快照有代价：租户要覆盖一个 15 字段的 agent 配置，就得写全 15 个字段。为此给运维一个派生动作：读 `tenant_id='*'` 的当前 release，原样拷出来，改其中两行，建一条属于 `t_a` 的新 release。派生是一次拷贝，不是继承，派生完两条 release 之间没有任何关系。

还有一条硬边界：一次执行只读自己所属单元的快照，不读、不合并别的单元。子 Agent 的配置不继承主 Agent 的 prompt，主 Agent 也读不到子 Agent 的 prompt。

## 5. 发布与回滚：一条事务，两步

```sql
BEGIN;
-- 1) 新建 release：内容加 checksum，发布后不可改
INSERT INTO config_release
  (release_id, tenant_id, unit_type, unit_id, config, schema_version,
   checksum, status, note, created_by)
VALUES
  ('rel_20261218_agent_c_after_sale_003', 't_a', 'agent', 'c.after_sale',
   '{"schema_version":1,"model":{...},"limits":{...}}'::jsonb, 1,
   '<sha256>', 'published', '退款口径话术 v3', 'ops_lin');

-- 2) 拨指针：一行 UPDATE
INSERT INTO config_active (tenant_id, unit_type, unit_id, release_id, updated_by)
VALUES ('t_a', 'agent', 'c.after_sale',
        'rel_20261218_agent_c_after_sale_003', 'ops_lin')
ON CONFLICT (tenant_id, unit_type, unit_id) DO UPDATE
SET release_id = EXCLUDED.release_id,
    updated_by = EXCLUDED.updated_by, updated_at = now();
COMMIT;

-- 回滚：只改指针，不新建 release
UPDATE config_active
SET release_id = 'rel_20261217_agent_c_after_sale_002',
    updated_by = 'ops_lin', updated_at = now()
WHERE tenant_id = 't_a' AND unit_type = 'agent' AND unit_id = 'c.after_sale';
```

| 操作 | 改什么 | 原子性 | 影响在途 run |
|---|---|---|---|
| 发布新 release | 新插一行，再改指针一行 | 同一事务 | 不影响 |
| 回滚 | 改指针一行 | 一条 UPDATE | 不影响 |
| 归档 | release 的 `status` 改 `archived` | 一条 UPDATE | 不影响 |
| 改已发布内容 | 不允许，触发器拒绝 | — | — |

已发布的 release 有触发器保护，内容与归属都改不了，只能把状态改成 archived。要改就新建一条 release。这是"配置是快照"的执行方式：任何一个历史 run 记着的 release_id，任何时候都还能读出来复算。

checksum 是规范化 JSON 的 SHA-256。规范化指键排序、去掉多余空白。同一份内容两次算出不一样的 checksum，多半是序列化时键序变了或空格不同，不是内容变了。checksum 不参与决策，只在两个地方用：读回快照后核对内容没被改过；运维拷库、比对两套环境时核对内容一致。

## 6. 冻结：一次 run 一个 bundle

```mermaid
flowchart TB
  A["POST /v1/runs"] --> B["RunManager.create_run"]
  B --> C["ConfigProvider.resolve_active_configs(tenant_id)"]
  C --> D["逐单元：tenant 指针 → '*' 全局默认"]
  D -->|"都没有"| E["SERVICE_UNAVAILABLE"]
  D --> F["release_refs 35 条<br/>'agent:c.after_sale' → rel_..."]
  F --> G["bundle_id = cfg_<16 hex><br/>由 release_refs 规范化取哈希"]
  G --> H["run.config_refs 冻结"]
  H --> I["run.started 带 release_id = bundle_id<br/>与 config_release_refs"]
  I --> J["执行期按冻结的 release_id<br/>get_snapshot(tenant_id, release_id)"]
```

| 时刻 | 谁读 | 读什么 | 读不到 |
|---|---|---|---|
| run 创建 | RunManager | 35 行 active 指针 | 某单元没有 active → `SERVICE_UNAVAILABLE`，可重试 |
| 执行 | 主 Agent、子 Agent | 按冻结的 `release_id` 读快照 | 只是读不到才算 `DEPENDENCY_UNAVAILABLE` |
| 观测 | 前端 | `run.started` 里的 `release_id` 与 `config_release_refs` | — |
| 上游 | BFF | claim 里的 `release_id` 一律忽略 | — |

最后一个要单独说。上游带 `release_id` 会被忽略，因为那等于让调用方选版本。允许它之后，灰度、回滚、租户覆盖三条同时失效：客户端可以永远钉在旧版上跳过修复，也可以试新版的 bug。

`bundle_id` 是 `cfg_` 加 16 位十六进制，由 `release_refs` 规范化后的哈希算出。同一组 35 条引用算出同一个 id，所以它既是这次的版本标识，也是"这组配置"的内容指纹。排查"那个答错的 run 用了哪版"时，从 run 拿 bundle_id，从 bundle 拿 35 条 release_id，再读 35 份快照。

resolution 读的是 35 行，不是 35 次事务。如果发布正好夹在中间，一个 run 可能看到主 Agent 新、子 Agent 旧。这样的混合态在单单元发布里不会出现（只有一行变），在跨单元发布里要靠第 9 节的顺序来规避。

## 7. 模型与 Provider 外置：三张注册表

| 注册表 | 主键 | 关键列 | 改了要重发配置吗 |
|---|---|---|---|
| `model_provider` | `provider_id` | `adapter` / `base_url` / `secret_ref` / `timeout_ms` / `enabled` | 不用，按 TTL 热更新 |
| `model_definition` | `model_id` | `display_name` / `capabilities` / `context_window` / `enabled` | 不用 |
| `provider_model` | `(provider_id, model_id)` | `remote_model` / `enabled` | 不用 |

执行单元读到 `model.*` 之后调一次 ModelRegistry.resolve，三张表的三行都得在、都得 enabled，缺一个就 `SERVICE_UNAVAILABLE`，fail-closed。把"换模型"拆成两件事：换某个单元用哪个模型，要重发这个单元的 release；换这个模型指向哪个远端模型名，改 `provider_model.remote_model` 一行，按 TTL 生效，35 个单元不用动。

`secret_ref` 只能是形如 `LLM_PRIMARY_API_KEY` 的环境变量名，正则为 `^[A-Z][A-Z0-9_]*$`。库里存的是这个名字，不是值；真实密钥由 K8s Secret、External Secrets、KMS 或 Vault 注入同名环境变量。轮换密钥就更新 Secret、让客户端重读，配置不用改、不用重发。日志与响应也不打印密钥。

## 8. 生效延迟 30 秒：发布不等于生效

| 缓存 | 键 | 有效期 | 上限 |
|---|---|---|---|
| active 映射 | `(tenant_id, unit_type, unit_id)` | 30 秒 | 1000 |
| release 快照 | `release_id`，不可变 | 不设过期，按 LRU（Least Recently Used，最近最少使用）淘汰 | 1000 |
| 模型注册表解析结果 | 三表合并后 | 30 秒 | 同上 |

缓存是进程内的，没有 Redis，也没有 PG NOTIFY，多副本各自一份，最大偏差就是 30 秒。所以"发布成功"不等于"全量已生效"。发布后有一套固定动作：等一个 TTL；看 `config.unit_resolved` 日志里新 release_id 的占比到 100%；观察 2 分钟错误率与转人工率；不对就回滚，再等一个 TTL。

30 秒这个数是这样定的：单 run 一天调 35 次解析，直读数据库要多出一次往返；30 秒内的旧版窗口在灰度时是正常的观察窗。要更短就把 TTL 设 0（每次直读数据库，多 35 次查询），要秒级全网失效就得引入广播，那是另一套复杂度（见第 12 节）。

## 9. 多单元发布与灰度

| 变更 | 发布顺序 | 为什么是这个序 |
|---|---|---|
| 加一个新能力 | 子 Agent 单元 → 主 Agent 白名单 → 域路由 | 被调用方先能接，调用方后放开 |
| 删一个能力 | 主 Agent 白名单 → 子 Agent 单元 | 先撤入口再拆屋子 |
| 改 prompt | 单个单元，直接发 | 一条快照，一次指针 |
| 换模型 | 先改注册表启用，再发该单元 release | 指向不存在的东西会 fail-closed |
| 加一个租户覆盖 | 只发该租户的 release，不动 `*` | 租户指针优先于全局 |

跨单元发布不是一条事务，没有一个 35 行一起切的事务。两条规则把中间态压到可接受：先松后紧（新增先发被调用方，删除先撤调用方）；每一步之间等一个 TTL（30 秒）再看指标，确认这一阶段没出事才发下一步。

灰度只靠一个机制：**租户指针**。租户是商家，所以灰度的单位是一个商家，不是一台机器、也不是 1% 的随机流量：

| 阶段 | 指针写在哪 | 覆盖 | 最少观察 | 看什么 |
|---|---|---|---|---|
| 影子 | 单独一个 `t_pilot` 的指针 | 1 个商家 | 1 个 TTL | schema 校验、resolve 报错 |
| 试点 | 该租户指针 | 1 个商家全部流量 | 1 天 | 转人工率、错误码分布、首字延迟 p95 |
| 全量 | `tenant_id='*'` | 其余所有租户 | — | 发布后 10 分钟的 p95 与告警 |

回滚和发布同权：试点阶段删掉该租户的指针就退回全局默认（或指回旧的 release）；全量阶段把 `*` 指回旧 release。两种回滚都只影响新 run。

## 10. 可观测与审计

span 四个：`config.resolve_unit`、`config.resolve_bundle`、`config.load_snapshot`、`model_registry.resolve`。日志事件六个：`config.unit_resolved`、`config.bundle_resolved`、`config.unit_missing`、`config.load_snapshot`、`model_registry.resolved`、`model_registry.unavailable`。日志里只有 `tenant_id` / `unit_type` / `unit_id` / `release_id` / `bundle_id` / `checksum` / `provider_id` / `model_id` / `remote_model` 这类标识，没有 config 原文，没有 prompt 文本，也没有密钥。

| 指标 | 定义 | 告警线 |
|---|---|---|
| 生效延迟 | 指针更新到第一个带新 release_id 的 run.started 的耗时 p95 | 超过 60 秒 |
| 解析失败 | `config.unit_missing` 与 `SERVICE_UNAVAILABLE` 的占比 | 超过 0.1% |
| 发布回滚率 | 24 小时内被回滚的发布占比 | 超过 20% |
| 快照读耗时 | `config.load_snapshot` 的 p95 | 超过 10 毫秒 |

审计靠表上的列：`created_by`、`created_at`、`updated_by`、`updated_at`、`note`。release 表只增不改，active 表每行留着最后一次拨动的人与时间。谁在什么时间把哪个单元从哪个 release 拨到哪个 release，翻表就能答上；要完整的变更史，另开一张 append-only 的发布流水表。

## 11. 失败模式

| 现象 | 根因 | 修法 |
|---|---|---|
| 发布后一分钟还在用旧配置 | 缓存 TTL 是 30 秒，以为发布是同步的 | 等一个 TTL，看 `config.unit_resolved` 里的 release_id |
| 一个 run 里前一段旧 prompt、后一段新 prompt | 执行中又读 active，没按冻结的 release 取快照 | 只允许 `run.config_refs`；禁止 run 内读 active 的路径 |
| 新域包上线，全站 503 | 漏发这个单元的 active | 发布检查清单；回滚上一步；错误码可重试 |
| 运维想直接改 release 的内容 | 直接 UPDATE `config_release.config` | 触发器拒绝；改内容就是建新 release |
| 上游传 release_id 能挑版本 | 信任了 claim 里的字段 | 运行时忽略它，只有 active 指针决定版本 |
| 回滚后仍旧报错 | 回滚只影响新 run，在途 run 还按旧快照跑 | 回滚加取消在途坏 run；等它结束 |
| 租户覆盖只写了两个字段，其余为空 | 以为覆盖是 merge | 整单元快照；从全局派生一份再改 |
| 换一次模型要发 33 个单元 | model 写死在每个 unit，没走注册表 | 单元只写三个引用；注册表热更新 |
| 密钥进了配置库 | 把 api_key 写进 model 块 | 只接受 `*_ref` 与 `secret_ref`；密钥走环境变量 |
| 同一份 JSON 两次 checksum 不同 | 序列化没规范化，键序或空格变了 | 规范化后算 SHA-256；对不上不发布 |
| 发布一半：主 Agent 新、子 Agent 旧 | 多单元非原子，顺序发错 | 先松后紧，子先主后，每步等一个 TTL |
| 模型被下架，所有引用它的单元同时不可用 | enabled 改成 false 前没查引用 | 下架前查 provider_model 引用；先切单元再停用 |

## 12. 否决与推翻条件

否掉的五种做法：字段级继承 overlay（checksum 算不稳、回滚不原子）；node 级配置单元（一次流程改动要发多条 release）；把 model 与 provider 内联进单元（换模型要重发 33 个单元）；用 Redis 或 PG NOTIFY 做即时失效（30 秒窗口够用，多副本广播不值这个复杂度）；让上游传 release_id 选版本（等于把灰度与回滚交给调用方）。

推翻条件：

1. 需要字段级灰度（一个 prompt 字段按比例放量）时，不改继承模型，改成同一单元两个 release，按 run 的哈希分桶指向不同 release。
2. 发布到生效要压到 5 秒以内时，加 PG NOTIFY 广播失效，或者 TTL 设 0。
3. 单租户单元数超过 200，或一天发布超过 100 次时，需要 bundle 级发布与发布编排器。
4. 多副本缓存不一致引出可观测的客诉时，改中央缓存，或每次读主库。
5. 单份配置超过 256KB 时，把长 prompt 挪到对象存储，配置里只放 checksum 与引用。

## 13. 验收

1. 用一句话说清 release、active 指针、bundle 三者的关系，以及回滚改的是哪张表哪一行。
2. 给定一个租户，说明 resolve_active_configs 怎么回退到全局默认，某单元没有 active 时返回什么错误码。
3. 为什么上游的 release_id 被忽略，允许它之后会破掉哪三条性质。
4. 说出三个注册表各自的变更粒度，以及 `secret_ref` 是值还是名字。
5. 发布十秒后发现错了，回滚要等多久，影响哪些 run。

## 14. 复盘卡

```
我原来以为配置是后台表单，改完保存就生效。实际是不可变 release 加一根指针，
生效还要再等一个 30 秒的缓存 TTL。
我原来以为回滚能把出问题的 run 也拉回来。实际 run 在创建时就把 35 个单元的 release 冻结了，
回滚只影响之后新建的 run，在途的还得单独取消。
```

## 15. 延伸

- **M5 域包与能力目录**：`tools` 这一块里写的 id 从哪来。
- **M6 能力权限**：权限四层闸，与配置单元的关系是"配置准不准"与"这次许不许"。
- **M9 状态与存储**：`config_release` / `config_active` 的 RLS 与连接池里 `SET LOCAL` 的坑。
- **M17 可观测、评测与上线**：发布门禁里的评测。
- **第 7 章 版本管理**：[07](../part-02-model/07-model-version-management.md) 讲模型与 prompt 的版本纪律。
- **第 33 章 扩缩容**：[33](../part-09-ha/33-autoscaling.md) 讲发布与容量变化怎么错开。
