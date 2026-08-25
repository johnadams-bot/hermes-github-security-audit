# README 语言切换模式

## 推荐方式：Markdown 链接

GitHub 会过滤掉所有 JavaScript，因此不能使用按钮切换。主流开源项目使用纯 Markdown 链接：

```markdown
> 🌐 **Languages**: [English](README_EN.md) | **中文**
```

或者在单个 README 中包含中英文内容，使用锚点链接：

```markdown
# 项目标题

> 🌐 **Languages**: [中文](#中文) | [English](#english)

<!-- 中文内容 -->

## 中文

[内容...]

<!-- English 内容 -->

## English

[Content...]
```

---

## 不推荐方式：JavaScript 按钮

❌ **不要使用** JavaScript 按钮，因为：
1. GitHub 过滤 `<script>` 标签
2. CSS 样式可能被覆盖
3. 不符合 GitHub 的渲染预期

错误示例：
```html
<button onclick="switchLang('en')">English</button>
<script>function switchLang() {...}</script>
```

---

## 实际案例

### DeerFlow-2.0
```markdown
English | 中文 | 日本語 | Français | Русский
```
纯文本链接，无样式。

### 主流项目推荐
```markdown
> 🌐 **Languages**: [English](README_EN.md) | **中文**
```
简洁清晰，符合用户习惯。
