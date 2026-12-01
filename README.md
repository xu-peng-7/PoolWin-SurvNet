# PoolWin-SurvNet

Official repository for **"Survival modeling around appointment windows for last-mile parcel pickup"**.

> **Status:** Manuscript currently under peer review.  
> **Code Release Policy:** The complete source code, data-processing pipeline, leakage-verification scripts, trained evaluation configs, and plotting scripts will be made publicly available in this repository upon manuscript acceptance. During peer review, editors and reviewers may request private access to the full codebase by contacting the corresponding authors listed in the manuscript.

---

## Overview

In door-to-door parcel pickup, couriers manage dozens of open orders at once, and each order carries a customer appointment window $[W_t, D_t]$. **PoolWin-SurvNet** addresses three core real-time forecasting problems in a single framework:

1. **Three-part survival head built on $[W_t, D_t]$** — Splits each order's wait-time distribution into early $(0, W_t]$, in-window $(W_t, D_t]$, and late $(D_t, \infty)$ parts, yielding non-crossing native arrival quantiles (0.0000% crossing) and a direct late-order probability $\pi_3$.
2. **Parallel Transformer over open orders & rolling conformal calibration** — Encodes all open orders together with pairwise distance and deadline biases instead of step-by-step route decoding, and wraps raw intervals in rolling conformal calibration (CQR + ACI) updated only after orders finish (holding back cross-midnight updates until completion; leaving $\pi_3$ unchanged).
3. **Unseen-city generalization & road-map comparison** — Evaluates five-fold unseen-city leave-one-city-out (LOCO) transfer across five Chinese cities and compares map-free, pairwise-distance OpenStreetMap (OSM), and full OSM feature sets.

---

## Key Results Summary (Held-Out September–October Test, 2.21M Orders, 11,507 Couriers)

All main models train strictly on May 8–July 31, tune and freeze thresholds on August, and are evaluated untouched on September–October.

- **Pre-deadline breach ranking & probability calibration (3-seed means, 2,000-replicate paired courier-cluster bootstrap):** Compared with a Pool Transformer baseline using the same nominal loss weights (`PoolTrans, bal. BCE`), `PoolWin-SurvNet + OSM` improves overall breach AP by `+0.0320` (`0.835` vs. `0.803`; 95% CI `[+0.0294, +0.0349]`), 15-min single-time Brier score (`0.1186` vs. `0.1211`; `-0.00257`, CI `[-0.00317, -0.00200]`), and near-deadline ($\le 30$ min) MAE (`19.53` vs. `19.92` min).
- **Early warning vs. false-alarm cost (seed 1, August-frozen 50-alert-per-1,000 threshold):** Flags `+0.23` more late orders per 1,000 ($\ge 30$ min early) than the equal-weight neural baseline (95% CI `[+0.15, +0.33]`) at nearly equal alert volume (`65.2` vs. `65.0` per 1,000), and `+12.89` more than a simple deadline-and-age rule with `+12.49` extra false alarms.
- **Multi-order arrival accuracy & calibrated 80% intervals (on 22.80M completion-triggered updates, 30.88% of test queries):** Parallel pool modeling reduces completion-update MAE by `4.20–5.52` min over matched-budget XGBoost and LightGBM (`1.01–1.34` min over sequential route decoders), with `39%–49%` narrower calibrated 80% intervals at matched ~80.2% coverage.
- **Unseen-city LOCO (`PoolWin-LOCO`, 5 cities):** Reaches `35.30` min pooled MAE (`1.54–3.04` min better than cross-city tree baselines; `-6.93` min vs. full `RankETPA*-LOCO` on Jilin), and the pairwise-distance OSM set outperforms the full OSM set in all five cities (`-0.344` min pooled).

---

## Public Data Sources

This study uses only publicly available data:

- **Cainiao LaDe-P Parcel Pickup Dataset (5 Cities, 5.99M Orders):** <https://huggingface.co/datasets/Cainiao-AI/LaDe>
- **Provincial OpenStreetMap Road Extracts (Geofabrik China):** <https://download.geofabrik.de/asia/china.html>

---

## Release Roadmap (Upon Acceptance)

- [ ] Past-only open-order snapshot builder and 565-shard / future-deletion leakage verification suite
- [ ] C99/OpenMP OpenStreetMap shortest-path extractor and reproducibility checksum manifest
- [ ] PyTorch implementations of `PoolWin-SurvNet`, same-weight controls, and shared-input neural/tabular baselines
- [ ] Rolling CQR + ACI evaluator, paired courier/courier-day bootstrap suite, and figure-generation scripts

---

## License & Contact

- **License:** Will be released under the **MIT License** upon publication.
- **Peer-Review Access / Inquiries:** Please contact the corresponding authors listed in the manuscript (`qjw@cqpue.edu.cn`; `xupeng9702@gmail.com`).
