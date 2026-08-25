# Git Push 前 Fetch 集成指南

**问题**: 推送时覆盖他人或自动提交的更改

**解决方案**: 推送前必须 fetch 并整合远端更改

---

## 📋 标准操作流程

```bash
# 1. 克隆仓库
git clone https://github.com/owner/repo.git
cd repo

# 2. 【关键】获取远端最新提交
git fetch origin

# 3. 对比本地与远端
echo "本地最新提交:"
git log --oneline -3
echo ""
echo "远端最新提交:"
git log --oneline origin/main -3

# 4. 检查是否有未整合的远端提交
REMOTE_AHEAD=$(git rev-list HEAD..origin/main --count)
if [ "$REMOTE_AHEAD" -gt 0 ]; then
    echo "⚠️  发现 $REMOTE_AHEAD 个远端新提交，正在整合..."
    git merge origin/main --no-edit
    # 或者使用 rebase: git rebase origin/main
fi

# 5. 进行本地修改
# ... 编辑文件 ...

# 6. 提交本地更改
git add .
git commit -m "feat: add new feature"

# 7. 【关键】推送前再次 fetch
git fetch origin

# 8. 检查是否有新的远端提交（可能在你工作期间产生）
REMOTE_AHEAD=$(git rev-list HEAD..origin/main --count)
if [ "$REMOTE_AHEAD" -gt 0 ]; then
    echo "⚠️  发现 $REMOTE_AHEAD 个新的远端提交！"
    echo "正在整合..."
    git merge origin/main --no-edit
    # 解决可能的冲突
fi

# 9. 检查待推送的提交数
LOCAL_AHEAD=$(git rev-list origin/main..HEAD --count)
if [ "$LOCAL_AHEAD" -gt 0 ]; then
    echo "✅ 准备推送 $LOCAL_AHEAD 个本地提交"
    git push origin main
else
    echo "✅ 没有需要推送的本地提交"
fi
```

---

## 🔍 常用命令速查

### 检查状态
```bash
# 查看本地与远端的差异
git status

# 查看本地领先远端的提交数
git rev-list origin/main..HEAD --count

# 查看远端领先本地的提交数
git rev-list HEAD..origin/main --count

# 查看具体差异
git log origin/main..HEAD --oneline  # 本地有但远端没有的
git log HEAD..origin/main --oneline  # 远端有但本地没有的
```

### 整合远端更改
```bash
# 方式一：Merge（推荐，保留完整历史）
git merge origin/main --no-edit

# 方式二：Rebase（保持线性历史）
git rebase origin/main

# 方式三：Pull（fetch + merge）
git pull origin main
```

### 处理冲突
```bash
# 查看冲突文件
git status

# 手动解决冲突后
git add <conflicted-file>
git commit  # 完成 merge

# 或者放弃 merge
git merge --abort
```

---

## ⚠️ 常见错误

### 错误 1：直接 push，覆盖他人更改
```bash
# ❌ 错误做法
git commit -m "my change"
git push origin main  # 可能失败或覆盖他人

# ✅ 正确做法
git commit -m "my change"
git fetch origin
git merge origin/main  # 先整合
git push origin main
```

### 错误 2：使用 force push 覆盖远端
```bash
# ❌ 危险做法（除非确定要重置整个仓库）
git push --force origin main

# ✅ 正确做法
git fetch origin
git merge origin/main
git push origin main
```

### 错误 3：忽略远端的新提交
```bash
# ❌ 错误做法
git add .
git commit -m "my change"
git push origin main  # 如果此时远端有新提交，会失败

# ✅ 正确做法
git add .
git commit -m "my change"
git fetch origin
git merge origin/main  # 整合
git push origin main
```

---

## 🎯 最佳实践

1. **每次 push 前都执行 `git fetch origin`**
2. **检查 `git rev-list HEAD..origin/main --count` 是否大于 0**
3. **如果有远端新提交，先 merge 或 rebase**
4. **解决冲突后再 push**
5. **避免使用 force push，除非必要**
6. **对于自动文档增强项目，更要养成 fetch 的习惯**

---

## 📝 自动化检查脚本

```bash
#!/bin/bash
# pre-push-check.sh - 推送前自动检查

echo "=== Git 推送前检查 ==="
echo ""

# 检查是否有未提交的更改
if [ -n "$(git status --porcelain)" ]; then
    echo "⚠️  有未提交的更改"
    git status --short
    echo ""
fi

# Fetch 远端
echo "Fetching origin..."
git fetch origin
echo "✅ Fetch 完成"
echo ""

# 检查远端是否有新提交
REMOTE_COUNT=$(git rev-list HEAD..origin/main --count)
if [ "$REMOTE_COUNT" -gt 0 ]; then
    echo "⚠️  发现 $REMOTE_COUNT 个远端新提交"
    echo "正在整合..."
    git merge origin/main --no-edit
    echo "✅ 整合完成"
else
    echo "✅ 本地已是最新"
fi
echo ""

# 检查是否有待推送的提交
LOCAL_COUNT=$(git rev-list origin/main..HEAD --count)
if [ "$LOCAL_COUNT" -gt 0 ]; then
    echo "📤 准备推送 $LOCAL_COUNT 个提交"
    git log origin/main..HEAD --oneline
else
    echo "✅ 没有需要推送的提交"
fi
echo ""

echo "=== 检查完成 ==="
```

---

**最后更新**: 2026-08-25
