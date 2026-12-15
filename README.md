# Threat2Detect

Threat2Detect is a course project that extracts evidence-grounded behaviors from threat reports, maps them to MITRE ATT&CK, retrieves and conditionally assesses Sigma rules, and executes selected rules on separately obtained static logs. It reports procedure applicability and actual event hits separately. The repository currently contains a command-line prototype connected through fixed JSON interfaces and a small reviewed evaluation sample; all judgments still require human review.

The final submitted version is maintained on the `main` branch of the original repository: [Tian1-2/Threat2Detect](https://github.com/Tian1-2/Threat2Detect/tree/main).

## Start Here

Begin with the [reading guide](READING_GUIDE.md), then consult the [project handoff](docs/PROJECT_HANDOFF.md), [interface contract](docs/INTERFACE_CONTRACT.md), and [team start checklist](docs/TEAM_START.md) according to your role. The [project structure](docs/PROJECT_STRUCTURE.md) defines file ownership, the [three-stage pipeline runbook](docs/PIPELINE_RUNBOOK.md) provides the unified commands, and the [Sigma Agent runbook](docs/SIGMA_AGENT_RUNBOOK.md) documents the tool-decision loop. The [development log](DEVELOPMENT_LOG.md) records each iteration and remaining issues.

## Data and Setup

```powershell
git clone --branch main --recurse-submodules https://github.com/Tian1-2/Threat2Detect.git
cd Threat2Detect
python -m pip install -r requirements-poc.txt
python -m pytest -q
python validate_contract.py data/annotations/aa25_266a_gold_draft.json
python tools/inspect_dataset.py
python tools/analyze_otrf_background.py
```

The repository uses two pinned Git submodules for external data:

- `data/sigma` points to `SigmaHQ/sigma` at commit `05d1031f537e830b76da53bae2400c5814c89165`. This snapshot contains 3,161 YAML detection rules, including 2,816 rules with ATT&CK technique tags used for retrieval.
- `data/Security-Datasets` points to `OTRF/Security-Datasets` at commit `d9d40ef123d2c87d5d3df28c96bcab4f0faccc87`, including the `LSASS_campaign_06` dataset used for local rule execution.

After a regular clone, retrieve these pinned data sets with:

```powershell
git submodule update --init --recursive
```

The OTRF ZIP files remain inside the submodule and can be read directly by the inspection scripts without previous extraction. The repository also directly stores `data/attack/enterprise-attack-20.0.json`, the CISA report PDFs and extracted text under `data/reports/`, reviewed annotations under `data/annotations/`, and the retrieval and execution outputs under `artifacts/runs/`. Model download and execution instructions for the Ollama prototype are in the [POC runbook](docs/POC_RUNBOOK.md).

## Reviewed Sample

The reviewed sample currently covers four behavior mappings for AA25-266A, four report–Sigma rule condition judgments, and six reviewed OTRF event–rule cases. Three selected Sigma rules can be executed offline on the static OTRF logs as documented in the [offline execution runbook](docs/OFFLINE_SIGMA_RUNBOOK.md). Background candidate events are not confirmed benign. CISA's official mapping is used only for report-level comparison after blind labeling, not as behavior-level ground truth.

## Candidate Rule Generation

The independent [candidate rule generation and validation module](docs/RULE_GENERATION_RUNBOOK.md) supports local model generation, restricted grammar checks, execution on selected events, and a limited feedback-revision loop. Generated results remain candidates for review and are never deployed automatically.

## Case Agent

The [Case Agent](docs/CASE_AGENT_RUNBOOK.md), implemented through `case_agent.py`, manages state, tool actions, shared model-call budgets, and human-review queues. It can invoke optional rule generation according to user configuration. The original fixed `pipeline.py` remains available.

## Optimized Sigma Retrieval

The Case Agent's `search_rules` tool uses the optimized Sigma retriever: exact ATT&CK tag recall, platform and event-category filtering, IDF-weighted ranking, rule-status and selector-condition down-weighting, and stable candidate IDs. On the four manually reviewed AA25-266A rules, Recall@5 increased from 0.25 to 0.75, MRR increased from 0.3385 to 0.5875, and incorrect-platform candidates in the top 10 decreased from 7 to 0. This sample is too small to estimate precision or overall accuracy.
