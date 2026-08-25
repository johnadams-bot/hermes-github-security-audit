# README JavaScript 语言切换模板（已废弃）

> ⚠️ **此模板不推荐用于 GitHub README**
>
> GitHub 会过滤掉所有 `<script>` 标签，JavaScript 按钮无法工作。

## 为什么不工作

GitHub 的 Markdown 渲染器会：
1. 过滤掉所有 `<script>` 标签
2. 可能限制内联 CSS 样式
3. 不会执行任何 JavaScript 代码

## 正确做法

使用纯 Markdown 链接：

```markdown
> 🌐 **Languages**: [English](README_EN.md) | **中文**
```

或在同一文件中用锚点链接：

```markdown
> 🌐 **Languages**: [中文](#中文) | [English](#english)

## 中文
[中文内容]

## English
[English content]
```

## 参考案例

查看以下项目的 README 获取灵感：
- DeerFlow-2.0: 使用纯文本链接
- 主流开源项目: 使用 Markdown 链接 + 徽章
