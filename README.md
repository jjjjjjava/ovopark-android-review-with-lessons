# ovopark-android-review-with-lessons

> Ovopark Android 项目专用的 AI 代码审查 skill —— 把团队踩坑经验沉淀进 review 流程，让经验复利。

---

## 1. 这是什么

一个 Claude Code skill，对 PR 做系统化代码审查，并自动检索/沉淀项目级"教训库"。

继承自 `reviewing-changes`（Bitwarden Android 团队开源的 Android review skill），保留全部原有审查能力（MVVM / Compose / Hilt / Gradle / 测试 / 安全），在头尾增加两道**硬关卡**：

- **Step 0（审前检索）**：从你们项目 `lessons/` 库按变更文件路径精匹配命中历史踩坑，注入审查上下文
- **Step 6（审后沉淀）**：审查后必问"是否要把今天发现的 Critical/High 问题沉淀为新 lesson"

---

## 2. 为什么需要它（战略意义）

**当前现实**：Ovopark Android 项目大量代码由 AI 生成。AI 写代码效率高，但容易在团队曾经踩过的坑上重新踩——因为 AI 不知道你们去年的事故。已经有过生产事故。

**本 skill 解决两件事**：

### 2.1 AI review

每个 PR 都按 6 步系统化审查，保障基线质量：
- Step 1: 拉 PR 元信息（JIRA / GitHub）
- Step 2: 自动识别变更类型（新增功能 / Bug 修复 / UI 调整 / 重构 / 依赖更新 / 基础设施）
- Step 3: 加载对应类型 checklist
- Step 4: 多 pass 系统审查
- Step 5: 必要时查 reference 资料

### 2.2 经验复利

踩过的坑沉淀进项目 `lessons/` 库，下次 review 自动检索命中。

---

## 3. AI review + 经验复利模型（原理）

```
            ┌──────────────────────────────────┐
            │   PR 提上来                       │
            └────────────┬─────────────────────┘
                         ▼
            ┌──────────────────────────────────┐
   Step 0 ★ │  从 lessons/INDEX.md 检索        │
            │  按变更文件路径 glob 精匹配      │
            │  命中条目 → 注入审查上下文       │
            └────────────┬─────────────────────┘
                         ▼
            ┌──────────────────────────────────┐
   Step 1-5 │  原 reviewing-changes 5 步审查   │
            │  + 命中 lesson 的"审查点"自动并入 │
            └────────────┬─────────────────────┘
                         ▼
            ┌──────────────────────────────────┐
   Step 6 ★ │  Critical/High 是否沉淀？        │
            │  是 → 生成 lesson 草稿 + 更新    │
            │       INDEX                      │
            │  否 → 必须给理由（审计痕迹）     │
            └──────────────────────────────────┘
```

### 为什么叫"复利"

| 维度 | 传统口口相传 | 本机制 |
|------|--------------|--------|
| 经验载体 | 人 | 文件（lessons/）|
| 传播成本 | O(团队人数 × 沟通次数) | O(1) 文件检索 |
| 人员流动 | 经验流失 | 经验留存 |
| 触达 AI | 0（AI 不知道历史） | 100%（每次 review 自动检索）|
| 边际效率 | 衰减 | 单调上升 |

每次 review 报告里都会出现这两节：
- 顶部 `⚠️ 历史教训命中` —— 命中数 / 命中条目
- 底部 `沉淀决策` —— 本次新沉淀的 lesson / 跳过原因

这两节是机制存在的可视证据，老板/同事翻任意一份 review 报告都能看到价值在累积。

---

## 4. 安装（3 步）

