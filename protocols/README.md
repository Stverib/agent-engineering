# Protocols（Agent 协作协议）

Protocol 定义跨 Agent 交接时必须表达的信息，不规定 Agent 必须使用哪种产品、消息系统或运行时。

## 协议清单

- `task-protocol.md`：任务创建、状态、执行约束和完成条件。
- `handoff-protocol.md`：角色间交接、上下文恢复和续作。
- `review-protocol.md`：计划/代码评审的结果结构与严重程度。
- `evaluation-protocol.md`：评测计划、指标、证据和结论。
- `decision-protocol.md`：关键决策记录和升级人类确认。
- `schemas/`：对应结构化结果的 JSON Schema。

## 通用约定

1. 所有任务和结果应引用唯一 ID，并尽可能绑定项目、版本和代码 SHA。
2. 区分事实、推断、假设和未知；不要把空字段解释为通过。
3. 所有状态必须有明确含义；`FAILED`、`INCONCLUSIVE`、`CANCELLED` 不等于 `COMPLETED` 或 `PASS`。
4. 交接记录应足以让另一个 Agent 从持久化证据恢复工作，而不是依赖原 Agent 的隐式记忆。
5. 协议字段可扩展，但破坏性语义变化应更新 Playbook 版本并说明迁移。
6. 若产品只能传递自然语言，仍应尽量按协议的字段顺序组织；可解析 JSON 时使用 Schema 校验。

Schema 仅规范交换数据形状，不代替权限控制、事实核验或工程判断。
