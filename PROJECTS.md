# 可核验项目与作品集

## 公开代码仓库

- [AI4S-Dual-Loop-Reproduction](https://github.com/jianghuaa/AI4S-Dual-Loop-Reproduction)  
  主动学习 + 贝叶斯优化复现；定位并修复原论文 released code 三处缺陷，修复后 GP 后验均值从 0.495 恢复到 0.819。
- [AI4S-Chem-Data-Agent](https://github.com/jianghuaa/AI4S-Chem-Data-Agent)  
  LangChain + 智谱 GLM + Tavily 的工具调用 Agent，含本地 Markdown 读取、CSV 检索与联网搜索。

## 本地可复现证据（投递/面试时按需展示）

- `RTP_Master/schema.sql`、`rtp_master.db`：SQLite 四表结构，138 条结构化记录，`v_ml_ready` 查询视图。
- `RTP_Master/build_rtp_master.py`、`build_lit_browser.py`：建库与 HTML 文献浏览器生成脚本。
- `Week10_Paper_pre_and_AI4S/AI4RTP/三件扩展任务_运行说明.md`：DMFsplit-XGBoost 复现指标（内部 R²=0.826、外部 40 分子 R²=0.6445、300 seed R²=0.625±0.060）。
- `Week11_Review_writng_and_AI4S_project/Y40260281-周雯-稀溶液单组分RTP综述.docx`：约 1.1 万字综述，44 篇引言引用，10+ 自绘插图。

## 个人工具 / Skill（准备开源）

- `ppt-deck-pipeline`：学术 PPT 生成与审计流水线，MIT，已具备公开条件。
- `pdf-bilingual-mirror-github`：PDF 中英镜像对照生成器 + MCP 服务，已去隐私。
- `paper-figure-composer`：论文组图工具链，含几何校验。
- `rtp-structure-pipeline`：化学结构数据管道（RDKit / InChIKey / SDF），公开前需完成路径与身份脱敏。

> 尚未 push 的仓库不会在简历中写成“已开源”。
