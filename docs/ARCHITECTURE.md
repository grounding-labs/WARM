# WARM Architecture Overview

**WARM (World-Action-Retrospection Model)** extends a flow-matching world-action model with consequence-aware episodic memory. Instead of reusing demonstrations based on visual appearance alone, WARM separates *what should change next* from *which past motion can achieve it* and *how strongly that motion should guide action generation*.

---

## Four-Stage Decision Loop

At each replanning step $t$, WARM predicts an action chunk through four coupled stages:

1. **Read History & Infer Required Effect ($r_t$)**
   - A single forward pass of the video world-model backbone encodes the current observation $o_t$ and caches visual keys and values for action generation.
   - An episode-reading module attends over current visual features, robot state $q_t$, language instruction $\ell$, and bounded episode history $\mathcal{M}_t$ (retaining the initial scene anchor, salient interaction records, and recent executed-action summaries).
   - The demonstration bank is **masked on this first read**, ensuring the required change $r_t$ is determined purely from current context and episode history before inspecting any retrieved candidate.

2. **Effect-Guided Recall & Scene Adaptation**
   - Tasks with compatible control interfaces share a fixed demonstration bank of factual transitions pairing recorded action chunks with starting visual keys and spatial effect descriptors.
   - Retrieval constructs a compact shortlist combining closest visual matches with effect-aligned candidates so useful motions can enter even when surface appearance favors misleading demonstrations.
   - Shortlisted motions are adapted to the current scene to form candidate proposals.

3. **Match in Effect Space**
   - A consequence head predicts what each adapted proposal would accomplish in the **current scene** ($\hat{E}_{t,i}$) rather than relying solely on what happened in the original demonstration ($E_i$).
   - Candidates are ranked by contextual fit, demonstration continuity, and explicit effect compatibility with the required change $r_t$.

4. **Shared-Gate Source Transport & Closed-Loop Replanning**
   - Because ranking alone always selects a winner even when every candidate is unsuitable, a learned reliance score combines ranking confidence, effect compatibility, adaptation magnitude, and recent no-progress repetition into a continuous **shared gate** $g_t \in [0, 1]$.
   - The **same gate $g_t$** regulates both the stochastic flow source initialization and the candidate conditioning tokens fed into Action DiT.
   - When $g_t = 0$, candidate influence withdraws cleanly to the standard Gaussian prior and history-only context, preserving episode recollection without being misled by distractors.
   - After flow integration, the robot executes an action prefix, observes environment feedback, appends the transition to $\mathcal{M}_{t+1}$, and replans.

---

## Core Design Principles

| Principle | Role in WARM |
| --- | --- |
| **Causal first read** | The required effect $r_t$ is inferred before viewing retrieved motions, preventing retrieved distractors from distorting the goal. |
| **Factual event bank** | Every retrieved candidate is grounded in a recorded demonstration transition with explicit start state, action chunk, and observed effect. |
| **Scene-conditioned reassessment** | Proposals are judged by their predicted effect $\hat{E}_{t,i}$ in the *current* scene after adaptation, not just historical similarity. |
| **Coupled withdrawal** | Controlling both the flow source and decoder conditioning with a single shared gate $g_t$ allows clean fallback when no candidate applies. |
| **Stateful closed-loop memory** | Executed actions and observed outcomes accumulate in bounded episode recollection $\mathcal{M}_t$, resolving visually ambiguous states across tasks. |

---

## Interactive Walkthrough

Explore the animated architecture diagram, two-read attention visibility mask, and step-by-step decision trace on the **[WARM Interactive Project Page ↗](https://grounding-labs.github.io/warm-project/#method)**.
