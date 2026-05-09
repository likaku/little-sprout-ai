<div align="center">

# 🌱 小豆苗AI Little Sprout AI

**妈妈的智能家教搭档 — 错题录入 · AI分析 · 一键组卷 · 效果追踪**

[![License: MIT](https://img.shields.io/badge/License-MIT-051C2C.svg?style=flat-square)](LICENSE)

</div>

---

## 这是什么

**小豆苗AI** 是一个面向家长的AI教育Skill。

它解决一个具体痛点：妈妈想帮孩子整理错题、分析薄弱点、出针对性练习题 — **但没时间也不专业。**

就像一颗小豆苗，孩子的学习需要耐心浇灌。这个AI教练帮妈妈科学地浇灌每一天。

## 它能做什么

```
拍照/描述错题 → AI识别+分析 → 知识点薄弱报告 → 一键出练习卷 → 批改+追踪进步
```

| 步骤 | 妈妈做什么 | AI做什么 |
|------|-----------|---------|
| **录入** | 拍张照 | 自动识别错题、标注知识点 |
| **分析** | 什么都不用做 | 分析错因、评估掌握度 |
| **报告** | 看一眼 | 生成薄弱知识点排行榜 |
| **组卷** | 说"帮我出题" | 生成10道针对性练习题+答案 |
| **批改** | 拍练习结果 | 即时批改、更新掌握度 |
| **追踪** | 问"有进步吗" | 生成学习进度周报 |

## 安装

```bash
# ClawHub
npx clawhub@latest install little-sprout-ai

# 手动安装（Claude）
cp SKILL.md ~/.claude/skills/little-sprout-ai/

# Workly / 小龙虾 / OpenClaw
# 将 SKILL.md 内容粘贴为 Skill 配置
```

## 适用范围

- 📐 **科目**：小学数学、英语（1-6年级）
- 📚 **教材**：人教版 / 北师大版 / 通用英语教材
- 👩 **用户**：家长（职场妈妈、全职妈妈、祖辈）

## 示例对话

**妈妈：** [拍了一张作业本照片]

**小豆苗：** 收到！看到3道错题 — 2道是进位加法，1道是乘法口诀。进位是主要薄弱点，建议今晚花10分钟做5道针对性练习。要我出题吗？

**妈妈：** 好，出题吧

**小豆苗：** [生成练习卷+答案卷]

**妈妈：** 做完了 [拍照]

**小豆苗：** 7/10对，进步很大！进位加法掌握度从42%提升到58%。明天再巩固一下填空题就稳了 💪

## 为什么叫"小豆苗"

> 每个孩子都是一颗小豆苗。
>
> 它不需要被拔高，只需要阳光、水分、和耐心。
>
> 妈妈提供爱，小豆苗AI提供方法。一起陪它长大。

## 项目结构

```
little-sprout-ai/
├── SKILL.md                          # 核心 Skill 定义
├── README.md                         # 使用说明
├── LICENSE                           # MIT
└── prompts/
    ├── analyze_wrong_note.md         # 错题分析 Prompt
    ├── generate_test.md              # 智能组卷 Prompt
    └── progress_report.md            # 学习进度报告 Prompt
```

## 路线图

- [x] v1.0 — 核心六步流程（录入→分析→报告→组卷→批改→追踪）
- [x] v1.1 — 数学/英语支持
- [ ] v1.2 — 语文支持
- [ ] v1.2 — 错题图片OCR增强（手写体识别优化）
- [ ] v2.0 — 知识图谱可视化 + 学习路径推荐
- [ ] v3.0 — 自适应间隔重复算法（类Duolingo）

## 贡献

欢迎 PR！特别欢迎：
- 新科目支持（语文）
- 更多年级的知识点图谱
- 不同教材版本适配

---

<div align="center">
<sub>MIT · © 2026 <strong>likaku</strong> · Built for every mom who stays up late helping with homework. 🌱</sub>
</div>
