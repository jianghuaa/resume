# 周雯

**AI4S / 生物医药科学数据实习生**

GitHub：https://github.com/jianghuaa ｜ 可线下 / 远程 ｜ 联系方式见投递版

## 教育背景

- **华东理工大学 · 化学与分子工程学院**｜生物与医药（硕士在读）｜2026.09–2029.06
  - 研究方向：有机室温磷光（RTP）/ 圆偏振发光（CPL）光功能材料，马骧课题组
- **河南医药大学 · 医学工程学院**｜医学信息工程（本科）｜2022.09–2026.06
  - GPA 3.37（专业前 5%）；CET-4 556 / CET-6 446
  - 主修：数据结构与算法、数据库技术、Python、人工智能导论、数字信号处理

## 核心项目

### RTP-Master 领域数据库与检索平台
- 设计 SQLite 四表结构（分子 / 样品 / 测量 / 文献），138 条结构化记录，含受控词表与 `v_ml_ready` 查询视图
- 用 Python 从 PDF 抽取磷光数值、溶剂 / 浓度 / 温度等条件，完成数据清洗、单位规整与入库
- Zotero 300 条文献标签由 258 收敛为 42 个六维标签；输出 HTML 文献浏览器，支持按条件筛选
- 证据：`E:\Grad\RTP_Master\schema.sql`、`rtp_master.db`

### DMFsplit-XGBoost 全链路复现与稳健性评估
- 内部测试 R²=0.826、MAE=0.388；外部 40 个新分子 R²=0.6445
- 7 个模型横比 XGBoost 第一；SHAP 关键特征与论文结论吻合
- 300 次随机种子复跑 R²=0.625±0.060，量化数据划分带来的波动
- 另完成 FLAME / FluoDB、D4CMPP2、DeepMPP 等 5 个开源仓库复现与评估

### AI4S-Chem-Data-Agent（LLM 工具调用）
- LangChain + 智谱 GLM + Tavily，实现本地 Markdown 读取、CSV 关键词检索、联网搜索 4 个工具
- 支持多轮对话（最近 10 轮）与结构化 Prompt；个人仓库约 113 行
- GitHub：https://github.com/jianghuaa/AI4S-Chem-Data-Agent

### 稀溶液单组分 RTP 综述
- 完成约 1.1 万字综述，引言引用 44 篇文献，绘制 10+ 张机理与数据插图
- 建立文献 → 数据 → 构效关系分析的完整工作链

## 科研经历

- **河南医药大学纳米生物传感实验室**｜核心成员｜2023.09–2025.09
  - GO@MXene 复合材料污水处理研究；一篇 SCI 一作大修阶段，两篇 SCI 四作
  - 独立完成实验设计、吸附动力学拟合、数据可视化与论文撰写

## 技能

- Python、RDKit、SQLite / MySQL、Pandas、scikit-learn、XGBoost、SHAP、Matplotlib
- LangChain、Tool Calling、Prompt 设计、Git、Docker、Zotero 数据管道

## 奖项

- 2024 全国大学生数学建模竞赛河南省赛二等奖（队长，负责代码编写）
- 2024“挑战杯”创新创业大赛河南省赛铜奖
- 2024 全国大学生数学竞赛（非数学类）河南省初赛三等奖
