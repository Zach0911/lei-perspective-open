# lei-perspective-open

![version](https://img.shields.io/badge/version-v1.0.0-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![status](https://img.shields.io/badge/status-open--source--lite-orange)

LEI（老雷 / TheMarketMemo）交易笔记风格的**市场分析与决策框架 Skill（开源精简版）**。

> 目标：把“可执行的交易思维流程”抽离成轻量、可复用、可迁移的 Skill。

---

## 为什么做这个版本

完整版通常包含大量研究材料与源文索引，不利于：
- GitHub 公开发布
- 快速 fork 与二次改造
- 跨平台迁移

`lei-perspective-open` 聚焦方法论骨架，保留可用性，同时保持目录极简。

---

## 核心能力

- **趋势优先（Trend-first）**：先看最小阻力方向，再谈观点
- **条件化决策（If/Then）**：每个判断都写清触发与证伪
- **风险前置（Risk-first）**：先定义底线，再谈收益空间
- **多维验证（Multi-signal）**：结构、宽度、关键位、仓位联动
- **统一输出（Structured Output）**：状态 → 条件 → 计划 → 底线

---

## 快速开始（Quick Start）

### 1) 放置目录
将本目录放入你的 skills 路径（例如 `.claude/skills/`）并确保 `SKILL.md` 可被识别。

### 2) 触发方式（示例）
你可以直接说：
- “用 LEI 框架看一下现在这个标的能不能追。”
- “我已经持有仓位，怎么设置减仓和底线？”
- “不看实时行情，只给我条件化计划模板。”
- “这个主题是红海还是瓶颈机会？”

### 3) 输出预期
Skill 会尽量按以下结构返回：
1. 目前状态
2. 关键条件
3. 交易计划
4. 底线
5. 风险提示

---

## 目录结构

```text
lei-perspective-open/
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── LICENSE
└── references/
    ├── research-summary.md
    └── sources/
        └── README.md
```

---

## 与完整版的关系

- 本仓库是**公开发布友好版**（open-source lite）。
- 不包含大规模 `references/sources` 原始资料集合。
- 若你有自己的素材，可自行放入 `references/sources/` 作为本地扩展。

---

## 适用边界

适合：
- 交易思路梳理
- 仓位与风险边界讨论
- 条件化计划设计

不适合：
- 直接替代实时行情终端
- 作为个性化投资建议系统

---

## FAQ

### Q1: 没有原始资料库，这个 Skill 还能用吗？
可以。开源版设计就是“方法论优先”，不依赖大体量私有资料即可运行。

### Q2: 我可以把自己的研究数据加进去吗？
可以。建议按主题聚合成摘要文件，放入 `references/sources/`，避免碎片化海量小文件。

### Q3: 这个 Skill 会直接告诉我买卖吗？
不会。它优先输出条件、底线和计划，不提供个性化投资建议。

### Q4: 我想做成英文版或多语言版怎么办？
建议保留相同结构模板（状态/条件/计划/底线），仅替换语言与触发词即可。

---

## 版本与发布

- 当前版本：`v1.0.0`
- 更新记录见：[CHANGELOG.md](./CHANGELOG.md)
- 许可证见：[LICENSE](./LICENSE)

---

## 风险提示

本 Skill 仅用于学习与研究，不构成投资建议。使用者应独立判断并自行承担风险。
