---
# title 必须是「模式化标题」而非「事例化标题」（这决定复利能否发生）
# 反例（窄、复利失效）：PaymentViewModel.onPayClick 缺防重入导致重复扣款
# 正例（宽、可复利）：ViewModel 用户点击触发的网络写操作缺防重入（首例：Payment.onPayClick 重复扣款）
title: <模式描述>（首例：<原始事故>）
incident-date: YYYY-MM-DD
# involves-files 默认填 glob 模式，**不要**填具体文件路径
# 默认推荐：**/*ViewModel.kt、**/*Repository.kt 这类模式 glob
# 只有当问题真的与单一业务强绑定时，才用具体路径
involves-files:
  - <例：**/*ViewModel.kt>
  - <例：**/*Repository.kt>
severity: Critical | High | Medium | Low
tags: [<auth, network, ui, performance, concurrency, ui-action, ...>]
author: <填写沉淀者姓名 + 邮箱>
related-pr: <PR 编号或链接>
---

## 现象

<生产/测试环境观察到什么、影响面、最早出现时间。可附日志摘录、截图链接。>

## 根因

<根本原因。技术细节、数据流、为什么这么写就会出问题。要写得让没经历事故的同事也能看懂。>

## 修复

<怎么修的。commit 链接、PR 链接、是否已合并到主干。如果有多种修法，记录最终采用哪种、为什么。>

## 审查点（核心节）

下一次有人改这些文件时，AI/reviewer 应该检查的具体点。要写成可执行的 checklist 项，不是抽象总结。

- [ ] <例：当 ViewModel 同时 launch 多个协程处理 token，需确认有 mutex>
- [ ] <例：检查 Repository 的 refresh-token 接口是否有去重>
- [ ] <例：UI 层调用本接口是否做了防抖>

> ⚠️ 这一节是 lesson 的核心。Step 0 检索命中后，下方审查会直接套用这些检查项。
> 写空了或写得太抽象，复利就发挥不出来。
