# Contributing

欢迎贡献！你可以通过以下方式参与：

## 贡献方式

1. **提交模板优化**：改良 `template/` 中的目录结构、AGENTS.md 规则
2. **补充示例**：在 `examples/` 中放入你的真实使用案例
3. **完善文档**：修正 `docs/` 里的表述，或新增场景指南
4. **改进 Skill**：优化 `.claude/skills/compound-engineering/SKILL.md` 的提示词和 Schema

## 提交前检查

- 提示词变更必须有实际测试结果支撑
- 示例文件需脱敏（去掉个人敏感信息）
- 目录结构变更需同步更新 README 和 `template/`

## 开发方式

```bash
# 1. 在本地工作目录测试
cd ~/my-knowledge-base
# 修改 .claude/skills/compound-engineering/SKILL.md
# 用 Claude Code 测试：请用 compound-engineering 整理 xxx

# 2. 确认后提交 PR
```
