# Ascend KV Hub · 昇腾 A5 / A3 / A2 KV 缓存实战与多路线知识库

在线访问（GitHub Pages）：**https://studioaower.github.io/ascend-kv-hub/**

## 站点结构（总 → 分 → 子）
- **一级总览页（总）**：[index.html](https://studioaower.github.io/ascend-kv-hub/) — 按 3 条主线（`T1-UPSTREAM` 官方 PR 主线 / `T2-LOCAL-MOTOR` 本地调度新需求 / `T3-LOCAL-STORAGE` 本地存储池与压测红线）展示全部 12 项需求。
- **二级需求总结页（分）**：每项需求独立一页（含官方 PR 链接、原理图解、多技术路线/版本对比、核心代码 Diff、高亮日志逐属性拆解、逐 Bug 剖析与 Issue 编号卡片）：
  - 重点一：**[REQ-01 · L2 KV 亲和调度（PR #2145~#2149 + 4 项真机修补）](https://studioaower.github.io/ascend-kv-hub/req-01-l2-affinity/)**
  - 重点二：**[REQ-02 · KV 迁移与节点缩容排空（PR #1622 + #1847 · 3 路线 + 19 Bug 全拆解）](https://studioaower.github.io/ascend-kv-hub/req-02-kv-migration/)**
  - 其余 `REQ-03` ~ `REQ-12` 均可在总览页一键直达。
- **三级单 Bug 深潜页（子）**：例如 [REQ-03 / D11 v5 过载抖动深潜页](https://studioaower.github.io/ascend-kv-hub/l2-affinity/bug-d11-overload-thrash/)。

> 本仓库仅承载轻量静态文档（~3 MB），历史归档白皮书与交互动画演示保留在 `studioaower/pr-reviewer` 归档仓并通过外链无缝跳转。
