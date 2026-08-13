# arena-lite DESIGN - 2410311411

## 文档状态
- 学生：何嘉欣（2410311411）
- 路线：Hermes；需求依据：`docs/PRD.md` 与 `docs/SPEC.md` v1.1。
- 当前实现：仅 D03 的 `GET /health` 已实现并测试；本文业务模块、接口、数据模型和测试入口均为后续计划实现。

## 目标、范围与边界
本设计把 D06 的匿名双模型比较、一次投票、显式结算和 ELO 排行转换为可分步实现、可 mock、可测试的契约。范围包括预置角色登录、创建/查询 battle、匿名答案、一次投票、管理员显式结算、揭示身份、更新 ELO 和排行榜。

非目标包括注册、参赛者 CRUD、复杂反作弊、自动质量判断、完整前端视觉设计、高并发、任务队列、云部署和生产级认证。凭证发放方式、预置数据来源、并发策略、最终错误文案和模型超时秒数为“待确认”。D07 不修改 PRD/SPEC。

## 系统边界与模块地图
```text
client/ -> api/ -> domain/
                -> adapters/ -> external model clients
                -> storage/  -> sqlite
tests/ -> api/domain/adapters/storage/client
domain/ -> Python standard library only
```
依赖方向固定为 `api -> domain`、`api -> adapters`、`api -> storage`、`domain -> standard library only`、`adapters -> external model clients`、`storage -> sqlite`、`tests -> api/domain/adapters/storage/client`。domain 不依赖 Web、数据库或真实模型；storage 不决定状态；adapters 不更新 battle 或 ELO。

## 模块职责与测试入口
| Module | 职责 | 排除项 | Test entry / command |
|---|---|---|---|
| `api/` | HTTP 路径、校验、角色鉴权、状态码和响应映射 | ELO 数学、SQL、凭证保存 | `pytest tests/test_api_contract.py` |
| `domain/battle.py` | 状态、合法迁移、投票阈值和不变量 | Web、数据库、模型客户端 | `pytest tests/test_battle_state.py` |
| `domain/elo.py` | 期望分、赛果分、half-up rounding、最低分 | 数据库、结算时机 | `pytest tests/test_elo.py` |
| `domain/pairing.py` | 两个不同参赛者校验和 A/B 匿名槽位 | 模型调用、身份暴露、持久化 | `pytest tests/test_pairing.py` |
| `adapters/` | `ask` 契约及 timeout/empty/provider 错误归一化 | 密钥记录、状态或 ELO 更新 | `pytest tests/test_model_adapter.py` |
| `storage/` | SQLite 实体读写、事务、唯一约束 | HTTP、业务判定、模型调用 | `pytest tests/test_storage.py` |
| `client/` | 按契约调用 API，展示匿名答案、揭示和排行榜 | 直连数据库、长期凭证、业务规则 | `pytest tests/test_client_smoke.py` |
| `tests/` | fixture、mock、临时 SQLite 验证不变量 | 真实模型、线上服务、生产数据 | `pytest -q` |

这些是后续计划目录，D07 不创建代码或测试文件。

## 数据流与状态机
创建流程为 `client -> api -> pairing -> adapters -> storage`：保存 `created` 后进入 `answering`，两份非空答案成功后进入 `ready`；任一 `timeout`、`empty_response` 或 `provider_error` 进入 `aborted`，不允许投票或计分。

合法迁移：
```text
created -> answering -> ready
                    -> aborted
ready -> voted -> scored
```
- 默认 `required_votes = 1`；原文规则为 `vote_count >= required_votes` 时 `ready -> voted`。
- 低于阈值仍为 `ready`；只有 `voted -> scored` 的管理员显式结算合法。
- 未列出的迁移、重复投票、重复结算和对 `aborted` 的操作均返回 `409`，不新增 `StatusEvent`。

