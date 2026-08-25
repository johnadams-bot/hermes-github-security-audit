# GitHub Security Audit Skill - 版本更新日志

## v2.0.0 (2026-08-25)

### 新增功能
- 全面仓库结构规范检查
- CI/CD 工作流配置（security.yml, test.yml, lint.yml）
- Release 管理规范
- 标准化模板文件

### 新增模板
- `templates/security-workflow.yml` - 安全扫描工作流
- `templates/gitignore-standard.txt` - 标准 .gitignore
- `templates/LICENSE` - MIT 许可证
- `templates/CHANGELOG.md` - 更新日志模板
- `templates/CONTRIBUTING.md` - 贡献指南
- `templates/CODE_OF_CONDUCT.md` - 行为准则
- `templates/.env.example` - 环境变量示例
- `templates/SECURITY.md` - 安全政策模板

### 改进
- 扩充 Pitfalls 从 7 条到 10 条
- 添加完整工作流脚本
- 明确评级标准（A+ 需要 CI/CD）

### 多 Agent 支持
- Hermes Agent (原始)
- Claude Code (symlink)
- Cursor (symlink)
- OpenCode (symlink)
- Codex CLI (symlink)

---

## v1.0.0 (2026-08-25)

### 初始版本
- 安全审计流程
- 敏感信息检查
- SECURITY.md 添加
- README 语言切换
