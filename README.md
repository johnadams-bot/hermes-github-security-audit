# Hermes GitHub Security Audit Skill

> 🌐 **Languages**: [English](README_EN.md) | **中文**

GitHub 仓库全面审计 Skill，支持多 Agent 使用。

## 功能

- 仓库结构规范化检查
- CI/CD 工作流配置
- 安全审计（敏感信息扫描）
- README 国际化
- Release 管理

## 安装

```bash
# 克隆仓库
git clone https://github.com/johnadams-bot/hermes-github-security-audit.git
cd hermes-github-security-audit

# 创建 symlink（选择你的 Agent）
ln -s $(pwd) ~/.hermes/skills/github/github-security-audit      # Hermes Agent
ln -s $(pwd) ~/.claude/skills/github-security-audit              # Claude Code
ln -s $(pwd) ~/.cursor/skills-cursor/github-security-audit       # Cursor
ln -s $(pwd) ~/.config/opencode/skills/github-security-audit     # OpenCode
ln -s $(pwd) ~/.codex/skills/github-security-audit               # Codex CLI
```

## 使用

### Hermes Agent
```
加载 github-security-audit skill
```

### Claude Code
```bash
claude
# 输入: "审计 GitHub 账户安全"
```

### Cursor
```
@github-security-audit 审计我的 GitHub 仓库
```

## 多 Agent 支持

| Agent | 路径 |
|-------|------|
| Hermes Agent | `~/.hermes/skills/github/github-security-audit/` |
| Claude Code | `~/.claude/skills/github-security-audit` |
| Cursor | `~/.cursor/skills-cursor/github-security-audit` |
| OpenCode | `~/.config/opencode/skills/github-security-audit` |
| Codex CLI | `~/.codex/skills/github-security-audit` |

## 文件结构

```
hermes-github-security-audit/
├── SKILL.md                    # 主文档
├── README.md                   # 项目说明
├── CHANGELOG.md                # 版本更新日志
├── references/
│   ├── SECURITY-template.md    # SECURITY.md 模板
│   ├── audit-checklist.md      # 详细检查清单
│   ├── readme-language-toggle.md  # 语言切换规范
│   └── readme-js-template.md   # JS 模板（废弃）
└── templates/
    ├── security-workflow.yml   # CI/CD 模板
    ├── gitignore-standard.txt  # 标准 .gitignore
    ├── LICENSE                 # MIT 许可证
    ├── CHANGELOG.md            # 更新日志模板
    ├── CONTRIBUTING.md         # 贡献指南
    ├── CODE_OF_CONDUCT.md      # 行为准则
    ├── .env.example            # 环境变量示例
    └── SECURITY.md             # 安全政策模板
```

## License

MIT
