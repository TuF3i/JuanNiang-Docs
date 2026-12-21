# Agent Memory V2

> Memory V2 把聊天窗口、长期事实、插件执行结果和 Agent 人格统一为一个可审计、
可灰度的记忆服务。它不增加模型：形成仍复用现有文本 Provider，向量检索仍使用
`bge-small-zh-v1.5 Q8_0 / 512d`。

# Agent Memory V2

Memory V2 把聊天窗口、长期事实、插件执行结果和 Agent 人格统一为一个可审计、
可灰度的记忆服务。它不增加模型：形成仍复用现有文本 Provider，向量检索仍使用
`bge-small-zh-v1.5 Q8_0 / 512d`。

## 隔离规则

| scope | 内容 | 可见范围 |
|---|---|---|
| `chat_area:<id>` | 工作窗口、摘要、事实、事件、群文化、插件输出/状态 | 当前群聊或私聊 |
| `agent:global` | 管理员核心人格、已激活表达风格 | 所有聊天 |

群聊、私聊严格使用 ChatArea UUID 隔离。即使 target ID 相同也不会共享记忆；
不存在跨群用户档案。聊天内容和插件都不能修改核心人格。

## 存储分工

- Postgres 是事实来源：原子记忆、来源、版本、formation job、RAG outbox、人格和策略。
- Redis 保存 TTL 工作窗口，丢失后可由 ChatRecord 重建。
- RAG 只保存可重建索引。Memory namespace 使用 `chat_area:<uuid>`，全局人格使用
  `agent:global`；旧索引继续留在 `default`。

RAG 与 Provider 故障不会阻断聊天：召回在消费者 deadline 内降级，outbox 稍后重试。

## 三类消费者

- 主 Agent：当前 ChatArea 的工作记忆、事实、事件、有效插件状态，以及全局人格/style。
- 相关性检测：当前话题、机器人称呼、互动习惯和用户已看到的近期插件输出。
- 违禁检测：当前群上下文、群黑话和管理员确认的审核样例。记忆永远不能覆盖硬规则。

所有记忆以只读证据注入；低置信或过期信息应以不确定措辞使用。

## 管理控制台

Web 侧栏的 **Agent Memory V2** 页面支持：

- 查看/新增/禁用当前 ChatArea 的记忆及来源；
- 按 PPID、execution ID 和 kind 筛选插件记忆；
- 修改全局/ChatArea policy；
- 管理核心人格和 learned-style 候选；
- 按 PPID 设置单插件工作/长期策略覆盖，并查询 execution 审计链；
- ChatArea 遗忘、namespace 重建、outbox 查看与手工重试；
- 查看 V1 导入数量以及 formation/outbox 是否收敛。

策略按“最严格者生效”合并：单次 `memory=none`、插件级 `none` 或 ChatArea
`plugin_output=none` 任一个都会阻止写入；自动提取则要求 manifest、插件级覆盖和
ChatArea policy 都允许 `extract`。

旧 Memory 页面和 sync-rag API 在过渡期继续保留，但已进入 deprecated 阶段。

## 灰度与回滚

| 环境变量 | 默认 | 说明 |
|---|---:|---|
| `MEMORY_V2_ENABLED` | `true` | V2 总开关；false 回退 V1 |
| `MEMORY_V2_SHADOW` | `false` | 非灰度聊天只观察并记录新旧召回差异，不注入模型 |
| `MEMORY_V2_ALLOWLIST` | 空 | 逗号分隔的 ChatArea UUID allowlist |
| `MEMORY_V2_PERCENT` | `100` | 按 ChatArea UUID 稳定哈希的放量比例 |
| `MEMORY_V1_WRITE_ENABLED` | `true` | false 停止旧 Compact/SkillMemory 自动写入 |

推荐顺序：shadow → allowlist → 小比例 → 全量 → 停 V1 写入。旧表至少只读保留
一个版本且不少于 30 天；回滚只切开关，不删除 V2 表或 namespace。

## 数据安全

OTP、密码、Token、Cookie、验证码、支付信息、精确位置等强制拒绝。图片、文件、
合并转发只存安全摘要，不保存 base64、临时 URL、本地路径或完整节点原文。
