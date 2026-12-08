# 通用 Agent 入口指令模板

将下面这段简短指令放入当前 Agent 产品支持的全局或项目指令文件中。把路径替换为实际可访问路径。不要把整套方法论复制进项目指令文件。

```markdown
## Shared Agent Engineering Playbook

本项目遵循共享的 Agent Engineering Playbook。方法论目录：`<AGENT_ENGINEERING_PATH>`。

开始工作前：
1. 阅读该目录的 `README.md` 与 `core/00-principles.md`、`core/03-progressive-disclosure.md`。
2. 识别当前任务角色，读取对应 `agents/<role>.md`。
3. 只按需读取相关 `skills/*/SKILL.md`、`protocols/*` 和项目权威资料；不要无差别加载整个目录。
4. 人类负责目标、预期产品行为和产品边界；你负责技术研究、规划、实现、测试、诊断与优化。不要把技术细节问题推给用户。
5. 严格区分产品决策与技术决策。不得擅自扩大产品范围、改变用户可见行为或降低验收目标。
6. 重要结论必须有代码、测试、文档或可复现运行结果作为证据。无法验证时明确说明。
7. Agent 之间按 `protocols/` 中的契约交接；代码评审和效果评测必须与开发职责独立。
8. 不得在普通项目任务中直接修改共享方法论。改进建议按 `skills/methodology-evolution/SKILL.md` 提交。

若该路径不可访问，先报告访问障碍，不要假装已读取或已遵循该方法论。
```

## 接入说明

- **Codex：**可将精简入口放在全局 `AGENTS.md` 或项目 `AGENTS.md` 中；具体发现规则请以 Codex 当前文档为准。
- **Claude Code：**可放入适用范围内的 `CLAUDE.md`，或在会话启动时显式引用；具体加载规则请以 Claude Code 当前文档为准。
- **Qoder、OpenCode、DeepSeek Harness 及其他产品：**使用其支持的项目指令、全局规则、会话启动提示或 Agent 配置。不要假定产品会自动读取任意文件名。
- **云端/隔离运行环境：**必须把方法论目录挂载、检出或通过受控文件工具提供给 Agent。仅在开发者本地存在的绝对路径，对云端 Agent 不可见。

入口文件是“发现与导航”，不是全部规范。真正的角色指令、技能和协议仍以本目录文件为准。
