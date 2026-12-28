---
title: 车企自建AI算力工厂 (AI Compute Factory)
created: 2026-12-28
updated: 2026-12-28
type: concept
tags: [ai, trend, strategy, ecosystem, prediction]
sources: [raw/articles/2026-12-28-daily-digest.md, memory/2026-12-28.md]
---

# 车企自建 AI 算力工厂

## 定义
车企不再只「租云算力」，而是**在腹地自建大规模 AI 算力集群/数据中心**（GPU/云端训练设施），把算力当作**战略生产资料**而非 IT 成本。2026 年底出现多起万卡级及以上投入，标志智驾/物理 AI 训练进入「基建军备竞赛」。

## 核心玩家与规模（2026-12 口径）

| 车企 | 集群规模 | 投入/备注 |
|------|----------|-----------|
| 现代（新万金一期） | **165MW** | ~10 万亿韩元，最高 **5 万 Blackwell GPU** |
| 特斯拉 | 两座 Cortex 集群 | **105MW + 120MW**（约合 8.5 万+ GPU 当量） |
| 小鹏 | 万卡级 | 承接 [[xpeng-chip-external-supply]] 与 VLA 训练（[[vla-model]]） |
| 吉利 | 万卡级 | 承接 [[geely-super-eva]] / 千里浩瀚 |
| 长城 | 万卡级 | 承接 [[gaintnt]] / 龙鳞甲数据训练 |

（注：万卡级 = 单集群约 1 万 GPU 起步，具体厂牌/型号待补）

## 判断与影响

- **算力从「租」到「自建」**：源于 (1) 智驾/物理 AI 训练数据量大增（端到端/世界模型/VLA），(2) 推理时延与云服务依赖的解耦，(3) 卡供给（[[nvidia]] AI5/AI6、[[blackwell]]）与地缘供应的战略自主考量
- **对照华为云国产算力路线**：12/16 华为云披露 TOP30 车企 95% 选华为云（[[auto-ai-cloud-market]]）——「租华为云」vs「自建黑厂」= 中国车企算力两条路线并存；比亚迪/蔚来自建万卡 + 部分车企租云
- **新万金 165MW / 5 万 Blackwell** 是东亚最大量级之一——现代把算力基建与整车并行推进，算力本身成为「新工厂」叙事（数字化工厂升级，[[digital-twin-factory]]）
- **风险**：算力折旧快（GPU 迭代 9 个月一代，[[ai5]]）、利用率与场景错配是隐形资产负债表风险——「自建 vs 租云」的成本账是 2027 看点

## 关联
- [[auto-ai-cloud-market]] - 汽车 AI 云支出市场（租用路线）
- [[training-loop]] - 训练闭环范式（自建算力的需求端）
- [[ai-manufacturing]] - 智能制造算力应用
- [[ai-in-automotive-rd]] - 研发算力应用
- [[nvidia]] - GPU 供给与迭代
