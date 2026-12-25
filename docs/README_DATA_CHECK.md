# README Data Check

This checklist records every numeric claim shown in `README.md` and its embedded SVG visuals. All values follow the latest paper (*Learning Which Experiences to Reuse in World Action Models*) and the project page (`https://grounding-labs.github.io/warm-project/`).

| README claim | Value | Paper or project-page source | README location |
| --- | ---: | --- | --- |
| Real robot total | 63 / 80 | Figure 4c, Figure 1c, Appendix C.3, Table D.2 | Banner, Results, Results figure |
| Real robot scope | 4 tasks, 20 trials per task | Figure 4c | Results, Results figure |
| Real robot WARM task totals | 17, 16, 15, 15 | Figure 4c | Real-robot breakdown, Results figure |
| Real robot memory-task subtotal | 30 / 40 vs 17 / 40 (π₀.₅) and 15 / 40 (Fast-WAM) | Figure 4c | Real-robot breakdown, Results figure |
| Real robot π₀.₅ totals | 44 / 80 (14, 13, 8, 9) | Figure 4c | Results, breakdown, Results figure |
| Real robot Fast-WAM totals | 40 / 80 (13, 12, 7, 8) | Figure 4c | Results, breakdown, Results figure |
| RMBench mean | 86.6% | Table 2, Figure 1c | Banner, Results, Results figure |
| RMBench scope | 9 tasks, 900 rollouts | Table 2 | Results, Results figure |
| RMBench baselines | MemoryWAM 83.0%, DIM-WAM 69.8%, EventVLA (VA) 67.8% | Table 2 | Results, breakdown, Results figure |
| RMBench 9-task radar values (WARM) | 33, 100, 100, 100, 97, 65, 100, 96, 88 | Table 2, Figure 1c | Results figure |
| RMBench 4-task multi-history mean | 87.3% vs 81.5% (MemoryWAM) | Table 2 | RMBench breakdown |
| RMBench Battery Try | 65.0% (WARM) vs 41.0% (MemoryWAM), 48.0% (DIM-WAM), 35.0% (EventVLA) | Table 2 | RMBench breakdown, Results figure |
| LIBERO mean | 99.3% | Table 1, Figure 1c | Banner, Results, Results figure |
| LIBERO scope | 40 tasks, 2,000 rollouts | Table 1 | Results, Results figure |
| LIBERO WARM suite scores | Spatial 99.2%, Object 100.0%, Goal 99.2%, Long 98.8% | Table 1 | LIBERO breakdown, Results figure |
| LIBERO baselines (Overall / Long) | WLA-0 98.6/97.6, LingBot-VA 98.5/98.5, HiMem-WAM 97.7/94.5, Motus 97.7/97.6, Fast-WAM 97.6/95.2, π₀.₅ 96.9/92.4 | Table 1, Figure 1c | LIBERO breakdown, Results figure |
| Ablation totals (4 paired tasks, 200 trials) | WARM 175/200 (87.5%), Static-R 162/200 (81.0%), Visual-R 156/200 (78.0%) | Table 3 | Highlights, Analysis, Results figure |
| Ablation per-task scores | PBB 100/96/94, RB 98/90/88, PB 86/82/78, BT 66/56/52 | Table 3 | Analysis table |
| Bank expansion (same 200 starts) | WARM 85.0% → 87.5% (+2.5 pp); ReCAP 80.5% → 73.5% (−7.0 pp) | Figure 3a, Table B.2 | Mechanism diagnostics, Results figure |
| Gate medians & rejection (normal) | Applicable 0.54, inapplicable 0.03; 36.4% unsuitable rejected | Table C.7 | Mechanism diagnostics |
| Gate medians & rejection (similar) | Applicable 0.52, inapplicable 0.00; 50.5% unsuitable rejected | Figure C.2, Table C.7 | Mechanism diagnostics |
| Learned vs constant utility (similar) | 85.3% vs 74.0% (+11.3 pp) | Figure C.2, Table C.9 | Mechanism diagnostics |
| Retrieval count | 32 factual events (24 nearest views + 8 view+effect) | Figure 2 | Method diagram & text |
