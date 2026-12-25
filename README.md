<div align="center">
  <a href="assets/readme/warm-banner-light.svg" title="View full-size vector WARM hero banner">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-banner-dark.webp?v=2">
      <source media="(prefers-color-scheme: light)" srcset="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-banner-light.webp?v=2">
      <img src="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-banner-light.webp?v=2" alt="WARM hero banner: Learning Which Experiences to Reuse in World Action Models — 63/80 real-robot trials, 86.6% on RMBench, and 99.3% on LIBERO" width="100%">
    </picture>
  </a>

  <br>

  <p>
    <a href="https://grounding-labs.github.io/warm-project/"><img src="https://img.shields.io/badge/🌐_Project_Page-6A48A0?style=for-the-badge" alt="Project Page"></a>
    <a href="https://grounding-labs.github.io/warm-project/#demos"><img src="https://img.shields.io/badge/🎬_Real_Robot_Demos-3F7698?style=for-the-badge" alt="Real Robot Demos"></a>
    <a href="docs/ARCHITECTURE.md"><img src="https://img.shields.io/badge/🏗️_Architecture-298366?style=for-the-badge" alt="Architecture Overview"></a>
    <a href="docs/README_DATA_CHECK.md"><img src="https://img.shields.io/badge/📊_Benchmark_Data-D4722C?style=for-the-badge" alt="Benchmark Data"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/📜_MIT_License-B83B5E?style=for-the-badge" alt="MIT License"></a>
  </p>

  <p><a href="#-highlights">✨ Highlights</a> &nbsp;·&nbsp; <a href="#-method-overview">🧠 Method</a> &nbsp;·&nbsp; <a href="#-benchmark-results">📊 Results</a> &nbsp;·&nbsp; <a href="#-evidence-in-action">🤖 Evidence</a> &nbsp;·&nbsp; <a href="#-mechanism-analysis">🔬 Analysis</a> &nbsp;·&nbsp; <a href="#-citation">📚 Citation</a></p>
</div>

> [!NOTE]
> **WARM (World-Action-Retrospection Model) equips world-action models with a consequence-aware episodic memory.** Rather than matching past frames by raw appearance alone, WARM predicts the **required effect** of the current episode, retrieves factual past events whose predicted outcomes align with that goal, and learns a continuous **shared gate** to decide how strongly to reuse the selected action source.

---

## ✨ Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>🧭 Predict the Required Change</strong><br>
      <sub>An episode-reading head distills observations, instructions, and executed history into a concrete target effect <i>r<sub>t</sub></i>.</sub>
    </td>
    <td width="50%" valign="top">
      <strong>🔎 Retrieve by Consequence</strong><br>
      <sub>Factual events are retrieved by view and effect, then ranked by how well their predicted outcome matches <i>r<sub>t</sub></i> in the current scene.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>🎚️ Gate Reuse Continuously</strong><br>
      <sub>A learned gate <i>g<sub>t</sub></i> ∈ [0, 1] blends source initialization with Gaussian noise—reusing aligned motions while safely rejecting distractors.</sub>
    </td>
    <td width="50%" valign="top">
      <strong>🏆 Transfer Across Settings</strong><br>
      <sub>Achieves <strong>63/80</strong> real-robot successes, <strong>86.6%</strong> on RMBench, <strong>99.3%</strong> on LIBERO, and <strong>175/200</strong> in paired ablations.</sub>
    </td>
  </tr>
</table>

---

## 🧠 Method Overview

<div align="center">
  <a href="assets/readme/warm-method-light.svg" title="View full-size vector WARM architecture diagram">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-method-dark.webp?v=1">
      <source media="(prefers-color-scheme: light)" srcset="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-method-light.webp?v=1">
      <img src="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-method-light.webp?v=1" alt="WARM four-stage architecture: (a) Read history and retrieve 32 factual events, (b) Match predicted candidate effects against the required effect in effect space, (c) Fuse the winning source through a shared gate into Action DiT, and (d) Execute a prefix and append observations to replan" width="100%">
    </picture>
  </a>
</div>

<br>

<table>
  <tr>
    <td width="33.3%" valign="top">
      <strong>1️⃣ Read History &amp; Retrieve</strong><br><br>
      <sub>Encode episode history <i>M<sub>t</sub></i>, current view <i>o<sub>t</sub></i>, and state <i>q<sub>t</sub></i> to predict required effect <i>r<sub>t</sub></i>, then query 32 factual events (24 by view + 8 by view &amp; effect) and predict their outcomes <i>Ê<sub>t,i</sub></i>.</sub>
    </td>
    <td width="33.3%" valign="top">
      <strong>2️⃣ Match in Effect Space</strong><br><br>
      <sub>Compare candidate outcomes <i>Ê<sub>t,i</sub></i> directly against <i>r<sub>t</sub></i> in effect space so visually similar distractors are filtered out and the consequence-aligned winner <i>i*</i> is selected.</sub>
    </td>
    <td width="33.3%" valign="top">
      <strong>3️⃣ Gate, Generate &amp; Replan</strong><br><br>
      <sub>Transport source <i>μ<sub>i*</sub></i> into Action DiT via shared gate <i>g<sub>t</sub></i> ∈ [0, 1], execute an action prefix <i>h</i><sub>exec</sub>, append the new transition to <i>M<sub>t+1</sub></i>, and replan closed-loop.</sub>
    </td>
  </tr>
