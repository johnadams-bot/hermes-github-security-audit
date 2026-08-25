# 🛡️ Hermes GitHub Security Audit Skill

> 🌐 **Languages**: 中文 | **[English](README_EN.md)**

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue" alt="Python">
  <img src="https://img.shields.io/badge/GitHub_Actions-SECURITY-green" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/License-MIT-yellow" alt="License">
  <img src="https://img.shields.io/badge/Agent-Support-orange" alt="Multi-Agent">
</p>

> 🔒 **One-click GitHub repository audit**: File structure standards, CI/CD configuration, security scanning, and Release management - all automated.

Supports multi-agent usage: Hermes Agent · Claude Code · Cursor · OpenCode · Codex CLI

---

## ✨ Core Features

| Feature | Description | Status |
|---------|-------------|--------|
| 📁 **Repo Structure** | Auto-check and create required files | ✅ |
| 🔧 **CI/CD Config** | Security scan + Test + Lint workflows | ✅ |
| 🔍 **Security Audit** | Secret scanning, XSS detection | ✅ |
| 🌍 **README i18n** | Chinese/English toggle links | ✅ |
| 📦 **Release Mgmt** | Semantic versioning, auto release creation | ✅ |

---

## 🚀 Quick Start

### Install Skill

```bash
# Clone repository
git clone https://github.com/johnadams-bot/hermes-github-security-audit.git
cd hermes-github-security-audit

# Create symlink (choose your agent)
ln -s $(pwd) ~/.hermes/skills/github/github-security-audit      # Hermes Agent
ln -s $(pwd) ~/.claude/skills/github-security-audit              # Claude Code
ln -s $(pwd) ~/.cursor/skills-cursor/github-security-audit       # Cursor
ln -s $(pwd) ~/.config/opencode/skills/github-security-audit     # OpenCode
ln -s $(pwd) ~/.codex/skills/github-security-audit               # Codex CLI
```

### Usage

```bash
# Hermes Agent
Load github-security-audit skill

# Claude Code
claude
# Input: "Audit GitHub account security"

# Cursor
@github-security-audit audit my GitHub repositories
```

---

## 📊 Security Rating Standards

| Rating | Conditions |
|:------:|------------|
| **🏆 A+** | No secrets + SECURITY.md + .gitignore + language toggle + CI/CD |
| **✅ A** | No secrets + SECURITY.md + .gitignore |
| **⚠️ B** | No secrets + SECURITY.md |
| **🔶 C** | Only placeholder keys |
| **🔴 D** | Potential risk configurations |
| **💀 F** | Real API Key leak detected |

---

## 📁 File Structure

```
hermes-github-security-audit/
├── 📄 SKILL.md                    # Main documentation (544 lines)
├── 📖 README.md                   # Project description (Chinese)
├── 📖 README_EN.md                # Project description (English)
├── 📝 CHANGELOG.md                # Version history
├── ⚖️ LICENSE                     # MIT License
├── 🔒 SECURITY.md                 # Security policy
├── 🚫 .gitignore                  # Git ignore rules
│
├── 📚 references/                 # Reference documents (4 files)
│   ├── SECURITY-template.md
│   ├── audit-checklist.md
│   ├── readme-language-toggle.md
│   └── readme-js-template.md
│
└── 📋 templates/                  # Template files (8 files)
    ├── security-workflow.yml      # CI/CD security scan
    ├── gitignore-standard.txt
    ├── LICENSE
    ├── CHANGELOG.md
    ├── CONTRIBUTING.md
    ├── CODE_OF_CONDUCT.md
    ├── .env.example
    └── SECURITY.md
```

---

## 🤖 Multi-Agent Support

| Agent | Path | Icon |
|-------|------|------|
| Hermes Agent | `~/.hermes/skills/github/github-security-audit/` | 🟢 |
| Claude Code | `~/.claude/skills/github-security-audit` | 🔵 |
| Cursor | `~/.cursor/skills-cursor/github-security-audit` | 🟡 |
| OpenCode | `~/.config/opencode/skills/github-security-audit` | 🟣 |
| Codex CLI | `~/.codex/skills/github-security-audit` | ⚫ |

---

## 🔒 Security Audit Scope

### Secret Scanning
- ✅ Hardcoded API Keys (`apiKey: "sk-xxx"`)
- ✅ Plain text passwords (`password: "xxx"`)
- ✅ Bearer Tokens
- ✅ Private key files (*.pem, *.key)
- ✅ Sensitive info in commit history

### .gitignore Check
- ✅ .env file exclusion
- ✅ Python/Node cache directories
- ✅ IDE configuration files
- ✅ OS temporary files
- ✅ Log files

### Code Security
- ✅ XSS vulnerability detection
- ✅ Dangerous function scanning
- ✅ Input validation check

---

## ⚡ Pitfalls

1. **Permission check** - Use `gh auth status` to confirm login status
2. **Path with spaces** - Use quotes to wrap paths with spaces
3. **Large repos** - Use `gh repo clone --depth 1` for faster cloning
4. **Chunked writing** - Split README > 8KB into multiple writes
5. **Release files** - Must provide complete file paths
6. **JavaScript doesn't work** - GitHub filters `<script>`, use Markdown links
7. **Test first** - Process 1-2 repos first before batch processing
8. **History** - Use BFG to clean sensitive info from commit history
9. **CI/CD config** - Ensure workflow syntax is correct
10. **Dependency security** - Run `npm audit` and `pip audit` regularly

---

## 📦 Release History

| Version | Date | Description |
|---------|------|-------------|
| [v1.0.0](https://github.com/johnadams-bot/hermes-github-security-audit/releases/tag/v1.0.0) | 2026-08-25 | Initial release with full audit features |

---

## 📄 License

MIT License - See [LICENSE](LICENSE) for details.

---

<div align="center">

**Made with ❤️ by Agnes AI**

⭐ Star this repo if you find it helpful!

</div>