1. 解压 zip 包到任意目录
2. 把 `ovopark-android-review-with-lessons/` 整个文件夹放到 `~/.claude/skills/`（Windows 是 `%USERPROFILE%\.claude\skills\`）
3. 在你 Android 项目根：

   ```bash
   mkdir lessons
   cp ~/.claude/skills/ovopark-android-review-with-lessons/templates/INDEX-template.md lessons/INDEX.md
   # 编辑 lessons/INDEX.md，把"<项目名>"换成实际项目名，删除示例行
   ```

完成。

---

## 5. 用法

在 Claude Code 中触发任意一个：

- `review this PR`
- `review the changes`
- `Android review`
- 或者直接对一个 .kt 文件说"看一下这段代码"

skill 自动激活，按 6 步流程跑完。

---

## 6. 5 个验收场景（首次安装后请跑一遍）

按顺序跑这 5 个场景，验证 skill 工作正常。

### 场景 1：冷启动（无 lessons/ 目录）

- 准备：随便一个 Android 项目，不创建 `lessons/` 目录
- 执行：在某个 PR 上喊 `review this code`
- 期望：报告顶部出现 `ℹ️ 本仓库 lessons/ 未初始化`，skill 不报错、不中断、Step 1~5 正常跑

### 场景 2：空 INDEX

- 准备：项目根 `mkdir lessons`，把 `INDEX-template.md` 复制为 `lessons/INDEX.md`，删除示例行只留表头
- 执行：调用 review
- 期望：报告 `⚠️ 历史教训命中` 一节写 `已检索 0 条 lesson，0 条命中`

### 场景 3：命中

- 准备：手写一条 lesson 文件 `lessons/2026-XX-XX-test.md`，`involves-files` 设为当前 PR 改动的某个 ViewModel 路径；在 INDEX 中登记一行
- 执行：调用 review
- 期望：报告第一节出现 `⚠️ 历史教训命中`，列出该 lesson 的标题/严重度/链接

### 场景 4：沉淀生成

- 准备：构造一个有 Critical 级 issue 的 PR
- 执行：跑完 Step 5，确认 Step 6 必问 `是否沉淀`，回答 `是`
- 期望：在 `<repo>/lessons/` 生成草稿 `.md`，`INDEX.md` 多一行；报告"沉淀决策"小节列出沉淀编号

### 场景 5：审计痕迹

- 准备：同场景 4，但 Step 6 答 `否`
- 期望：必须从预置理由中选一个，理由写入报告"沉淀决策"小节；该小节即使在 X=0 时也必须存在

---

## 7. 反馈渠道

- **Issue**：https://github.com/jjjjjjava/ovopark-android-review-with-lessons/issues
- **邮箱**：panruiqi@ovopark.com
- **工号**：01404（企微/IM 内查找 panruiqi）

发现 bug、想加功能、有改进建议，都欢迎走上面任一渠道。

---

## 8. 版本与升级

- 当前版本：**v0.1.1**
- 后续：minor 版本号代表新功能（v0.2.0），patch 代表 bug 修复
- 每次新版本发群时附 CHANGELOG

### CHANGELOG

#### v0.1.1 — 2026-05-08（复利失效防御加固）

**背景**：v0.1.0 实测中发现「沉淀者倾向于把 `involves-files` 填成具体文件路径」，导致跨模块同模式问题不命中——复利失效。例如 `PaymentViewModel.kt` 出问题沉淀的 lesson，glob 写成 `**/PaymentViewModel.kt`，下次 `OrderViewModel.kt` 同模式问题就检测不到。

**修复**（双重防御）：

1. **Step 6 沉淀加 glob 提议硬步骤**：每次沉淀新 lesson 时，AI 必须自动生成「宽 glob」+「窄 glob」两个候选并附推荐语，用户必须显式选定，不允许默认。源头降低窄 glob 概率。
2. **Step 0 加语义近失（near-miss）检测兜底**：当 glob 命中数=0 时，AI 自动扫描 INDEX.md 的 title + tags 列做轻量语义匹配。识别到疑似同模式 lesson 时，标记为「⚠️ 配置层近失」并建议修宽 glob。即使窄 glob 配置不当，复利也不会完全失效。
3. **lesson-template.md 引导话术加固**：模板里明确反例 + 正例，引导沉淀者写「模式化标题」（如 `ViewModel 用户点击触发的网络写操作缺防重入（首例：Payment.onPayClick 重复扣款）`）而不是「事例化标题」。
4. **frontmatter schema 修正**：自定义字段（author/contact/github/version/based-on）从顶层 frontmatter 移到 `metadata:` 容器内，消除 Claude Code IDE 的 schema 校验告警。

#### v0.1.0 — 2026-04-15（首发）

- 基于 `reviewing-changes` 二次开发，保留全部 Android 审查能力
- 新增 Step 0 教训检索 + Step 6 沉淀决策双向硬关卡
- 项目级 lessons/ 库（INDEX.md + 一事故一文件）
- 三件套 templates 模板
- 5 个验收场景

---

## 9. 致谢

基于 [Bitwarden Android](https://github.com/bitwarden/android) 团队的 `reviewing-changes` skill 二次开发，沿用其 Android-specific checklist 与 reference 体系。
