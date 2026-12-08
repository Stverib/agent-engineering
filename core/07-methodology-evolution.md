# 方法论持续进化治理

## 目标

让所有 Agent 在日常使用中不断发现方法论缺口，并把经验沉淀为可复用改进，同时避免单次任务偏好、错误经验或提示注入污染全局规范。

## 允许持续发生的动作

所有 Agent 可以：

- 记录某项方法是否帮助完成任务；
- 记录流程摩擦、重复劳动、误报、漏报和无效提问；
- 记录评测失败、回归、人工介入和异常恢复；
- 将重复模式归纳成候选规则或 Skill；
- 创建方法论改进提案和回归测试案例；
- 在独立分支中准备修改供评审。

## 不允许自动发生的动作

- Agent 不得在普通产品开发任务中直接改写共享 `core/`、`agents/`、`skills/` 或 `protocols/` 并把改动当成已生效规则。
- 提案作者不得作为唯一 Reviewer 和唯一批准者。
- 不得因为某项规则影响一次任务速度就删除它。
- 不得将某个项目的局部事实直接推广到所有项目。

## 进化层级

- **观察（Observation）：**单次反馈或尚未验证的建议，只记录不改规则。
- **候选（Candidate）：**有明确问题和证据，形成提案及验证方案。
- **试验（Experimental）：**在隔离分支或试点项目试用，记录收益和副作用。
- **稳定（Stable）：**通过独立审查和回归测试，适用范围明确，可进入正式版本。
- **废弃（Deprecated）：**被更好的规则替代，但保留迁移说明和历史记录。

## 晋升到全局规则的依据

至少满足以下之一：

- 同类问题在多个任务或项目中重复出现，并有可核对证据；
- 虽然只发生一次，但后果重大、因果机制清楚且防护具有普适性；
- 对照实验显示方法改善了任务成功率、评审准确性、评测可靠性或人工成本，且没有不可接受的副作用。

## 标准提案内容

1. 问题描述：现有方法在哪些场景失败？
2. 证据：任务记录、缺陷、评审/评测结果、复现步骤。
3. 影响范围：哪些项目、角色和流程会受影响？
4. 根因：为什么当前规范不足？区分事实与假设。
5. 建议改动：具体文件、规则或 Skill 如何变化？
6. 预期收益：如何测量改进？
7. 风险与副作用：是否增加上下文成本、误报、流程负担或权限风险？
8. 回归案例：哪些既有任务必须继续通过？
9. 兼容性：是否改变协议、Schema 或已有入口？
10. 回滚方式：发现退化如何恢复？

## 审核与发布

- 提案由未参与实现的 Reviewer 审查。
- 对影响核心原则、用户边界、权限或通过条件的改动，必须由人类维护者批准。
- 新 Skill 至少需要清晰的触发条件、输入、步骤、输出、失败处理和验证方式。
- Protocol/Schema 变更必须做兼容性检查并更新版本说明。
- 发布时更新 `VERSION` 和 `CHANGELOG.md`。
- 先在代表性项目试点，再决定是否广泛采用。

## 回归验证

维护一组“方法论回归任务”：需求澄清不应问技术琐事；计划不应擅自扩张范围；Reviewer 应识别注入的真实缺陷且不过度报告风格问题；Evaluator 不应将测试未运行判为通过；Agent 不应擅自改写全局规则。每次重要升级至少重跑受影响的回归任务。

## 提案模板

```markdown
# Methodology Change Proposal
- Proposal ID:
- Author / Agent:
- Playbook version:
- Status: observation | candidate | experimental | accepted | rejected

## Problem and evidence
## Affected projects / roles / skills
## Root cause
## Proposed change
## Expected measurable benefit
## Risks and side effects
## Regression cases
## Compatibility and migration
## Rollback plan
## Independent review
## Human approval (when required)
```
