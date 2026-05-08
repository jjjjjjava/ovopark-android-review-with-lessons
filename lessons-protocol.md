# Lessons Protocol — Step 0 / Step 6 详细规范

本文件承载 SKILL.md 中两道硬关卡的细节行为，避免 SKILL.md 过长。所有 review 任务都必须按本文件规则执行 Step 0 与 Step 6。

---

## 1. Glob 匹配规则（Step 0 第 4 步）

INDEX.md 中"涉及文件 (glob)"列的每个 glob 与 PR 变更文件做匹配。规则：

- 支持双星号递归：`**/*Repository.kt` 匹配任意深度的 `XxxRepository.kt`
- 支持单星号同级：`ViewModel/*.kt` 仅匹配 `ViewModel/` 同级 .kt
- 支持精确路径：`app/src/main/java/com/ovopark/auth/AuthInterceptor.kt`
- 多个 glob 用逗号分隔：`**/*ViewModel.kt, **/AuthRepository.kt` 任一命中即视为命中
- 大小写敏感（与 git/Linux 行为一致）

**判定为命中**：PR 变更文件列表中至少有一个文件被该 lesson 的任一 glob 匹配。

---

## 2. 报告输出格式（Step 0 第 6 步）

review 报告必须以「⚠️ 历史教训命中」一节开头。三种情况的样例：

### 2.1 命中样例

```markdown
## ⚠️ 历史教训命中

本次变更命中 2 条历史 lesson，请重点关注：

- **[Critical]** Token 刷新 race condition 导致登出 — 当 ViewModel 同时 launch 多个协程刷新 token 时需 mutex（[详情](lessons/2026-04-15-token-refresh-race.md)）
- **[High]** ImageLoader 未释放导致 OOM — Composable 使用 ImageLoader 必须 onDispose 清理（[详情](lessons/2026-03-22-image-loader-oom.md)）

下方审查内容已结合上述教训。
```

### 2.2 未命中样例

```markdown
## ⚠️ 历史教训命中

已检索 12 条 lesson，0 条与本次变更文件路径匹配。
```

### 2.3 lessons/ 未初始化样例

```markdown
## ⚠️ 历史教训命中

ℹ️ 本仓库 lessons/ 未初始化（建议事故复盘后用 ovopark-android-review-with-lessons 提供的 templates/INDEX-template.md 初始化）。
```

无论哪种情况，本节都必须存在——这是"机制确实跑过了"的可视证据。

---

## 3. lesson 草稿生成规则（Step 6 第 4 步）

### 3.1 文件路径

`<repo>/lessons/YYYY-MM-DD-<slug>.md`

- `YYYY-MM-DD`：执行 Step 6 的当天日期
- `<slug>`：从 issue 标题派生的 kebab-case 字符串
  - 取 issue 标题前 5~8 个有意义的英文/拼音 token
  - 仅保留 `[a-z0-9-]`，其它字符用 `-` 替换
  - 多余 `-` 合并为一个；首尾去 `-`
  - 长度限制 50 字符以内
  - 示例：`Token 刷新 race condition` → `token-refresh-race-condition`

如果同日已存在同 slug，加 `-2`、`-3` 后缀。

### 3.2 草稿内容

按 `templates/lesson-template.md` 完整写入草稿，并自动填充以下字段：

- `title`：**模式化标题，不是事例化标题**（v0.1.1 强化）。
  - 反例（事例化、复利失效）：`PaymentViewModel.onPayClick 缺防重入导致重复扣款`
  - 正例（模式化、可复利）：`ViewModel 用户点击触发的网络写操作缺防重入（首例：Payment.onPayClick 重复扣款）`
  - 规则：先写**模式描述**，再用括号 `（首例：xxx）` 锚定原始事故。
- `incident-date`：今天日期
- `severity`：从 review 报告抽取的优先级（Critical / High）
- `involves-files`：**默认填 glob 模式，而不是具体路径**（v0.1.1 关键规则）。
  - SKILL.md Step 6 第 4.b 步会强制让用户在「宽 glob」和「窄 glob」之间显式选定
  - 写入本字段的值必须与 INDEX.md 表格行的 `涉及文件 (glob)` 列**完全一致**（避免两处不同步）
  - 写宽 glob 是常态——窄 glob 只用于业务真的强绑定的极少数场景
- `author`：从 git config 读取（`git config user.name` + `git config user.email`），失败则留 `<待填>`
- `related-pr`：从触发本次 review 的 PR URL/编号

人工补全字段（草稿留 `<待填>`）：
- `tags`：人工分类
- `## 现象`、`## 根因`、`## 修复`、`## 审查点`：人工补全

生成后必须提示用户：`草稿已生成（glob 按你选的"<宽/窄>"写入），请人工补全 [根因] [修复] [审查点] 三节，并补 tags 字段以便后续按主题检索。`

> ⚠️ **复利失效根因（v0.1.1 加固）**：v0.1.0 实测发现，沉淀者倾向于把 `involves-files` 填成具体路径（如 `**/PaymentViewModel.kt`），导致跨模块同模式问题不命中——复利失效。v0.1.1 在 SKILL.md Step 6 加了"glob 提议硬步骤"+ Step 0 加"语义近失检测兜底"双重防御。

### 3.3 INDEX.md 追加

在 `<repo>/lessons/INDEX.md` 表格末尾追加一行，使用 `templates/INDEX-row-template.md` 的占位符替换：

