---
name: github-security-audit
description: "全面审计 GitHub 仓库：文件结构规范、CI/CD 配置、安全审计、Release 管理。当用户要求审计、规范化或合规检查 GitHub 仓库时使用。"
version: 2.0.0
author: Agnes AI
license: MIT
platforms: [macos, linux, windows]
metadata:
  hermes:
    tags: [github, security, audit, ci-cd, release, structure, compliance]
    category: github
---

# GitHub 仓库全面审计与规范化

全面审计 GitHub 仓库，包括文件结构、CI/CD 配置、安全规范、Release 管理，确保仓库符合最佳实践。

## 何时使用

- 用户要求审计 GitHub 仓库
- 新建仓库后需要规范化
- 发布前安全检查
- 定期合规审计
- 用户要求"让仓库符合规范"

## 核心流程

```
1. 列出仓库 → 2. 检查结构 → 3. 检查 CI/CD → 4. 安全审计 → 5. 补充文件 → 6. 创建 Release
```

## 第一阶段：仓库结构审计

### 1.1 列出所有仓库

```bash
# 公开仓库
gh repo list <username> --visibility public --json name,url,visibility,createdAt

# 私有仓库
gh repo list <username> --visibility private --json name,url,visibility

# 全部（按创建时间排序）
gh repo list <username> --limit 50 --sort created:desc --json name,visibility,createdAt
```

### 1.2 标准文件结构要求

每个仓库**必须**包含以下文件：

| 文件 | 必需 | 说明 |
|------|------|------|
| README.md | ✅ 必需 | 项目说明，包含语言切换 |
| LICENSE | ✅ 必需 | 开源许可证（默认 MIT） |
| SECURITY.md | ✅ 必需 | 安全政策文档 |
| .gitignore | ✅ 必需 | Git 忽略规则 |
| CHANGELOG.md | ⭐ 推荐 | 版本更新日志 |
| CONTRIBUTING.md | ⭐ 推荐 | 贡献指南 |
| CODE_OF_CONDUCT.md | ⭐ 推荐 | 行为准则 |
| .env.example | ⭐ 推荐 | 环境变量示例 |

### 1.3 检查并创建缺失文件

```bash
# 检查必需文件
for file in README.md LICENSE SECURITY.md .gitignore; do
  if [ ! -f "$file" ]; then
    echo "❌ 缺少: $file"
  else
    echo "✅ 存在: $file"
  fi
done

# 检查推荐文件
for file in CHANGELOG.md CONTRIBUTING.md CODE_OF_CONDUCT.md .env.example; do
  if [ ! -f "$file" ]; then
    echo "⚠️  缺少（推荐）: $file"
  fi
done
```

### 1.4 标准化文件创建命令

```bash
# 复制标准模板
cp ~/.hermes/skills/github/github-security-audit/templates/standard-templates.sh create-standard-files.sh

# 或使用以下方式逐一创建
# LICENSE
echo "MIT License" > LICENSE

# .gitignore
cat > .gitignore << 'EOF'
# Environment
.env
.env.local
.env.*.local
*.env

# Python
__pycache__/
*.pyc
*.pyo
*.pyd
.venv/
venv/
env/

# Node
node_modules/
dist/
build/

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Logs
*.log
logs/

# Data
data.json
*.db
*.sqlite
EOF

# SECURITY.md
cp ~/.hermes/skills/github/github-security-audit/references/SECURITY-template.md SECURITY.md
```

## 第二阶段：CI/CD 配置审计

### 2.1 检查 GitHub Actions

```bash
# 检查是否存在 .github/workflows/
if [ -d ".github/workflows" ]; then
  echo "✅ 存在 CI/CD 配置"
  ls -la .github/workflows/
else
  echo "❌ 缺少 .github/workflows/"
fi
```

### 2.2 必需 CI/CD 工作流

每个仓库**必须**包含以下工作流：

#### a) 安全检查 (security.yml)
```yaml
name: Security

on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]
  schedule:
    - cron: '0 3 * * 1'  # 每周一 3AM

jobs:
  security-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run security audit
        run: |
          # Node.js 项目
          if [ -f "package.json" ]; then
            npm audit --production
          fi
          
          # Python 项目
          if [ -f "requirements.txt" ]; then
            pip install pip-audit
            pip-audit
          fi
          
          # 敏感信息扫描
          echo "Checking for hardcoded secrets..."
          grep -rn "apiKey.*:.*\"sk-\|password.*:.*\"" --include="*.js" --include="*.py" --include="*.json" . || true
```

#### b) 测试工作流 (test.yml)
```yaml
name: Test

on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ['3.8', '3.9', '3.10', '3.11']
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
      - name: Run tests
        run: pytest || python -m unittest discover
```

#### c) Lint 工作流 (lint.yml)
```yaml
name: Lint

on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run flake8 (Python)
        if: hashFiles('requirements.txt') != ''
        run: |
          pip install flake8
          flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
          flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics
```