## API 契约
除 D03 已实现的 `GET /health` 外，以下接口均为计划实现。Token 具体发放方式待确认。
| Method and path | Request schema | Response schema | 成功响应 | 失败响应 |
|---|---|---|---|---|
| `POST /login` | `{role, test_credential}` | `{access_token, token_type, role}` | `200` 测试会话 | `401` 无效；`422` 格式无效 |
| `POST /battles` | `{prompt, contestant_a_id, contestant_b_id}` | `{id, status, answers, error_type}` | `201` 匿名 A/B 答案 | `401`、`404`、`409`、`422`；模型失败为 `aborted` |
| `GET /battles/{id}` | 路径 `id` | `{id, status, answers, vote_count, required_votes, reveal}` | `200` 当前 battle | `401`、`404`；揭示前不返回身份 |
| `POST /battles/{id}/vote` | `{choice: A|B|draw}` | `{battle_id, choice, vote_count, required_votes, status}` | `200` 唯一投票 | `401`、`404`、`409`、`422` |
| `POST /battles/{id}/settle` | 空对象或无体 | `{battle_id, status, result, contestants, rating_changes}` | `200` 揭示并事务更新 ELO | `401`、`404`、`409` |
| `GET /leaderboard` | 无 | `{items: contestant ranking array}` | `200` 按 rating 降序 | `401`；空榜仍 `200` |

`401` 为认证失败，`404` 为资源不存在，`409` 为状态冲突/重复操作，`422` 为输入校验失败。错误不得回显凭证、Provider 原始错误或私有 endpoint。

## 数据模型
- `User`：`id`、`role`、`display_name`；不保存真实密码、API Key、Token 或支付信息。
- `Contestant`：`id`、`name`、非秘密 `adapter_key`、`rating`；初始 `1500`，最低 `100`。
- `Battle`：`id`、`prompt`、`status`、创建者、双方逻辑 id、答案、`error_type`、`required_votes`、`vote_count`、结果和评分字段；身份揭示前不出现在响应。
- `Vote`：`id`、`battle_id`、`user_id`、`choice`、时间；`(battle_id, user_id)` 唯一，choice 为 A/B/draw。
- `StatusEvent`：`id`、`battle_id`、`from_status`、`to_status`、`reason`、时间；合法迁移与当前状态同事务写入。

## ELO 规则
初始分 `1500`，`K = 32`，赛果为胜 `1`、负 `0`、平 `0.5`：
```text
expected_a = 1 / (1 + 10 ** ((rating_b - rating_a) / 400))
expected_b = 1 / (1 + 10 ** ((rating_a - rating_b) / 400))
new_a = max(100, half_up_round(rating_a + K * (score_a - expected_a)))
new_b = max(100, half_up_round(rating_b + K * (score_b - expected_b)))
```
先 half-up rounding，再应用下限，即 `new_a = max(100, rounded_new_a)`、`new_b = max(100, rounded_new_b)`。双方 `1500` 且 A 获胜时，`expected_a = 0.5`、`expected_b = 0.5`，固定结果为 `new_a = 1516`、`new_b = 1484`。

## 模型适配器契约
统一接口：`ask(contestant, prompt, timeout_seconds) -> ModelAnswer`。`ModelAnswer` 包含 `contestant_id`、`text`、`latency_ms`、`error_type`；错误类型仅为 `none`、`timeout`、`empty_response`、`provider_error`。适配器只返回受控错误，不泄露密钥、账号、余额、原始响应头或 Provider 堆栈。测试必须 mock，不依赖真实模型或在线服务。

## 安全、隐私与测试策略
揭示前只返回 A/B；仅 `voted` 可由 admin settle；仅 `scored` 可揭示身份和评分。日志、事件和证据不得记录 API Key、Token、密码、账号、支付信息、余额或私有 endpoint。修改、联网、安装、删除、提交、推送和发布遵循 `AGENTS.md` 人工确认规则。

领域测试不依赖外部服务；API 测试注入 fake storage 和 mock adapter；适配器测试覆盖成功、timeout、empty_response、provider_error；存储测试使用临时 SQLite；客户端测试验证匿名展示、投票、揭示和排行榜。新增测试均为后续计划，D07 仅运行现有 `pytest -q`。

## PRD / SPEC 可追踪性
| D06 requirement | D07 mapping | Planned verification |
|---|---|---|
| US-1 匿名比较与投票 | pairing、adapter、Battle、Vote | API、pairing、battle tests |
| US-2 揭晓与排名 | settle、ELO、scored、leaderboard | ELO、storage、client tests |
| 模型失败不计分 | 错误枚举、aborted、禁止结算 | adapter、battle、API 409 tests |
| 一次投票/结算 | 唯一约束、状态迁移、事务 | storage tests |
| 可测试错误路径 | 401/404/409/422 映射 | `pytest tests/test_api_contract.py` |

## 架构决策
- `docs/adr/ADR-001-elo-settlement.md`：管理员显式集中结算 ELO。
- `docs/adr/ADR-002-battle-status-history.md`：Battle 当前状态加合法迁移 `StatusEvent`。
以上均为后续计划约束；不代表业务已经实现。