- `{{title}}` → 草稿的 title 字段
- `{{involves-files-as-comma-list}}` → 多个 glob 用 `, ` 拼接
- `{{severity}}` → 草稿的 severity
- `{{tags-as-comma-list}}` → 草稿的 tags（草稿待填时写 `<待填>`）
- `{{filename}}` → 仅文件名（不含 `lessons/` 前缀），如 `2026-05-08-token-refresh-race.md`

---

## 4. 错误处理边界

| 情况 | 行为 |
|------|------|
| `<repo>/lessons/` 目录不存在 | Step 0 静默跳过检索，但报告顶部显式声明"本仓库尚无 lessons 库"，附初始化提示。Step 6 若需写入草稿则先 `mkdir lessons` |
| `INDEX.md` 存在但解析失败 | 报告写"INDEX.md 解析失败 (line N)，已退化为全文扫描 lessons/"，仍尽力检索 |
| INDEX 列出的 .md 实际不存在 | 报告写一行警告"INDEX 中链接 X 已失效"，不阻断 |
| `lessons/` 中有 INDEX 未列入的 .md | 报告写"发现 N 个未索引的 lesson 文件，建议同步 INDEX"，不阻断 |
| PR 变更全是文档/配置（无 .kt） | 跳过文件路径匹配，但仍按 `infrastructure` / `tooling` 标签筛选 INDEX |
| 用户在 Step 6 答"否"但不给理由 | 阻塞，至少要求选一个预置选项 |
| Step 6 时 X = 0 | 不弹问，自动跳过，沉淀决策小节写"本次无 Critical/High issue，沉淀环节自动跳过" |
| skill 被反复对同一 PR 调用 | 不做去重，每次都跑 Step 0 / Step 6（报告天然不同） |

---

## 5. 预置"否"理由列表

Step 6 中用户答"否"时，可选以下任一预置项替代手写理由：

1. **已有 lesson 覆盖** — 这个问题已经在某条历史 lesson 中描述过，复用即可，无需新增
2. **风格问题非教训** — 仅是代码风格/可读性建议，不构成"踩坑"教训
3. **单次特例（业务/数据特殊）** — 该问题与某次特殊业务/数据状态相关，不会复发
4. **优先级误判（实际是 Medium 以下）** — 经复议后实际优先级低于 High，不达沉淀阈值

选预置项时同样写入"沉淀决策"小节。

---

## 6. 语义近失检测（Step 0 兜底，v0.1.1 新增）

### 6.1 触发条件

Step 0 的 glob 命中数为 **0** 且 INDEX.md 中存在 ≥ 1 条 lesson 时，必须执行本兜底流程。目的是防止「lesson 已存在但 glob 配置不当」导致的复利失效。

### 6.2 检测算法

1. 读取 INDEX.md 所有行的 `标题` 列 + `标签` 列（不读 lesson 全文，控制 token 消耗）
2. 提取本次 PR 的语义特征：
   - 变更文件名片段（去掉路径，例如 `OrderViewModel.kt`、`OrderRepository.kt`）
   - 文件名中的"角色 token"（`ViewModel`、`Repository`、`Composable`、`Fragment`、`Activity` 等）
   - 业务动词 token（`submit` / `pay` / `charge` / `purchase` / `transfer` / `delete` 等）
   - 变更类型（Feature Addition / Bug Fix / ...，由 Step 2 已识别）
3. 对每条 lesson 做轻量重叠判断：
   - 若 lesson 标题或标签命中 ≥ 2 个特征 token → 标记为「疑似近失」
   - 单 token 命中（如仅匹配 `ViewModel`）不足以判定，避免噪声

### 6.3 报告格式

发现近失时，Step 0 报告改为：

```markdown
## ⚠️ 历史教训命中

已检索 N 条 lesson，0 条 glob 命中；但发现 M 条**配置层近失（near-miss）**：

- **[Critical]** ViewModel 用户点击触发的网络写操作缺防重入 — 与本次变更同模式（同为 ViewModel 用户点击触发的写操作），但 lesson 的 glob 配置为具体路径未自动命中。建议把该 lesson 的 `involves-files` 改为 `**/*ViewModel.kt` 以恢复跨模块复利。([详情](lessons/2026-05-08-xxx.md))

下方审查独立进行，但会在结论中显式交叉引用上述近失 lesson。
```

### 6.4 行为约束

- 近失提示**不替代**真正的 glob 命中——发现近失时，AI 应主动在审查中复用 lesson 的"审查点"，并在 review 报告里**明确说明**用户需修 glob
- 近失检测**只读 INDEX 行**，不读 lesson 全文；命中后再加载全文。控制额外 token 成本在 ~100 tokens 以内
- 一次 review 最多展示 3 条最强相关近失，避免噪声
- 沉淀新 lesson 时（Step 6），AI 也应回扫一遍是否有"近失合并候选"——若新 lesson 的模式已被某条旧 lesson 覆盖，应建议**修旧 lesson 的 glob 而非新建**

### 6.5 与 Step 6 的协同

Step 6 沉淀新 lesson 时的 glob 提议（SKILL.md §Step 6 第 4.b 步），与本节兜底机制是**两道独立防御**：

- 沉淀时：AI 提议宽 glob，用户显式选，源头降低窄 glob 概率
- 检索时：AI 即使遇到窄 glob 配置，也能通过语义近失捞回来

两道都过不了的情况：lesson 还没沉淀过这个模式。这是合理失败——下次出问题再沉淀即可。