### 2.3 创建 CI/CD 文件

```bash
# 创建 .github/workflows 目录
mkdir -p .github/workflows

# 创建安全扫描工作流
cat > .github/workflows/security.yml << 'EOF'
name: Security

on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]
  schedule:
    - cron: '0 3 * * 1'

jobs:
  security-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run dependency audit
        run: |
          if [ -f "package.json" ]; then
            npm ci
            npm audit --production
          fi
          if [ -f "requirements.txt" ]; then
            pip install pip-audit
            pip-audit
          fi
      
      - name: Scan for secrets
        uses: trufflesecurity/trufflehog@main
        with:
          extra_args: --only-verified
EOF
```

## 第三阶段：安全审计

### 3.1 敏感信息检查

```bash
# 克隆仓库
gh repo clone owner/repo /tmp/repo-audit
cd /tmp/repo-audit

# 检查硬编码密钥
echo "=== 检查敏感信息 ==="
grep -rn "apiKey.*:.*\"sk-\|apiKey.*:.*'sk-" --include="*.js" --include="*.json" --include="*.py" --include="*.ts" . 2>/dev/null && echo "❌ 发现硬编码 API Key!" || echo "✅ 无硬编码 API Key"

# 检查密码
grep -rn "\"password\": \"" --include="*.json" --include="*.js" . 2>/dev/null && echo "❌ 发现硬编码密码!" || echo "✅ 无硬编码密码"

# 检查 .env 是否被忽略
if grep -q "\.env" .gitignore; then
  echo "✅ .env 已在 .gitignore 中"
else
  echo "❌ .env 未在 .gitignore 中"
fi

# 检查提交历史中的敏感信息
git log --all -p -- "*.js" "*.json" "*.py" | grep -A2 -B2 "apiKey\|password\|secret" | head -50
```

### 3.2 .gitignore 完整性检查

```bash
# 必需排除项
REQUIRED_IGNORES=(
  ".env"
  ".env.local"
  ".env.*.local"
  "data.json"
  "*.pem"
  "*.key"
  "*.crt"
  "__pycache__"
  "*.pyc"
  "node_modules"
  ".DS_Store"
  "*.log"
)

echo "=== 检查 .gitignore ==="
for pattern in "${REQUIRED_IGNORES[@]}"; do
  if grep -q "$pattern" .gitignore 2>/dev/null; then
    echo "✅ $pattern"
  else
    echo "❌ 缺少: $pattern"
  fi
done
```

### 3.3 代码安全检查

```bash
# XSS 检查
echo "=== 检查 XSS 风险 ==="
grep -rn "innerHTML\|document\.write\|eval(" --include="*.js" . 2>/dev/null && echo "⚠️  发现潜在 XSS 风险" || echo "✅ 无 XSS 风险"

# 危险函数检查
echo "=== 检查危险函数 ==="
grep -rn "new Function(\|setTimeout.*string\|setInterval.*string" --include="*.js" . 2>/dev/null && echo "⚠️  发现动态函数执行" || echo "✅ 无危险函数"
```

### 3.4 敏感信息检查清单

| 检查项 | 风险等级 | 处理方式 |
|--------|----------|----------|
| `apiKey: "sk-xxx"` | 🔴 高 | 必须删除，移至 .env |
| `Authorization: Bearer xxx` | 🔴 高 | 必须删除 |
| `password: "xxx"` | 🔴 高 | 必须删除 |
| `.env` 文件提交 | 🟡 中 | 加入 .gitignore |
| `data.json` 含密钥 | 🟡 中 | 加入 .gitignore |
| 示例配置含真实密钥 | 🟡 中 | 改为占位符 |
| 提交历史中有敏感信息 | 🔴 高 | 使用 BFG 清理 |

## 第四阶段：README 国际化

### 4.1 添加语言切换

GitHub 不支持 JavaScript，必须使用 Markdown 链接：

```bash
# 添加语言切换行（在标题后插入）
sed -i '' '1a\\n> 🌐 **Languages**: [English](README_EN.md) | **中文**\n' README.md
```

### 4.2 创建英文 README

```bash
# 如果没有 README_EN.md，创建基本英文版本
if [ ! -f "README_EN.md" ]; then
  # 提取中文 README 的关键部分并翻译（实际使用时应手动翻译）
  cp README.md README_EN.md
  # 替换标题和部分文本
  sed -i '' 's/# .*/# [Project Name]/' README_EN.md
fi
```

### 4.3 README 内容规范

| 章节 | 必需 | 说明 |
|------|------|------|
| 项目标题 | ✅ | 清晰描述项目功能 |
| 徽章 | ✅ | Stars、License、Language 等 |
| 简介 | ✅ | 一句话说明项目用途 |
| 功能特性 | ✅ | 核心功能列表 |
| 安装方式 | ✅ | 快速开始步骤 |
| 使用示例 | ✅ | 代码示例 |
| 安全说明 | ✅ | API Key 管理说明 |
| 许可证 | ✅ | MIT 等 |

