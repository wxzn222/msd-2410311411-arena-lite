# Model Roster - 2410311411

> D05 review assignment: `reviewer-2410311411` uses local Ollama `qwen3.5:4b` for independent offline review of artifacts generated with Hermes/OpenCode Go `qwen3.5-plus`. This D05 assignment supersedes any earlier same-model-session reviewer entry below.

## 使用原则
- 只向模型发送已经脱敏的项目材料。
- 模型可以提出方案和草稿，学生负责确认高风险动作、运行验收命令并批准提交。
- 当前有本地 Ollama 模型和 Hermes 的 OpenCode Go 模型两类可用模型；最终结论以命令和证据为准。

## Available Models
| Model | Source | Capability | Cost | Latency | Context length | Privacy boundary | Best Role | Allowed data | Forbidden data | Budget cap | Fallback | Evidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `qwen3.5:4b` | Ollama 本地 | 离线草稿、改写、结构检查和简单复核 | 本地运行，不产生线上调用费用 | 取决于本机资源；未作固定承诺 | 当前记录未提供可核验数值 | 数据留在本机，但仍不得输入真实密钥 | dev-2410311411、qa-2410311411、隐私敏感材料离线整理 | 脱敏角色、任务卡、公开接口草案、本地测试输出 | API Key、Token、密码、真实账号、支付信息、私有 endpoint、未脱敏个人资料 | 本地运行；不使用线上额度 | 复杂推理改用脱敏后的 OpenCode Go 会话，或停止等待人工判断 | `evidence/2410311411-D02-local-model.md` |
| `qwen3.5-plus` | Hermes CLI → OpenCode Go (`opencode-go`) | 需求组织、长文档审计、任务卡生成和交叉复核 | 线上 Provider；当前记录未提供可核验单价 | 受 Provider 和网络影响；未作固定承诺 | 当前记录未提供可核验数值 | 数据离开本机，发送前必须脱敏并经人工确认 | pm-2410311411、architect-2410311411、reviewer-2410311411 | 脱敏 D05 说明、角色职责、任务卡草稿、公开测试摘要 | API Key、Token、密码、真实账号、支付/余额信息、私有 endpoint、未脱敏个人资料 | 仅使用学生确认的最小会话额度；不自动购买或充值 | 额度、网络或权限不可用时改用本地模型；不重新配置 Provider | `evidence/2410311411-D03-hermes-model-followup.md`, `evidence/2410311411-D04-hermes-model-followup.md` |

## Role to Model
| Role | Assigned Model | Why | Evidence |
|---|---|---|---|
| `pm-2410311411` | `qwen3.5-plus` | 适合整理脱敏需求、用户价值和范围边界 | `evidence/2410311411-D03-hermes-model-followup.md` |
| `architect-2410311411` | `qwen3.5-plus` | 适合检查接口契约、错误路径和约束关系 | `evidence/2410311411-D03-hermes-model-followup.md` |
| `dev-2410311411` | `qwen3.5:4b` | 本地草稿降低隐私和线上额度风险 | `evidence/2410311411-D02-local-model.md` |
| `qa-2410311411` | `qwen3.5:4b` | 可离线整理测试矩阵，再以 pytest、curl 等命令验收 | `evidence/2410311411-D02-local-model.md` |
| `reviewer-2410311411` | `qwen3.5:4b` | 与线上生成模型不同，使用本地离线会话进行独立复核 | `evidence/2410311411-D05-task-card-review.md` |

## Single-model limitation and review protocol
即使一张任务卡由 `qwen3.5-plus` 生成，也不得由同一会话直接自评。生成与复核使用不同会话；复核只接收脱敏草稿和检查目标。若线上模型不可用，则由 `qwen3.5:4b` 做离线复核，并增加人工逐字段检查与命令行验收。任何模型都不能替代学生对高风险操作的确认。
