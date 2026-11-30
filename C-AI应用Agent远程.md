# 周雯

**AI 应用 / Agent 开发实习生（远程优先）**

GitHub：https://github.com/jianghuaa ｜ 可线下 / 远程 ｜ 联系方式见投递版

## 教育背景

- **华东理工大学 · 化学与分子工程学院**｜生物与医药（硕士在读）｜2026.09–2029.06
- **河南医药大学 · 医学工程学院**｜医学信息工程（本科）｜2022.09–2026.06
  - GPA 3.37（专业前 5%）；CET-4 556 / CET-6 446
  - 主修：人工智能导论、数据结构与算法、数据库技术、Python、计算机网络

## 核心项目

### AI4S-Chem-Data-Agent（LangChain Tool Calling）
- 基于 LangChain + 智谱 GLM + Tavily 实现工具调用 Agent，含本地 Markdown 读取、两个 CSV 关键词检索、联网搜索 4 个工具
- 设计结构化 Prompt 与多轮对话历史（截断最近 10 轮），实现领域数据问答与文献辅助审阅
- GitHub：https://github.com/jianghuaa/AI4S-Chem-Data-Agent

### PDF 中英镜像对照生成器（个人工具 / MCP 服务）
- 基于 PyMuPDF 文本块 bbox 逐块对齐，左原文右中文，字号按块高自适应，图片同坐标复用
- 封装为 MCP 服务（4 个工具），支持断点续传与 Zotero 附件挂回
- 去隐私版本目录：`F:\develop\skill\pdf-bilingual-mirror-github`

### AI4S-Dual-Loop-Reproduction（科学计算与代码诊断）
- 复现 WAE 降维 + GMM 建模 + MCMC 采样 + TabPFN 回归，及 GP 贝叶斯优化与 EI/UCB 采集
- 定位原论文代码三处真实缺陷（angle 硬编码、GP 噪声参数导致后验坍缩、`ff` 字段口径错误），修复后 GP 后验均值从 0.495 恢复到 0.819
- GitHub：https://github.com/jianghuaa/AI4S-Dual-Loop-Reproduction

### 生成式 AI 精神疾病教学与实践平台（本科）
- 对比 MedAlpaca 与 DoctorGLM，完成 LoRA 微调、Hugging Face 本地化部署与结构化 Prompt 设计

## 技能

- LangChain、Tool Calling、Prompt 设计、GLM API、Tavily、Python、Git、Docker
- SQLite / MySQL、Pandas、scikit-learn、PyMuPDF、MCP 服务封装
- 工程实践：GitHub 版本管理、可复现脚本、断点续传与数据字典

## 科研经历

- **河南医药大学纳米生物传感实验室**｜核心成员｜2023.09–2025.09
  - GO@MXene 复合材料污水处理研究；一篇 SCI 一作大修阶段，两篇 SCI 四作
  - 负责实验设计、数据采集、动力学拟合与科研绘图

## 奖项

- 2024 全国大学生数学建模竞赛河南省赛二等奖（队长，负责代码编写）
- 2024“挑战杯”创新创业大赛河南省赛铜奖
- 2024 全国大学生数学竞赛（非数学类）河南省初赛三等奖
