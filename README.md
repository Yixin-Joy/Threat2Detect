# Threat2Detect

课程项目：从威胁报告提取有原文证据的行为，映射 ATT&CK，检索并逐条件分析 Sigma 规则；对另行取得的静态日志运行所选规则，分别报告“做法适用”与“日志实际命中”。目前已有通过固定 JSON 接口串联的命令行原型和小规模已确认样本，判断仍需人工复核。

完整课程报告见 [COMP7503_Threat2Detect_Full_Report.docx](report/COMP7503_Threat2Detect_Full_Report.docx)。

## 从这里开始

先读[阅读指引](READING_GUIDE.md)，再按角色读[项目总说明](docs/PROJECT_HANDOFF.md)、[接口契约](docs/INTERFACE_CONTRACT.md)和[组员启动清单](docs/TEAM_START.md)。[目录约定](docs/PROJECT_STRUCTURE.md)说明文件归属；[三段流水线](docs/PIPELINE_RUNBOOK.md)给出统一运行命令，[Sigma Agent](docs/SIGMA_AGENT_RUNBOOK.md)说明工具决策循环。[开发日志](DEVELOPMENT_LOG.md)记录每轮改动与遗留问题。

## 获取数据与运行

```powershell
git clone --recurse-submodules https://github.com/Yixin-Joy/Threat2Detect.git
cd Threat2Detect
python -m pip install -r requirements-poc.txt
python -m pytest -q
python validate_contract.py data/annotations/aa25_266a_gold_draft.json
python tools/inspect_dataset.py
python tools/analyze_otrf_background.py
```

`data/sigma` 和 `data/Security-Datasets` 是锁定提交的 Git 子模块；普通 `git clone` 后还需运行 `git submodule update --init --recursive`。OTRF 上游 ZIP 已在子模块中；盘点脚本会在本地未解压时直接读 ZIP。`data/attack/enterprise-attack-20.0.json`、CISA PDF 与已处理的文本在本仓库中。Ollama 原型的模型下载与运行见[原型说明](docs/POC_RUNBOOK.md)。

目前确认的样本：AA25-266A 的 4 条行为映射、4 条报告 × Sigma 规则条件判断，以及 6 组 OTRF 事件 × 规则人工条件推演。所选 3 条 Sigma 规则现可在 OTRF 静态日志上[离线执行](docs/OFFLINE_SIGMA_RUNBOOK.md)；背景候选事件不等于已证实良性。CISA 官方映射只用于盲标后的报告级对照，不作为行为级理由。

独立的[候选规则生成与验证模块](docs/RULE_GENERATION_RUNBOOK.md)现支持本机模型生成、受限语法检查、指定事件执行和有限反馈修订；生成结果仍为待审候选，不自动部署。

[主控 Case Agent](docs/CASE_AGENT_RUNBOOK.md)通过 `case_agent.py` 管理状态、工具动作、共享模型调用预算与人审队列，可按用户配置调用可选规则生成；原 `pipeline.py` 固定流水线继续可用。

主控的 `search_rules` 已接入优化后的 Sigma 检索：精确 ATT&CK tag 召回、平台和事件类别过滤、IDF 加权、规则状态与 selector 条件降权，并使用稳定的候选 ID。AA25-266A 的四条人工规则回归中，Recall@5 从 0.25 提升到 0.75，MRR 从 0.3385 提升到 0.5875，Top-10 错误平台候选从 7 降到 0。该样本规模很小，不能据此计算 precision 或总体准确率。
