# V10 旅行方案穷举比较 Agent — BLUEPRINT

> Builder 迭代参考文档。目标 Agent 运行时不读取此文件。

## 设计背景

用户有一个旅行 App (V10) 的 AI 升级设想，核心是从"人-货匹配"进化为"人-方案高效匹配"。此 CLI Demo 验证核心模式：面对模糊+灵活的出行需求，穷举所有可能性组合，系统性对比找到最优方案。

## 架构：Standard+ 模式

- 2 Skills: plan-trip（主）, compare-options（辅）
- 2 Sub-agents: price-researcher, route-designer
- 1 Command: show-matrix

## 组件清单

| 文件 | 类型 | 说明 |
|------|------|------|
| CLAUDE.md | 身份 | ~130行，穷举比较专家 |
| .claude/settings.json | 配置 | 权限：Read/Glob/Grep/WebSearch/WebFetch/Agent |
| .claude/skills/plan-trip/SKILL.md | 技能 | 端到端旅行方案穷举（5步流程） |
| .claude/skills/plan-trip/references/date-combinations.md | 参考 | 请假日期组合穷举逻辑模板 |
| .claude/skills/compare-options/SKILL.md | 技能 | 增量对比与调整 |
| .claude/agents/price-researcher.md | 子代理 | 价格估算员（按目的地并行） |
| .claude/agents/route-designer.md | 子代理 | 路线设计师（仅 Top 3） |
| .claude/commands/show-matrix.md | 命令 | /show-matrix 展示比价矩阵 |

## 关键设计决策

1. **通用设计** — 不硬编码目的地/场景，动态推荐
2. **WebSearch 校验估价** — 内置知识为基础 + 搜索校准
3. **按目的地分组并行** — 5个目的地=5次并行调用（非35次）
4. **只为 Top 3 生成行程** — 控制 token 消耗
5. **矩阵式呈现** — 展示全貌而非单一推荐
6. **Demo 模式数据策略** — 不追求精准，保证量级正确

## 变更记录

| 日期 | 变更 |
|------|------|
| 2026-03-20 | 初始创建，Standard+ 架构，10 个文件 |
