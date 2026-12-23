# Sequential Anomaly Detection and Tiered Output Restriction Against Model-Extraction Attacks on LLM APIs

Reproducibility package containing the Google Colab notebooks, experimental summary CSVs, plots, and environment logs used in the manuscript submitted to *Applied Cybersecurity and Internet Governance (ACIG)*.

## Repository Structure

```text
.
├── notebooks/
│   ├── llm_extraction_defense_v3.ipynb   # Main executed pipeline (FULL, N=3,000)
│   └── llm_extraction_defense_v4.ipynb   # Extended notebook template
├── results/
│   ├── detector_metrics.csv
│   ├── detector_ablation.csv
│   ├── extra_multiseed_detector.csv      # 5-seed detector stability (42, 123, 2024, 7, 99)
│   ├── extra_multiseed_surrogate.csv     # 3-seed QLoRA surrogate results (42, 123, 2024)
│   ├── extra_rate_limit_comparison.csv   # CUSUM vs. req_rate baseline (original v3 split)
│   ├── extra_timing_controls.csv         # No-timing & matched inter-arrival-time controls
│   ├── extra_untrained_surrogate.csv     # S0 baseline reference (0.7311)
│   ├── final_comparison_table.csv        # Legacy single-run archive (see note below)
│   └── extended_metrics_table.csv        # Legacy single-run archive (see note below)
├── figures/
│   ├── score_distributions.png
│   └── summary_plots.png
├── logs/
│   ├── env_log.json
│   └── phase0_passed.json
├── requirements.txt
└── .gitignore
```

## Key Verified Results

- **3-Seed Surrogate Agreement & DER (`extra_multiseed_surrogate.csv`):**
  - `A` (No defence): `0.7783 ± 0.0034` (`DER = 0.00%`)
  - `B` (Static 96-token cap): `0.7128 ± 0.0109` (`DER = 8.41% ± 1.77%`)
  - `C` (Detection-based, Tier 2 at `TAU_RESTRICTED`): `0.7429 ± 0.0073` (`DER = 4.55% ± 1.30%`)
  - `D` (Combined adaptive, Tier 1 & Tier 2): `0.7305 ± 0.0087` (`DER = 6.14% ± 1.52%`)
  - `S0` (Untrained `Qwen2.5-0.5B-Instruct`): `0.7311` (single reference run)
- **5-Seed Detector Stability (`extra_multiseed_detector.csv`):**
  - `AUROC = 0.9980 ± 0.0045`, `AUPRC = 0.9979 ± 0.0046`, `F1 = 0.9347 ± 0.0432`, `Mean delay = 4.31 ± 1.47` turns.
- **Note on Legacy Files:** `final_comparison_table.csv` and `extended_metrics_table.csv` are retained solely for provenance; their Scenario `A` benign-utility columns (`0.0956` / `0.6364`) reflect an unsorted `df_A` vs. sorted `test_eval_df` alignment bug in the initial single-run script. The true baseline value for `A` against itself is `1.0000 / 1.0000`.
- **Note on `seed=42` Split Provenance:** `extra_rate_limit_comparison.csv` uses the original `v3` session split (`TAU_RESTRICTED = 0.3724`, `F1 = 1.0000`, `delay = 5.60`), whereas `extra_multiseed_detector.csv` regenerates splits on the grouped-and-sorted session table (`seed=42`: `threshold = 0.2298`, `F1 = 0.8889`, `delay = 3.30`).

## Environment

- **GPU:** Tesla T4 (14.56 GB VRAM)
- **Target Model:** `Qwen/Qwen2.5-7B-Instruct` (4-bit NF4, double quantization, FP16 compute)
- **Surrogate Model:** `Qwen/Qwen2.5-0.5B-Instruct` (QLoRA: `r=8`, `alpha=16`, `dropout=0.05`, `q_proj`/`v_proj`, `lr=2e-4`, 2 epochs, batch size 4, `max_len=320`)
- **Encoder & Detector:** `all-MiniLM-L6-v2` (L2-normalized embeddings) + `IsolationForest` (`n_estimators=150`, `contamination=0.05`) + one-sided `CUSUM`.

## Usage

Open `notebooks/llm_extraction_defense_v3.ipynb` in Google Colab (T4 GPU runtime) and execute sequentially. Mount Google Drive to enable incremental checkpointing.

## License & Datasets

Public benchmark datasets referenced in the notebooks (`GSM8K`, `MMLU`, `Alpaca`, `Dolly`) remain subject to their respective original licences. Please add your preferred open-source code licence (e.g., MIT) before creating a public release tag.
