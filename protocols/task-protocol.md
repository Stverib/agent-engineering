# Task Protocol（任务协议）

## 目的

让不同 Agent 产品以一致方式接收任务、理解目标、报告状态并交付产物。

## 必备字段

- `task_id`：任务唯一标识。
- `project_id`：项目标识或仓库名称。
- `role`：执行角色。
- `objective`：任务目标，描述预期结果而不是只描述动作。
- `context_refs`：需求、计划、代码、报告等上下文引用。
- `constraints`：范围、禁止事项、依赖和权限边界。
- `acceptance`：完成条件和所需证据。
- `output_contract`：预期交付格式。

## 状态模型

- `PENDING`：已创建，尚未执行。
- `RUNNING`：正在执行。
- `WAITING_FOR_INPUT`：等待人类或外部依赖输入。
- `COMPLETED`：任务已完成并提交结果；不代表结果质量一定 PASS。
- `FAILED`：执行失败，未能正常交付。
- `CANCELLED`：任务被明确取消。
- `BLOCKED`：存在未解决阻塞条件。

任务执行状态与质量结论分开。例如任务可以 `COMPLETED`，但评测结论为 `FAIL`。

## 任务边界

Agent 应在任务开始时确认输入版本、工作区和权限；执行中若范围变化，必须通过 Decision Protocol 记录。任务结束时交付真实产物、证据和未解决事项。

## 任务拆分

子任务必须说明目标、输入、预期产物、依赖、责任角色和完成条件。不要为了多 Agent 而拆分；只有当可并行、专业能力不同或需要独立验证时才拆分。

## 幂等与重试

若外部系统重复发送同一任务，接收方应使用 `task_id` 或 `idempotency_key` 识别重复。重试必须记录原因和次数。不能对有副作用的操作盲目重试。

## Schema

结构化任务见 `schemas/task.schema.json`；通用 Agent 结果见 `schemas/agent-result.schema.json`。
