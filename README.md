# 汤亮（Tang Liang）· AI 协同项目与 Agent Skills 作品集

> **三亚学院 · 酒店管理（奢侈品管理与开发方向）2027 届本科 ｜ 专业绩点第一（GPA 3.92）｜ 综测第一 ｜ 中共党员**  
> **在线产品官网**：[https://www.insightour.cn/](https://www.insightour.cn/)  
> **常用 AI 协同工具链**：Codex · Antigravity · Gemini · Kimi · ChatGPT

本仓库集中沉淀我在**文旅数据产品策划、高端酒店与零售用户增长、以及 AI Agent Skills 工程化实践**中的代表性公开作品（所有文档均已做商业与个人隐私脱敏处理）。

---

## 核心主导项目（均担任团队负责人）

| 序号 | 项目名称 | 担任角色 | 核心成果与奖项 | 详情文档 |
| :---: | :--- | :--- | :--- | :--- |
| 01 | **智析文旅（Insightour）** 多源异构文旅数据融合与智能洞察平台 | **总负责人 / 产品策划 / 路演答辩** | 第19届中国大学生计算机设计大赛**校赛一等奖第一名（上推省赛）**；第十五届“挑战杯”**海南省赛三等奖**；产品上线 `insightour.cn`（V2.3.6） | [查看详情](./projects/01-insightour-hotel-analytics/README.md) |
| 02 | **基于乡村振兴的海南咖啡庄园产品创新研究**（省级大创） | **项目负责人 / 第一作者** | 深度访谈 **120+** 消费者，重构 6 大服务环节使响应效率提升 **40%**，签约落地 **3 家**庄园（满意度 **+25%**）；论文获**《漫旅》杂志录用** | [查看详情](./projects/02-hainan-coffee-manor-innovation/README.md) |
| 03 | **云端星星-云端绿洲航天主题酒店** 商业策划案 | **项目负责人** | 第十八届全国高校商业精英挑战赛文旅与会展创新创业实践竞赛**全国总决赛二等奖** | [查看详情](./projects/03-cloud-oasis-space-hotel/README.md) |
| 04 | **新能源零售与小红书 KOS 搜索获客工作流**（方法论复盘） | **个人实战沉淀** | 广州单元销售工作量榜单三连跳至**前 3.3%（5/151）**；小红书首月 5 篇获 **12.3% 封面点击率 / 60% 完播率 / 30% 搜索流量占比** | [查看详情](./projects/04-zeekr-kos-growth-workflow/README.md) |

---

## 自定义 Agent Skills（Codex / Antigravity 实战沉淀）

| Skill 名称 | 应用场景 | 核心能力 | 文件路径 |
| :--- | :--- | :--- | :--- |
| `zeekr-poster-layout` | 小红书汽车/零售实拍图文海报自动化设计 | 拆解构图、编写随形描边/图文穿插/部件引线出图指令，兼顾移动端双列缩略图可读性与合规边界 | [SKILL.md](./skills/zeekr-poster-layout/SKILL.md) |
| `hospitality-resume-architect` | 高端酒店与跨界求职多版本简历工程化生成 | 融合 GitHub 高星开源规范（`ResumeSkills` + `Chinese-Resume-in-Typst` + `get-job.skill`），一套 JSON 数据源同步生成奢华画册级单页 PDF 与 ATS 单栏 Word | [SKILL.md](./skills/hospitality-resume-architect/SKILL.md) |

---

## 结构化个人画像数据（用于个人简历网站）

- [profile_public.json](./data/profile_public.json)：完全脱敏的公开职业画像 JSON，可直接接入 Vue / React / Next.js 前端渲染。
