# GitHub 安全审计详细检查清单

## 1. 敏感信息扫描

### 1.1 API Key 检查
```bash
# 搜索常见 API Key 模式
grep -rn "apiKey\|api_key\|API_KEY" --include="*.js" --include="*.json" --include="*.py" --include="*.ts" --include="*.yaml" --include="*.yml" .
grep -rn "sk-[a-zA-Z0-9]\{20,\}" --include="*.js" --include="*.json" --include="*.py" .
grep -rn "Bearer [a-zA-Z0-9]\{20,\}" --include="*.js" --include="*.json" .
```

### 1.2 密码检查
```bash
grep -rn "password\|passwd\|pwd" --include="*.js" --include="*.json" --include="*.py" --include="*.env*" .
grep -rn "\"password\": \"" --include="*.json" .
```

### 1.3 私有密钥检查
```bash
find . -name "*.pem" -o -name "*.key" -o -name "*.crt" -o -name "*.cer" 2>/dev/null
grep -rn "BEGIN RSA PRIVATE KEY\|BEGIN PRIVATE KEY\|BEGIN EC PRIVATE KEY" .
```

### 1.4 Token 检查
```bash
grep -rn "token\|bearer\|auth" --include="*.js" --include="*.json" -i . | grep -v "//\|comment\|TODO"
grep -rn "ghp_\|github_pat_" --include="*.js" --include="*.json" .
```

## 2. .gitignore 检查

### 必需排除的文件
```bash
# 检查 .gitignore 内容
cat .gitignore

# 应包含以下行：
.env
.env.local
.env.*.local
data.json
*.local
node_modules/
vendor/
__pycache__/
*.pyc
.DS_Store
*.log
logs/
```

### 检查是否有文件被错误提交
```bash
git ls-files --cached .env
git ls-files --cached data.json
git ls-files --cached *.pem
```

## 3. 代码安全扫描

### 3.1 XSS 防护
```bash
# 检查是否有未转义的用户输入
grep -rn "innerHTML" --include="*.js" .
grep -rn "document.write" --include="*.js" .
grep -rn "eval(" --include="*.js" .
```

### 3.2 危险函数检查
```bash
# 检查动态函数执行
grep -rn "new Function(" --include="*.js" .
grep -rn "setTimeout.*string" --include="*.js" .
grep -rn "setInterval.*string" --include="*.js" .
```

### 3.3 输入验证
```bash
# 检查是否有输入验证
grep -rn "sanitize\|escape\|encode" --include="*.js" .
```

## 4. 依赖安全

### 4.1 npm 项目
```bash
npm audit
```

### 4.2 Python 项目
```bash
pip audit
```

### 4.3 检查已知漏洞
```bash
# 查看依赖版本
cat package.json | grep -A20 '"dependencies"'
pip freeze | head -30
```

## 5. 配置检查

### 5.1 环境变量
```bash
# 检查是否有硬编码配置
grep -rn "https://api\." --include="*.js" --include="*.py" .
grep -rn "baseUrl" --include="*.js" --include="*.py" .
```

### 5.2 第三方服务
```bash
# 检查是否暴露第三方服务信息
grep -rn "openai\|anthropic\|deepseek\|zhipu\|bigmodel" --include="*.js" --include="*.py" --include="*.md" -i .
```

## 6. README 和文档

### 6.1 检查文档中的敏感信息
```bash
grep -rn "sk-\|api_key\|password" README.md CONTRIBUTING.md CHANGELOG.md 2>/dev/null
```

### 6.2 示例配置
```bash
# 确保示例使用占位符
grep -rn "your-api-key\|placeholder\|xxx" --include="*.md" .
```

## 7. 提交历史检查

### 7.1 检查历史提交中的敏感信息
```bash
git log --all --oneline --grep="api\|key\|secret\|token" | head -20
git log --all -p -- "*.js" "*.json" "*.py" | grep -A5 -B5 "apiKey\|password\|token"
```

### 7.2 BFG Repo-Cleaner（如有泄露需清理）
```bash
# 安装 BFG
brew install bfg

# 清理敏感信息
bfg --delete-files .env
bfg --replace-text passwords.txt
```

## 8. 安全政策文档

### 8.1 必需文档
- [ ] SECURITY.md - 安全政策
- [ ] .gitignore - 正确的忽略规则
- [ ] README.md - 包含安全使用说明

### 8.2 可选文档
- [ ] CODE_OF_CONDUCT.md
- [ ] CONTRIBUTING.md
- [ ] CHANGELOG.md

## 9. 自动化检查脚本

```bash
#!/bin/bash
# security-check.sh

echo "=== GitHub 仓库安全审计 ==="
echo ""

# 检查敏感信息
echo "1. 扫描敏感信息..."
grep -rn "apiKey.*:.*\"sk-\|apiKey.*:.*'sk-" --include="*.js" --include="*.json" --include="*.py" . 2>/dev/null | grep -v "example\|template\|placeholder" && echo "⚠️ 发现硬编码 API Key!" || echo "✅ 无硬编码 API Key"

# 检查 .gitignore
echo ""
echo "2. 检查 .gitignore..."
if grep -q ".env" .gitignore; then
  echo "✅ .env 已在 .gitignore 中"
else
  echo "⚠️ .env 未在 .gitignore 中"
fi

# 检查 SECURITY.md
echo ""
echo "3. 检查 SECURITY.md..."
if [ -f "SECURITY.md" ]; then
  echo "✅ 存在 SECURITY.md"
else
  echo "⚠️ 缺少 SECURITY.md"
fi

echo ""
echo "=== 审计完成 ==="
```

## 10. 修复建议

| 问题 | 优先级 | 修复方法 |
|------|--------|----------|
| 硬编码 API Key | 🔴 高 | 移至 .env，加入 .gitignore |
| 泄露的历史提交 | 🔴 高 | 使用 BFG 清理，Force push |
| 缺少 .gitignore | 🟡 中 | 创建标准 .gitignore |
| 缺少 SECURITY.md | 🟢 低 | 添加标准安全政策模板 |
| 过时依赖 | 🟡 中 | 运行 npm audit/pip audit 更新 |
