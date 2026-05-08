---
name: ovopark-android-review-with-lessons
description: 继承自 reviewing-changes 的 Android 代码审查 skill（覆盖 MVVM/Compose/Hilt/Gradle 多类型审查），在原流程基础上增加项目级 lessons/ 教训库的闭环机制——审查前按变更文件路径从 lessons/INDEX.md 精匹配命中历史踩坑教训并注入审查上下文，审查后必问是否沉淀新教训。Triggered by "review PR", "review changes", "review this code", "check this code", "Android review", code review requests on Kotlin/ViewModel/Composable/Repository/Gradle files, or any time someone asks to look at a diff, PR, or code changes in an Ovopark Android project.
metadata:
  author: panruiqi
  contact:
    email: panruiqi@ovopark.com
    employee-id: "01404"
  github: https://github.com/jjjjjjava/ovopark-android-review-with-lessons
  version: 0.1.1
  based-on: reviewing-changes (Bitwarden Android)
---

# Ovopark Android Review with Lessons

This skill extends `reviewing-changes` (Android code review for Bitwarden Android) with two **HARD GATES** that wrap the original 5-step review flow:

- **Step 0 — 历史教训检索**：审查前从项目 `lessons/INDEX.md` 精匹配历史踩坑，注入审查上下文。
- **Step 6 — 沉淀决策**：审查后必问 Critical/High 问题是否沉淀为新 lesson。

两道关卡是**强制的**——执行/跳过都必须在 review 报告中留下文字痕迹，不允许静默绕过。这是"AI review + 经验复利"模型的核心保障。

## Instructions

**IMPORTANT**: Work systematically through each step before providing feedback. Each checklist file includes structured thinking guidance for its review passes. Step 0 and Step 6 are **mandatory hard gates** — see `lessons-protocol.md` for detailed behavior specifications.

### Step 0: Retrieve Project Lessons (HARD GATE)

执行顺序：在 Step 1 之前。无论后续步骤是否需要详细 PR 信息，本步必须先跑。详细规范见 `lessons-protocol.md`。

1. 拿到本次 PR/diff 的变更文件路径列表（通过 `git diff` 或 GitHub MCP）。
2. 检查 `<repo>/lessons/INDEX.md` 是否存在：
   - **不存在** → 在最终 review 报告顶部写一行：
     `ℹ️ 本仓库 lessons/ 未初始化（建议事故复盘后用 templates/INDEX-template.md 初始化）`
     然后跳到 Step 1。
   - **存在** → 继续。
3. 解析 INDEX.md 表格的 `涉及文件 (glob)` 列。
4. 对每条 lesson，把 `涉及文件` 列与 PR 变更做 glob 匹配（支持 `**/*Repository.kt`、`ViewModel/*.kt` 这类模式）。
5. 命中条目 → 读取该 lesson `.md` 全文 → 加入审查上下文。
6. **glob 命中数为 0 时，必须执行语义近失兜底**（v0.1.1 新增）：
   - 读取 INDEX.md 中**所有** lesson 的 title + tags 列
   - 对当前 PR 变更的语义（变更文件名 / 变更类型 / 涉及业务动词）做一次轻量语义匹配
   - 若发现疑似同模式 lesson（标题/标签语义重叠），在报告中标记为 **「⚠️ 配置层近失（near-miss）」**
   - 同时建议沉淀者把该 lesson 的 `involves-files` glob 改宽以覆盖本次模式
   - 详见 `lessons-protocol.md` §6
7. 在最终 review 报告的**第一节**强制输出 `⚠️ 历史教训命中`：
   - 命中：每条一行，格式 `[严重度] 标题 — 一句话提醒 (链接)`
   - 未命中但有近失：写 `已检索 N 条 lesson，0 条 glob 命中；但发现 M 条配置层近失（详见下方）`，并列出近失条目
   - 未命中且无近失：写一行 `已检索 N 条 lesson，0 条命中`
   - lessons/ 缺失：写第 2 步的提示

该节即使是"0 条命中"也必须出现，作为执行痕迹。

### Step 1: Retrieve Additional Details

Retrieve any additional information linked to the pull request using available tools (JIRA MCP, GitHub API).

If pull request title and message do not provide enough context, request additional details from the reviewer:
- Link a JIRA ticket
- Associate a GitHub issue
- Link to another pull request
- Add more detail to the PR title or body

**Android metadata checks** — flag as ❓ if any of these are missing:
- PR includes `*Screen.kt` or Composable changes but has no screenshots
- PR adds new `ViewModel` or `Repository` but has no test plan or test file changes

### Step 2: Detect Change Type with Android Refinements

Use the base change type detection from the agent, with Android-specific refinements:

**Android-specific patterns:**
- **Feature Addition**: New `ViewModel`, new `Repository`, new `@Composable` functions, new `*Screen.kt` files
- **UI Refinement**: Changes only in `*Screen.kt`, `*Composable.kt`, `ui/` package files
- **Infrastructure**: Changes to `.github/workflows/`, `gradle/`, `build.gradle.kts`, `libs.versions.toml`
- **Dependency Update**: Changes only to `libs.versions.toml` or `build.gradle.kts` with version bumps

