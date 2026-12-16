# EA-OSA Major Revision (R1) Reproducibility Artifact Package (Supplemental File S1)

## Title

Act Now or Wait? Timing SOC Alert Response Under False-Alarm Budgets (EA-OSA Reproducibility Artifact Package, PeerJ Computer Science #CS-2026:06:142369, Major Revision R1).

## Description

This archive contains the complete modular EA-OSA codebase, causal replay window generators, upstream risk estimators, adapted DeepCASE-style sequence-clustering scripts, sequential stopping and discrete Bellman dynamic programming evaluators, Microsoft GUIDE external boundary validation scripts, TikZ diagram sources, verified derived result CSV/JSON ledgers, and SHA-256 provenance manifests (`S1_ARTIFACT_INDEX.csv`, `CHECKSUMS_SHA256.txt`, `S1_REPRODUCIBILITY_MANIFEST.md`, and `S1_VERSION_DIFF_v0_to_R1.md`). Per PeerJ Supplemental Files guidelines, duplicate copies of the clean/tracked manuscripts, response letter, primary figures (`Figures 1-7`), primary tables (`Tables 1-5`), and standalone companion `Supplemental_Tables_S1.pdf` are omitted because they are supplied directly in their designated submission sections.

Raw third-party public datasets (AIT-ADS v1.1 and Microsoft GUIDE) and multi-megabyte model weights are not redistributed in this archive and must be downloaded from their official public repositories listed below. Every numeric value reported in the revised manuscript, Main Tables 1-5, Companion Supplementary Tables S1-S4, and Figures 1-7 is reproducible from and directly traceable to the CSV/JSON files packaged here.

## Dataset Information

1. **AIT Alert Data Set (AIT-ADS v1.1, Public Cyber-Range Testbed)**
   - Public repository: Zenodo (`https://doi.org/10.5281/zenodo.8263181`)
   - Scope in study: Synchronized multi-sensor alert streams (`Suricata`, `Wazuh`, `AMiner`) across eight scenarios (`russellmitchell`, `fox`, `harrison`, `santos`, `shaw`, `wardbeck`, `wheeler`, `wilson`), aggregated into `533,969` causal 1-second windows (91 features) with contiguous 60-second pre-buffers (`474` unique replays x `3` seeds = `1,422` evaluations; scenario-cluster inference unit `n = 8`). Forwarded Suricata `fast.log` records inside Wazuh (`306,723` total) are audited and isolated during deduplicated detector-subset ablations.

2. **Microsoft Security Incident Prediction Dataset (Microsoft GUIDE, Public Enterprise SOC Benchmark)**
   - Reference & archive: Freitas et al. (2024), `https://doi.org/10.48550/arXiv.2407.09017` (`GUIDE_Train.csv`)
   - Scope in study: `707,108` labeled enterprise incidents (`1,622,145` unique alerts across `1,615,921` timestamp batches) spanning `5,340` distinct organizations, evaluated under 10-fold strictly organization-disjoint cross-validation (`GUIDE_Test.csv` excluded due to `92.14%` tenant overlap; six identifier and post-hoc resolution columns removed prior to encoding).

## Code Information

- `experiments/build_ait_windows_r1.py`: Builds leak-free 1-second AIT-ADS windows with `>= 60 s` contiguous pre-history and `600 s` forward horizon support.
- `experiments/r1_run_3seed_gpu.py`: Trains 3-seed scenario-disjoint Step-XGB and nested 64-fold Prefix-GRU models (`0` fallback imputations verified).
- `experiments/r1_run_deepcase_action.py`: Implements the adapted DeepCASE-style causal sequence-clustering baseline (inner-fold DBSCAN + inverse-propensity-weighted Dirichlet posteriors + novelty-to-review routing).
- `experiments/r1_run_detector_ablation_gpu.py`: Runs 3-seed `scans_as_benign` relabeling protocols and 1-seed deduplicated detector-subset ablations.
- `experiments/r1_eval_formal_suite.py`: Evaluates matched-workload `Budget-AUC` and `Pareto-AUC`, fixed/matched-delay static controls, two-sided and one-sided `CUSUM` / `Shiryaev-Roberts`, `Running-Max/Mean`, `SPRT`, Nominal and L1-Robust Bellman dynamic programming, 7 probability recalibrators, two-layer temporal-order negative controls, exact `2^8` sign-flip permutation tests, jackknife 95% CIs, and Holm-Bonferroni adjustments.
- `experiments/r1_eval_sensitivity_suite.py`: Evaluates decision horizons (`60-600 s`), benign waiting caps (`30-300 s`), 144-tuple co-tuned cost dominance, belief discretization (`K = 8..128`), and L1 ambiguity radii (`0.0-2.0`).
- `experiments/r1_guide_gate12_audit.py` and `experiments/r1_guide_seq_triage.py`: Execute the Microsoft GUIDE integrity/leakage audit and 10-fold organization-disjoint causal LightGBM sequential stopping and isotonic calibration evaluation.
- `revision_r1_20261208/experiments/r1_render_figures.py`, `r1_build_tables_odt_doc.py`, and `r1_build_manuscript_docx.py`: Deterministically regenerate Figures 1-7, Main Tables 1-5 (`.odt`/`.doc`), Companion Supplementary Tables S1-S4 (`.md`/`.docx`/`.pdf`), and PeerJ text-only / tracked-changes DOCX manuscripts from the verified CSV/JSON outputs.

## Requirements

- Linux or WSL Ubuntu 22.04 with Python 3.10+ for model training and evaluation (NVIDIA CUDA GPU optional for Prefix-GRU training; all downstream stopping, calibration, sensitivity, and GUIDE evaluations run deterministically CPU-only with `CUDA_VISIBLE_DEVICES=""`).
- Windows or Linux with Python 3.10+, `python-docx`, `PyMuPDF`, `matplotlib`, LibreOffice, and MiKTeX (`xelatex`) for regenerating vector PDFs and `.odt`/`.doc` tables.
- Python package dependencies are pinned in `experiments/requirements.txt` (`numpy`, `pandas`, `pyarrow`, `scikit-learn`, `scipy`, `torch`, `xgboost`, `lightgbm`).

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r experiments/requirements.txt
```

## Usage Instructions

Full step-by-step reproduction commands and CSV-to-table mappings are documented in `revision_r1_20261208/phase4_manuscript/supplemental_s1_v2/S1_REPRODUCIBILITY_MANIFEST.md`. In brief:

```bash
export AIT_ADS_DIR=/path/to/ait_ads
export GUIDE_ARCHIVE=/path/to/microsoft_guide/archive.zip
export EA_OSA_R1_WORKDIR=/path/to/ea_osa_r1_work

# 1. Build contiguous 60 s pre-history AIT-ADS windows
python3 experiments/build_ait_windows_r1.py --data-dir "$AIT_ADS_DIR" --out-dir "$EA_OSA_R1_WORKDIR/ait_windows_clean" --pre-history 60 --max-horizon 600

# 2. Train 3-seed upstream estimators and adapted DeepCASE-style clustering
python3 experiments/r1_run_3seed_gpu.py --root "$EA_OSA_R1_WORKDIR" --windows-dir "$EA_OSA_R1_WORKDIR/ait_windows_clean" --seeds 20260606 20260607 20260608
python3 experiments/r1_run_deepcase_action.py --root "$EA_OSA_R1_WORKDIR" --windows-dir "$EA_OSA_R1_WORKDIR/ait_windows_clean" --seeds 20260606 20260607 20260608

# 3. Run CPU-only formal 3-seed decision, negative-control, calibration, and sensitivity suites
CUDA_VISIBLE_DEVICES="" python3 experiments/r1_eval_formal_suite.py --root "$EA_OSA_R1_WORKDIR" --windows-dir "$EA_OSA_R1_WORKDIR/ait_windows_clean" --out-dir "$EA_OSA_R1_WORKDIR/eval_outputs/formal_3seed" --seeds 20260606 20260607 20260608 --tag formal_3seed
CUDA_VISIBLE_DEVICES="" python3 experiments/r1_eval_sensitivity_suite.py --root "$EA_OSA_R1_WORKDIR" --windows-dir "$EA_OSA_R1_WORKDIR/ait_windows_clean" --out-dir "$EA_OSA_R1_WORKDIR/eval_outputs/sensitivity_3seed" --seeds 20260606 20260607 20260608 --deepcase-dir "$EA_OSA_R1_WORKDIR/deepcase_r1_v2" --tag sensitivity_3seed

# 4. Run Microsoft GUIDE 10-fold organization-disjoint external boundary validation
python3 experiments/r1_guide_gate12_audit.py --archive "$GUIDE_ARCHIVE"
CUDA_VISIBLE_DEVICES="" python3 experiments/r1_guide_seq_triage.py --work-dir "$EA_OSA_R1_WORKDIR/guide_work"

# 5. Regenerate Figures 1-7 and Tables 1-5 / S1-S4
python3 revision_r1_20261208/experiments/r1_render_figures.py
python3 revision_r1_20261208/experiments/r1_build_tables_odt_doc.py
```

## Methodology

The EA-OSA evaluation pipeline decouples causal upstream risk estimation from downstream two-sided stopping rules (`Algorithm 1`) calibrated strictly on inner training folds under explicit benign false-response budgets `B in [0.05, 0.30]` (`Equation (1)`). All comparators share contiguous 60-second pre-episode context, matched inner-fold tuning, quantile-expanded threshold grids, cluster-level exact sign-flip permutation inference (`n = 8` scenarios on AIT-ADS, `10` organization-disjoint folds on Microsoft GUIDE), leave-one-cluster-out jackknife 95% confidence intervals, and within-family Holm-Bonferroni multiplicity control.

## Citations

If using or adapting these scripts or derived evaluation protocols, please cite the manuscript (*Act Now or Wait? Timing SOC Alert Response Under False-Alarm Budgets*, Yi Lv and Cheng Wang, PeerJ Computer Science) alongside the underlying public benchmarks:

- Landauer, M., Skopik, F., Wurzenberger, M., & Rauber, A. (2023). Maintainable Log Datasets for Evaluation of Intrusion Detection Systems. *IEEE Transactions on Dependable and Secure Computing*, 20(4), 3466-3482 (`https://doi.org/10.5281/zenodo.8263181`).
- Freitas, S., Duggal, R., & Chau, D. H. (2024). *GUIDE: Real-World Dataset for Evaluating Security Incident Prediction*. arXiv:2407.09017 (`https://doi.org/10.48550/arXiv.2407.09017`).

## License & Contribution Guidelines

The custom research code and scripts written by the authors in this artifact package are provided for academic peer review, verification, and non-commercial research reproduction under the MIT License. Third-party public datasets remain governed by their respective upstream licenses and terms of use. For questions or reproduction inquiries, contact the corresponding author: Yi Lv (`lvyi@tongji.edu.cn`), Tongji University.