</table>

> 📐 **Architecture Overview:** Read [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the conceptual system design, four-stage decision flow, and core design principles behind WARM.

---

## 📊 Benchmark Results

<div align="center">
  <a href="assets/readme/warm-results-light.svg" title="View full-size vector WARM benchmark and analysis overview">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-results-dark.webp?v=1">
      <source media="(prefers-color-scheme: light)" srcset="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-results-light.webp?v=1">
      <img src="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-results-light.webp?v=1" alt="Four-panel quantitative results: (a) Real-robot 63/80 across 4 tasks, (b) RMBench 9-task radar at 86.6%, (c) LIBERO Overall vs Long scatter at 99.3%, and (d) Bank expansion scaling (+2.5 pp vs -7.0 pp) and component ablation (87.5%)" width="100%">
    </picture>
  </a>
</div>

<br>

| Benchmark | WARM (Ours) | Key Reference Baselines | Evaluation Scope |
| :--- | :---: | :--- | :--- |
| 🤖 **Real Robot** | **63 / 80** | π₀.₅ `44 / 80` · Fast-WAM `40 / 80` | 4 physical tasks · 20 trials / task |
| 🧩 **RMBench** | **86.6%** | MemoryWAM `83.0%` · DIM-WAM `69.8%` | 9 memory tasks · 900 rollouts |
| 🦾 **LIBERO** | **99.3%** | WLA-0 `98.6%` · LingBot-VA `98.5%` | 40 manipulation tasks · 2,000 rollouts |

<details>
<summary>📋 <strong>Expand per-task and per-suite breakdowns (Real Robot · RMBench · LIBERO)</strong></summary>

<br>

#### 🤖 Real-Robot Trials (20 trials per task · Figure 4c)

| Method | Banana to Box | Duck to Box | Return to Plate ★ | Same-Order Retrieval ★ | Total |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **WARM** | **17 / 20** | **16 / 20** | **15 / 20** | **15 / 20** | **63 / 80** |
| π₀.₅ | 14 / 20 | 13 / 20 | 8 / 20 | 9 / 20 | 44 / 80 |
| Fast-WAM | 13 / 20 | 12 / 20 | 7 / 20 | 8 / 20 | 40 / 80 |

<sub>★ Memory-dependent tasks where earlier placement or order determines the target: WARM completes <strong>30 / 40</strong> vs. 17 / 40 (π₀.₅) and 15 / 40 (Fast-WAM).</sub>

#### 🧩 RMBench Highlights (Table 2 · 9 tasks, 900 rollouts)

| Metric | WARM | MemoryWAM | DIM-WAM | EventVLA (VA) |
| :--- | :---: | :---: | :---: | :---: |
| 9-Task Overall Mean | **86.6%** | 83.0% | 69.8% | 67.8% |
| 4-Task Multi-History Mean | **87.3%** | 81.5% | — | — |
| Battery Try (Hardest Memory Task) | **65.0%** | 41.0% | 48.0% | 35.0% |

#### 🦾 LIBERO Suite Breakdown (Table 1 · 40 tasks, 2,000 rollouts)

| Method | Spatial | Object | Goal | Long | Mean |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **WARM** | **99.2%** | **100.0%** | **99.2%** | **98.8%** | **99.3%** |
| WLA-0 | 99.0% | **100.0%** | 97.8% | 97.6% | 98.6% |
| LingBot-VA | 98.5% | 99.6% | 97.2% | 98.5% | 98.5% |
| HiMem-WAM | 98.2% | 99.8% | 98.4% | 94.5% | 97.7% |
| Fast-WAM | 98.2% | **100.0%** | 97.0% | 95.2% | 97.6% |

</details>

> 📑 **Paper Provenance:** Every reported number is cross-checked against the paper and project page in [`docs/README_DATA_CHECK.md`](docs/README_DATA_CHECK.md).

---

## 🤖 Evidence in Action

<div align="center">
  <a href="assets/readme/warm-demo-light.svg" title="View full-size vector real-robot paired evidence">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-demo-dark.webp?v=1">
      <source media="(prefers-color-scheme: light)" srcset="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-demo-light.webp?v=1">
      <img src="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-demo-light.webp?v=1" alt="Paired real-robot Return-to-Plate trials showing Start, identical ambiguous Now layout, WARM effect-guided recall, and executed return to the right plate versus the front plate" width="100%">
    </picture>
  </a>
</div>

<br>

Two physical rollouts reach an **identical current observation** (banana centered between three empty plates), yet require opposite return targets determined strictly by earlier episode history. Watch the full uncut rollouts and wrist-camera feeds on the **[Interactive Project Page Demos ↗](https://grounding-labs.github.io/warm-project/#demos)**.

---

## 🔬 Mechanism Analysis

WARM separates **consequence-aligned retrieval** from **gated adaptive reuse**. Across four paired diagnostic tasks (200 trials total, Table 3), WARM reaches **175 / 200 (87.5%)**, outperforming appearance-only retrieval (`Visual-R`, `156 / 200`) and static reuse (`Static-R`, `162 / 200`):

| Selector | Put Back | Rearrange | Press Btn | Battery Try | Mean | Total |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Visual-R *(visual only)* | 94% | 88% | 78% | 52% | 78.0% | 156/200 |
| Static-R *(fixed reuse)* | 96% | 90% | 82% | 56% | 81.0% | 162/200 |
| **WARM** *(effect + gate)* | **100%** | **98%** | **86%** | **66%** | **87.5%** | **175/200** |

<details>
<summary>🧪 <strong>Expand controlled diagnostics (Bank Expansion · Distractors · Gate Quality)</strong></summary>

<br>

| Controlled Study | WARM Result | Reference / Comparison | Paper Source |
| :--- | :--- | :--- | :--- |
| 📈 **Bank Expansion** *(same 200 starts)* | `85.0%` → **87.5%** (`+2.5 pp`) | ReCAP `80.5%` → `73.5%` (`−7.0 pp`) | Figure 3a · Table B.2 |
| 🛡️ **Normal Retrieval (Gate Median)** | Applicable **0.54** · Inapplicable `0.03` | `36.4%` unsuitable actions rejected | Table C.7 |
| 🧲 **Similar Distractors (Gate Median)** | Applicable **0.52** · Inapplicable `0.00` | **50.5%** unsuitable actions rejected | Figure C.2 · Table C.7 |
| 🎚️ **Utility Under Similar Distractors** | Learned utility **85.3%** | Constant utility `74.0%` (`+11.3 pp`) | Figure C.2 · Table C.9 |

Explore all interactive diagnostic charts in the **[Project Page Analysis Section ↗](https://grounding-labs.github.io/warm-project/#analysis)**.

</details>

---

## 📚 Citation

If you find **WARM** helpful for your research, robotics benchmarks, or world-action model projects, please consider citing our work—and if you enjoy this project, **drop us a ⭐ Star on GitHub!**

<details open>
<summary>📋 <strong>BibTeX</strong> &nbsp;(also available in <a href="CITATION.cff"><code>CITATION.cff</code></a>)</summary>

```bibtex
@misc{li2026warm,
  title  = {Learning Which Experiences to Reuse in World Action Models},
  author = {Li, Wenzhan and Zuo, Haomin and Zheng, Zijie and Liang, Zijian and Tan, Zhanhong and Chen, Yujie and Zhang, Ruimao and Guo, Yulan},
  year   = {2026},
  url    = {https://grounding-labs.github.io/warm-project/},
  note   = {WARM: World-Action-Retrospection Model}
}
```

</details>

<div align="center">
  <br>
  <strong>🌟 Enjoying WARM?</strong> If this project helps your research, please consider giving us a <a href="https://github.com/grounding-labs/WARM"><strong>⭐ Star</strong></a>!
</div>

---

## 📄 License

This repository and its documentation and visual assets are distributed under the **[MIT License](LICENSE)**.

---

<div align="center">
  <a href="https://grounding-labs.github.io/warm-project/" title="WARM — Built with Grounding Labs and collaborating institutions">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-footer-dark.webp?v=1">
      <source media="(prefers-color-scheme: light)" srcset="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-footer-light.webp?v=1">
      <img src="https://grounding-labs.github.io/warm-project/assets/readme-cdn/warm-footer-light.webp?v=1" alt="Grounding Labs and collaborating institutions: Sun Yat-sen University, Shenzhen Loop Area Institute, Yuling Technology, Tsinghua University, and ETH Zurich" width="660">
    </picture>
  </a>
  <br><br>
  <p><a href="https://grounding-labs.github.io/warm-project/">🌐 Project Page ↗</a> &nbsp;·&nbsp; <a href="docs/ARCHITECTURE.md">🏗️ Architecture ↗</a> &nbsp;·&nbsp; <a href="docs/README_DATA_CHECK.md">📊 Benchmark Data ↗</a> &nbsp;·&nbsp; <a href="LICENSE">📜 MIT License ↗</a></p>
</div>