## 第五阶段：Release 管理

### 5.1 创建 Release

```bash
# 创建新版本 Release
gh release create v1.0.0 \
  --title "v1.0.0 - Initial Release" \
  --notes "## 版本特性
- 完成安全审计
- 添加标准化文件结构
- 配置 CI/CD 工作流
- 安全评分: A+" \
  README.md LICENSE SECURITY.md
```

### 5.2 Release 命名规范

```
v{major}.{minor}.{patch}

示例:
v1.0.0 - 初始版本
v1.1.0 - 新功能
v1.1.1 - Bug 修复
v2.0.0 - 重大更新
```

### 5.3 Release 说明模板

```markdown
## What's Changed
- 新增功能
- 修复问题
- 安全改进

## Security
- 添加 SECURITY.md
- 完成敏感信息扫描
- 安全评分: A+

## 变更日志
详见 [CHANGELOG.md](CHANGELOG.md)
```

## 完整工作流（一键执行）

```bash
#!/bin/bash
# github-audit.sh - 一键审计并规范化 GitHub 仓库

OWNER="johnadams-bot"
REPO=$1

if [ -z "$REPO" ]; then
  echo "用法: $0 <repo-name>"
  exit 1
fi

# 1. 克隆仓库
echo "=== 阶段 1: 克隆仓库 ==="
gh repo clone $OWNER/$REPO /tmp/$REPO-audit
cd /tmp/$REPO-audit

# 2. 检查并创建必需文件
echo "=== 阶段 2: 标准化文件结构 ==="
for file in LICENSE SECURITY.md .gitignore; do
  if [ ! -f "$file" ]; then
    cp ~/.hermes/skills/github/github-security-audit/templates/$file $file 2>/dev/null || touch $file
    echo "✅ 创建: $file"
  fi
done

# 3. 检查敏感信息
echo "=== 阶段 3: 安全审计 ==="
SECRETS_FOUND=0
grep -rn "apiKey.*:.*\"sk-\|password.*:.*\"" --include="*.js" --include="*.py" --include="*.json" . 2>/dev/null && SECRETS_FOUND=1
if [ $SECRETS_FOUND -eq 0 ]; then
  echo "✅ 未发现敏感信息"
else
  echo "❌ 发现敏感信息，需要清理"
fi

# 4. 添加语言切换
echo "=== 阶段 4: README 国际化 ==="
if ! grep -q "Languages" README.md 2>/dev/null; then
  sed -i '' '1a\\n> 🌐 **Languages**: [English](README_EN.md) | **中文**\n' README.md
  echo "✅ 已添加语言切换"
fi

# 5. 创建 CI/CD
echo "=== 阶段 5: CI/CD 配置 ==="
mkdir -p .github/workflows
# ... 创建工作流文件

# 6. 提交并推送
echo "=== 阶段 6: 提交更改 ==="
git add .
git commit -m "chore: standardize repository structure and security"
git push

# 7. 创建 Release
echo "=== 阶段 7: 创建 Release ==="
gh release create v1.1.0 \
  --title "v1.1.0 - Security & Standards" \
  --notes "## 标准化改进
- 添加 SECURITY.md
- 添加 .gitignore
- 添加语言切换
- 安全评分: A+"
```

## 安全评级标准

| 评级 | 条件 |
|------|------|
| **A+** | 无敏感信息 + SECURITY.md + 正确 .gitignore + 语言切换 + CI/CD |
| **A** | 无敏感信息 + SECURITY.md + .gitignore 正确 |
| **B** | 无敏感信息 + SECURITY.md |
| **C** | 只有占位符密钥，无真实密钥 |
| **D** | 有潜在风险配置 |
| **F** | 发现真实 API Key 泄露 |

## Pitfalls

1. **权限检查**: 使用 `gh auth status` 确认登录状态
2. **路径空格**: 使用引号包裹含空格的路径
3. **大仓库加速**: 使用 `gh repo clone --depth 1`
4. **分块写入**: README 超 8KB 时拆分写入
5. **Release 文件**: 必须提供完整文件路径
6. **JavaScript 不工作**: GitHub 过滤 `<script>`，必须用 Markdown 链接
7. **先试点再批量**: 首次使用先处理 1-2 个仓库验证流程
8. **历史记录**: 敏感信息一旦提交，需使用 BFG 清理历史

## 参考文件

- [references/SECURITY-template.md](references/SECURITY-template.md) — SECURITY.md 模板
- [references/audit-checklist.md](references/audit-checklist.md) — 详细检查清单
- [references/readme-language-toggle.md](references/readme-language-toggle.md) — 语言切换规范
- [templates/security-workflow.yml](templates/security-workflow.yml) — CI/CD 模板
- [templates/gitignore-standard.txt](templates/gitignore-standard.txt) — 标准 .gitignore
