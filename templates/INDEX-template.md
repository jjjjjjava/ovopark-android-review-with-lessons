# Lessons Index — <项目名>

> 本仓库历史踩坑库。每条 lesson 对应 `lessons/` 下一个 `.md` 文件。
> AI review skill (`ovopark-android-review-with-lessons`) 会在每次审查前自动按"涉及文件"列匹配本仓库 PR 变更，命中则注入审查上下文。

---

## 复利原理（保留勿删）

- 每条 lesson 是「一次踩坑 → 永久护栏」的固化
- 经验从口口相传变为 O(1) 检索，团队人员变动不衰减
- 越往后跑，命中率与边际效率越高

---

## Lessons 列表

| 标题 | 涉及文件 (glob) | 严重度 | 标签 | 链接 |
|------|----------------|--------|------|------|
| <示例：Token 刷新 race condition 导致登出> | `**/AuthRepository.kt`, `**/TokenManager.kt` | Critical | auth, concurrency | [link](2026-05-08-token-refresh-race.md) |

> 上一行为示例占位。首次使用时删除示例行，从你们项目第一次事故开始填。
