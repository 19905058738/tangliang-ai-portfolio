---
name: hospitality-resume-architect
description: 面向高端酒店与跨界求职的多版本简历工程化构建 Skill。基于单一结构化 JSON 资产，融合 GitHub 高星排版与 ATS 规范，一键输出单页奢华风 PDF 与 ATS 单栏 Word。
---

# Hospitality Resume Architect Skill

## 设计原则（融合三大高星开源范式）
1. **视觉排版（参考 `OrangeX4/Chinese-Resume-in-Typst`）**：
   - 采用衬线中文名 + 优雅英文副标 + 极细双色顶线 + 极细分割线 KPI 数据丝带；
   - 统一数据与汉字字体风格，避免中英混排割裂；
   - 严格控制单页 A4 留白与呼吸感，禁止跨页溢出。
2. **内容与 ATS 优化（参考 `Paramchoudhary/ResumeSkills`）**：
   - 每条 Bullet 严格遵循 **Google X-Y-Z 成果前置公式**（强动词 + 核心结果 + 量化标尺 + 关键动作）；
   - 精准嵌入目标行业 JD 高频词（如酒店 SMD 的 `Sales Leads / Site Visit / Upselling / Cross-selling / MICE / Proposal`）；
   - 同步生成 **无多列复杂表格的 ATS 友好单栏 `.docx`**，确保 Workday / Taleo / 最佳东方等系统 100% 准确解析。
3. **证据化红线守卫（参考 `agentenatalie/get-job.skill`）**：
   - 实习单位独立分列、实战活动与商业项目严禁拼盘；
   - 所有量化指标注明真实统计口径与截止日期，经得起背调与总监面深挖。

## 标准工作流
1. 维护单一数据源 `profile_data.json`（区分 `showOnResume` 与 `showOnWebsite` 展示边界）；
2. 按岗位（市场营销部 / 管家部 / 前厅部 / 互联网酒旅）配置模块排序与 KPI 丝带；
3. Headless Chrome 渲染高保真矢量单页 PDF + `python-docx` 生成单栏 ATS Word；
4. 自动转 PNG 逐页视觉验收（检查页数 === 1、零文字截断、加粗节奏均衡）。