### Step 3: Load Appropriate Checklist

Based on detected type, read the relevant checklist file:

- **Dependency Update** → `checklists/dependency-update.md` (expedited review)
- **Bug Fix** → `checklists/bug-fix.md` (focused review)
- **Feature Addition** → `checklists/feature-addition.md` (comprehensive review)
- **UI Refinement** → `checklists/ui-refinement.md` (design-focused review)
- **Refactoring** → `checklists/refactoring.md` (pattern-focused review)
- **Infrastructure** → `checklists/infrastructure.md` (tooling-focused review)

The checklist provides:
- Multi-pass review strategy
- Type-specific focus areas
- What to check and what to skip
- Structured thinking guidance

### Step 4: Execute Review Following Checklist

Follow the checklist's multi-pass strategy, thinking through each pass systematically.

### Step 5: Consult Android Reference Materials As Needed

Load reference files only when needed for specific questions:

- **Re-reviews** → invoke `reviewing-incremental-changes` agent skill; scope to changed lines only, do not flag new issues in unchanged code
- **Issue prioritization** → `reference/priority-framework.md` (Critical vs Suggested vs Optional)
- **Phrasing feedback** → `reference/review-psychology.md` (questions vs commands, I-statements)
- **Architecture questions** → `reference/architectural-patterns.md` (MVVM, Hilt DI, module org, error handling)
- **Security questions (quick reference)** → `reference/security-patterns.md` (common patterns and anti-patterns)
- **Security questions (comprehensive)** → `docs/ARCHITECTURE.md#security` (full zero-knowledge architecture)
- **Testing questions** → `reference/testing-patterns.md` (unit tests, mocking, null safety)
- **UI questions** → `reference/ui-patterns.md` (Compose patterns, theming)
- **Style questions** → `docs/STYLE_AND_BEST_PRACTICES.md`

### Step 6: Sediment Decision (HARD GATE)

执行顺序：Step 4-5 完成、review 报告主体（issue 列表）已生成后。详细规范见 `lessons-protocol.md`。

1. 扫描本次 review 报告中 Critical / High 优先级 issue 数量 X。
2. **若 X = 0**：
   - 不弹问，直接在 review 报告底部 `沉淀决策` 小节写一行：`本次无 Critical/High issue，沉淀环节自动跳过。`
   - 流程结束。
3. **若 X > 0**，必问一句：
   `本次发现的 X 个 Critical/High 问题中，是否有需要沉淀为 lesson 的？`
4. 用户答 **[是]**：
   a. 询问要沉淀哪些（可多选，列出 issue 编号）。
   b. **glob 提议（v0.1.1 新增·硬步骤）**：对每个选中 issue，AI 必须自动生成**两个候选 glob**让用户当场选定，不允许跳过：
      - **候选 1（宽 glob，推荐）**：从问题模式抽象出来的模式 glob。例如 PaymentViewModel.kt 出问题 → 提议 `**/*ViewModel.kt`；AuthRepository.kt 出问题 → 提议 `**/*Repository.kt`。
      - **候选 2（窄 glob，业务强绑定时选）**：当前出事文件的具体路径。例如 `**/PaymentViewModel.kt`。
      - 同时给一句话推荐语：`复利效果来自宽 glob——选 1 的话，未来任何 ViewModel 的同模式问题都会自动命中本 lesson；选 2 的话只对 Payment 业务复利。`
      - 用户必须**显式选**（输入 1 / 2 / 自定义），不允许默认。
   c. 按 `templates/lesson-template.md` 生成草稿，`involves-files` 字段填用户选定的 glob，路径：
      `<repo>/lessons/YYYY-MM-DD-<slug>.md`（用今天日期）
   d. 在 `<repo>/lessons/INDEX.md` 末尾追加一行（按 `templates/INDEX-row-template.md` 格式），`涉及文件 (glob)` 列与 frontmatter `involves-files` 完全一致。
   e. 提示用户：`草稿已生成（glob 已按你选的写入），请人工补全 [根因] [修复] [审查点] 三节。`
5. 用户答 **[否]**：必须给一句话理由，或从下列预置选项中选一个：
   - 已有 lesson 覆盖
   - 风格问题非教训
   - 单次特例（业务/数据特殊）
   - 优先级误判（实际是 Medium 以下）

   理由写入 review 报告底部 `沉淀决策` 小节。
6. `沉淀决策` 小节即使在用户答"是"或 X=0 时也必须出现（记录沉淀编号或自动跳过原因），保证审计痕迹默认必现。

## Core Principles

- **Priority order**: Security → Correctness → Breaking Changes → Performance → Maintainability
- **Appropriate depth**: Match review rigor to change complexity and risk
- **Specific references**: Always use `file:line_number` format for precise location
- **Actionable feedback**: Say what to do and why, not just what's wrong
- **Efficient reviews**: Use multi-pass strategy, skip what's not relevant
- **Android patterns**: Validate MVVM, Hilt DI, Compose conventions, Kotlin idioms
- **Closed-loop lessons**: Step 0 检索 + Step 6 沉淀，缺一不可。任何 review 报告都必须包含「⚠️ 历史教训命中」节（首位）和「沉淀决策」节（末位）。
