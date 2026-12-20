# Ascend KV Docs · 昇腾平台 KV 缓存池化与智能调度工程文档

在线文档（GitHub Pages）：**https://studioaower.github.io/ascend-kv-hub/**

## 文档目录结构
- **[项目概览与架构](https://studioaower.github.io/ascend-kv-hub/)**：系统级 L1 HBM / L2 DRAM 共享池架构图与全部 12 项工程特性导航。
- **[核心术语与指标表](https://studioaower.github.io/ascend-kv-hub/glossary/)**：面向初次接触项目的读者，系统解释 KV Cache、Prefill/Decode、TTFT、KV Conductor、MemCache、URMA 与 `global_hit` 等核心概念。
- **[L2 KV 亲和调度（PR #2145–#2149）](https://studioaower.github.io/ascend-kv-hub/req-01-l2-affinity/)**：四层证据链互相佐证的 5 阶段真实关键日志、`PR #2148` 跨机散块统计与远端权重自动钳制原理，以及清晰的上游边界说明。
- **[KV 缓存迁移与缩容排空（PR #1622 / #1847）](https://studioaower.github.io/ascend-kv-hub/req-02-kv-migration/)**：三种演进架构路线对比、A5 14 卡与 A2 16 卡跨物理机实测日志，以及 19 项上游缺陷的分层拆解。
- **[跨特性上游已知问题与可选修复公共池](https://studioaower.github.io/ascend-kv-hub/optional-fixes/)**：统一去重维护跨特性共享的 10 项上游问题（含源码归属、严重等级与修复建议）。
- **进阶性能优化（实验性）**：高并发虚拟时钟调度（含过载抖动排查案例）、热前缀保护、短请求分流、V4.1 超小块加速、分级拓扑选宿、ZMQ 事件批合并、存储池防护、Agent 软锁、vllm-ascend 适配与三代昇腾压测红线。

> 本仓库仅承载轻量静态工程文档，支持浅色 / 深色主题切换、全站 `⌘K` 检索与跨端（macOS / Windows / 大屏 / 移动端）统一字体排版。
