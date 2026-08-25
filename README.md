# 🛡️ Hermes GitHub Security Audit Skill

> 🌐 **Languages**: [English](README_EN.md) | 中文

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue" alt="Python">
  <img src="https://img.shields.io/badge/GitHub_Actions-SECURITY-green" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/License-MIT-yellow" alt="License">
  <img src="https://img.shields.io/badge/Agent-Support-orange" alt="Multi-Agent">
</p>

> 🔒 **一键审计 GitHub 仓库**：文件结构规范、CI/CD 配置、安全扫描、Release 管理，全部自动化。

支持多 Agent 使用：Hermes Agent · Claude Code · Cursor · OpenCode · Codex CLI

---

## ✨ 核心功能

| 功能 | 说明 | 状态 |
|------|------|------|
| 📁 **仓库结构规范** | 自动检查并创建必需文件 | ✅ |
| 🔧 **CI/CD 配置** | 安全扫描 + 测试 + Lint 工作流 | ✅ |
| 🔍 **安全审计** | 敏感信息扫描、XSS 检测 | ✅ |
| 🌍 **README 国际化** | 中英文切换链接 | ✅ |
| 📦 **Release 管理** | 语义化版本、自动创建 Release | ✅ |

---

## 🚀 快速开始

### 安装 Skill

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

### 使用 Skill

```bash
# Hermes Agent
加载 github-security-audit skill

# Claude Code
claude
# 输入: "审计 GitHub 账户安全"

# Cursor
@github-security-audit 审计我的 GitHub 仓库
```

---

## 📊 安全评级标准

| 评级 | 条件 |
|:----:|------|
| **🏆 A+** | 无敏感信息 + SECURITY.md + .gitignore + 语言切换 + CI/CD |
| **✅ A** | 无敏感信息 + SECURITY.md + .gitignore |
| **⚠️ B** | 无敏感信息 + SECURITY.md |
| **🔶 C** | 只有占位符密钥 |
| **🔴 D** | 有潜在风险配置 |
| **💀 F** | 发现真实 API Key 泄露 |

---

## 📁 文件结构

```
hermes-github-security-audit/
├── SKILL.md                    # 主文档 (544 行)
├── README.md                   # 项目说明 (中文)
├── README_EN.md                # 项目说明 (英文)
├── CHANGELOG.md                # 版本更新日志
├── LICENSE                     # MIT 许可证
├── SECURITY.md                 # 安全政策
├── .gitignore                  # Git 忽略规则
│
├── references/                 # 参考文档 (4 个)
│   ├── SECURITY-template.md
│   ├── audit-checklist.md
│   ├── readme-language-toggle.md
│   └── readme-js-template.md
│
└── templates/                  # 模板文件 (10 个)
    ├── security-workflow.yml   # CI/CD 安全扫描
    ├── gitignore-standard.txt
    ├── LICENSE
    ├── CHANGELOG.md
    ├── CONTRIBUTING.md
    ├── CODE_OF_CONDUCT.md
    ├── .env.example
    ├── SECURITY.md
    ├── README-beautified.md    # 美化版 README 模板
    └── README_EN-beautified.md # 美化版 README 模板 (英文)
```

---

## 🤖 多 Agent 支持

| Agent | 路径 | 图标 |
|-------|------|------|
| Hermes Agent | `~/.hermes/skills/github/github-security-audit/` | 🟢 |
| Claude Code | `~/.claude/skills/github-security-audit` | 🔵 |
| Cursor | `~/.cursor/skills-cursor/github-security-audit` | 🟡 |
| OpenCode | `~/.config/opencode/skills/github-security-audit` | 🟣 |
| Codex CLI | `~/.codex/skills/github-security-audit` | ⚫ |

---

## 🔒 安全审计范围

### 敏感信息检查
- ✅ 硬编码 API Key (`apiKey: "sk-xxx"`)
- ✅ 密码明文 (`password: "xxx"`)
- ✅ Bearer Token
- ✅ 私有密钥文件 (*.pem, *.key)
- ✅ 提交历史中的敏感信息

### .gitignore 检查
- ✅ .env 文件排除
- ✅ Python/Node 缓存目录
- ✅ IDE 配置文件
- ✅ OS 临时文件
- ✅ 日志文件

### 代码安全检查
- ✅ XSS 漏洞检测
- ✅ 危险函数扫描
- ✅ 输入验证检查

---

## ⚡ Pitfalls

1. **权限检查** - 使用 `gh auth status` 确认登录状态
2. **路径空格** - 使用引号包裹含空格的路径
3. **大仓库加速** - 使用 `gh repo clone --depth 1`
4. **分块写入** - README 超 8KB 时拆分写入
5. **Release 文件** - 必须提供完整文件路径
6. **JavaScript 不工作** - GitHub 过滤 `<script>`，必须用 Markdown 链接
7. **先试点再批量** - 首次使用先处理 1-2 个仓库验证流程
8. **历史记录** - 敏感信息一旦提交，需使用 BFG 清理历史
9. **CI/CD 配置** - 确保工作流语法正确，避免推送失败
10. **依赖安全** - 定期运行 `npm audit` 和 `pip audit`
11. **README 美化** - 使用徽章组、表格、Emoji 图标提升可读性

---

## 📦 Release 历史

| 版本 | 日期 | 说明 |
|------|------|------|
| [v1.1.0](https://github.com/johnadams-bot/hermes-github-security-audit/releases/tag/v1.1.0) | 2026-08-25 | README 美化更新 |
| [v1.0.0](https://github.com/johnadams-bot/hermes-github-security-audit/releases/tag/v1.0.0) | 2026-08-25 | 初始发布 |

---

## 📄 License

MIT License - See [LICENSE](LICENSE) for details.

---

<div align="center">

**Made with ❤️ by Agnes AI**

⭐ Star this repo if you find it helpful!

</div>
