# Hermes GitHub Security Audit Skill

> 🌐 **Languages**: [中文](README.md) | **English**

A comprehensive GitHub repository audit skill supporting multi-agent usage.

## Features

- Repository structure standardization check
- CI/CD workflow configuration
- Security audit (secret scanning)
- README internationalization
- Release management

## Installation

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

## Usage

### Hermes Agent
```
Load github-security-audit skill
```

### Claude Code
```bash
claude
# Input: "Audit GitHub account security"
```

### Cursor
```
@github-security-audit audit my GitHub repositories
```

## Multi-Agent Support

| Agent | Path |
|-------|------|
| Hermes Agent | `~/.hermes/skills/github/github-security-audit/` |
| Claude Code | `~/.claude/skills/github-security-audit` |
| Cursor | `~/.cursor/skills-cursor/github-security-audit` |
| OpenCode | `~/.config/opencode/skills/github-security-audit` |
| Codex CLI | `~/.codex/skills/github-security-audit` |

## File Structure

```
hermes-github-security-audit/
├── SKILL.md                    # Main documentation
├── README.md                   # Project description (Chinese)
├── README_EN.md                # Project description (English)
├── CHANGELOG.md                # Version history
├── LICENSE                     # MIT License
├── SECURITY.md                 # Security policy
├── .gitignore                  # Git ignore rules
├── references/                 # Reference documents
│   ├── SECURITY-template.md
│   ├── audit-checklist.md
│   ├── readme-language-toggle.md
│   └── readme-js-template.md
└── templates/                  # Template files
    ├── security-workflow.yml   # CI/CD security scan
    ├── gitignore-standard.txt
    ├── LICENSE
    ├── CHANGELOG.md
    ├── CONTRIBUTING.md
    ├── CODE_OF_CONDUCT.md
    ├── .env.example
    └── SECURITY.md
```

## Functions

### 1. Repository Structure Standardization
- ✅ Required files check (README, LICENSE, SECURITY.md, .gitignore)
- ✅ Recommended files check (CHANGELOG, CONTRIBUTING, CODE_OF_CONDUCT)
- ✅ Standardized file creation commands

### 2. CI/CD Configuration
- ✅ Security scan workflow (TruffleHog + npm/pip audit)
- ✅ Test workflow (multiple Python versions)
- ✅ Lint workflow

### 3. Security Audit
- ✅ Secret scanning (API Key, password, Token)
- ✅ .gitignore integrity check
- ✅ XSS vulnerability detection
- ✅ Commit history security check

### 4. README Internationalization
- ✅ Language toggle links (Markdown style)
- ✅ Chinese and English content support
- ✅ Badge and title standards

### 5. Release Management
- ✅ Semantic versioning standards
- ✅ Release notes template
- ✅ Automatic release creation

## Security Rating Standards

| Rating | Conditions |
|--------|------------|
| **A+** | No secrets + SECURITY.md + .gitignore + language toggle + CI/CD |
| **A** | No secrets + SECURITY.md + .gitignore |
| **B** | No secrets + SECURITY.md |
| **C** | Only placeholder keys |
| **D** | Potential risk configurations |
| **F** | Real API Key leak detected |

## Pitfalls

1. **Permission check**: Use `gh auth status` to confirm login status
2. **Path with spaces**: Use quotes to wrap paths with spaces
3. **Large repos**: Use `gh repo clone --depth 1` for faster cloning
4. **Chunked writing**: Split README > 8KB into multiple writes
5. **Release files**: Must provide complete file paths
6. **JavaScript doesn't work**: GitHub filters `<script>`, use Markdown links
7. **Test first**: Process 1-2 repos first before batch processing
8. **History**: Use BFG to clean sensitive info from commit history
9. **CI/CD config**: Ensure workflow syntax is correct
10. **Dependency security**: Run `npm audit` and `pip audit` regularly

## License

MIT

---

*Last updated: 2026-08-25*
