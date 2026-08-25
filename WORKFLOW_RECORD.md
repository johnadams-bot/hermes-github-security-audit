# Git Push 前 Fetch 集成 - 工作记录

**日期**: 2026-08-25  
**问题**: 推送时可能覆盖他人或自动提交的更改

---

## 🔍 问题描述

在推送修改到 GitHub 仓库时，如果没有先 fetch 远端最新更改，可能会：
1. 覆盖他人同时提交的更改
2. 覆盖平台自动生成的文档（如 SECURITY.md、README_EN.md）
3. 导致推送失败或需要 force push（危险操作）

---

## ✅ 解决方案

### 正确的推送流程

```bash
# 1. 克隆仓库
git clone https://github.com/johnadams-bot/hermes-github-security-audit.git
cd hermes-github-security-audit

# 2. 【关键】获取远端最新提交
git fetch origin

# 3. 检查远端是否有新提交
git log --oneline origin/main -3

# 4. 如果有新提交，先整合
if [ "$(git rev-list HEAD..origin/main --count)" -gt 0 ]; then
    git merge origin/main --no-edit
    # 或者: git rebase origin/main
fi

# 5. 进行本地修改
# ... 编辑文件 ...

# 6. 提交本地更改
git add .
git commit -m "docs: add new content"

# 7. 【关键】推送前再次 fetch
git fetch origin

# 8. 检查是否有新的远端提交
if [ "$(git rev-list HEAD..origin/main --count)" -gt 0 ]; then
    echo "⚠️ 发现远端有新提交，正在整合..."
    git merge origin/main --no-edit
fi

# 9. 推送
git push origin main
```

---

## 📋 关键命令速查

| 命令 | 用途 |
|------|------|
| `git fetch origin` | 获取远端最新提交（不合并） |
| `git pull origin main` | 获取并合并远端更改 |
| `git merge origin/main` | 合并指定分支 |
| `git rebase origin/main` | 变基到指定分支 |
| `git rev-list HEAD..origin/main --count` | 检查远端领先数 |
| `git rev-list origin/main..HEAD --count` | 检查本地领先数 |

---

## ⚠️ 常见错误

### 错误 1：直接 push
```bash
# ❌ 错误
git commit -m "my change"
git push origin main  # 可能失败或覆盖他人

# ✅ 正确
git commit -m "my change"
git fetch origin
git merge origin/main
git push origin main
```

### 错误 2：使用 force push
```bash
# ❌ 危险（除非确定要重置整个仓库）
git push --force origin main

# ✅ 正确
git fetch origin
git merge origin/main
git push origin main
```

---

## 🎯 最佳实践

1. **每次 push 前都执行 `git fetch origin`**
2. **检查 `git rev-list HEAD..origin/main --count` 是否大于 0**
3. **如果有远端新提交，先 merge 或 rebase**
4. **解决冲突后再 push**
5. **避免使用 force push**
6. **对于自动文档增强项目，更要养成 fetch 的习惯**

---

## 📚 相关文档

- [Skill 完整工作流](../SKILL.md)
- [GitHub 安全审计 Skill](https://github.com/johnadams-bot/hermes-github-security-audit)

---

**最后更新**: 2026-08-25
