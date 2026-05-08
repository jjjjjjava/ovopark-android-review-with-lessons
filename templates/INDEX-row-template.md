# INDEX.md 新增行模板

Step 6 生成草稿后，按下方格式在 `<repo>/lessons/INDEX.md` 表格末尾追加**一行**：

```
| {{title}} | {{involves-files-as-comma-list}} | {{severity}} | {{tags-as-comma-list}} | [link]({{filename}}) |
```

## 占位符替换规则

| 占位符 | 替换为 |
|--------|--------|
| `{{title}}` | 草稿 frontmatter 的 `title` 字段（一句话事故标题） |
| `{{involves-files-as-comma-list}}` | 草稿 `involves-files` 列表用 `, ` 拼接的字符串，每项用反引号包裹 |
| `{{severity}}` | 草稿 `severity` 字段值（Critical / High / Medium / Low） |
| `{{tags-as-comma-list}}` | 草稿 `tags` 列表用 `, ` 拼接；草稿待填时写 `<待填>` |
| `{{filename}}` | 仅文件名（不含 `lessons/` 前缀，例如 `2026-05-08-token-refresh-race.md`） |

## 示例

草稿 frontmatter:
```yaml
title: Token 刷新 race condition 导致登出
involves-files:
  - "**/AuthRepository.kt"
  - "**/TokenManager.kt"
severity: Critical
tags: [auth, concurrency]
```

文件名：`2026-05-08-token-refresh-race.md`

生成的 INDEX 行：
```
| Token 刷新 race condition 导致登出 | `**/AuthRepository.kt`, `**/TokenManager.kt` | Critical | auth, concurrency | [link](2026-05-08-token-refresh-race.md) |
```
