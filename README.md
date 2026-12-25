<div align="center">

# Awesome Solved JEPA

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome) [![Official release pending](https://img.shields.io/badge/Release-pending-orange.svg)](#original-announcement) [![Community projects](https://img.shields.io/badge/Projects-26-blue.svg)](#community-projects) [![Community resources](https://img.shields.io/badge/Resources-8-1A8F7E.svg)](#community-resources-and-trackers) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)

**Community projects and resources inspired by Junhan Sun’s JEPA announcement.**

English · [简体中文](README.zh-CN.md)

[Post][sun] · [Status](#original-announcement) · [Projects](#community-projects) · [Resources](#community-resources-and-trackers) · [Timeline](#discussion-on-x)

</div>

<p align="center">
  <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/04_demo2_voice_speed_control.gif"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/04_demo2_voice_speed_control.gif" width="100%" alt="Three simulated drawer trials with gentle, steady and urgent text prompts"></a><br>
  <b>Community demo · Same drawer, three speeds</b><br>
  <sub>2.04 · 3.57 · 8.95 cm/s</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/03_demo1_same_room_3_fates.gif"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/03_demo1_same_room_3_fates.gif" width="100%" alt="The same starting scene leads to three different actions in MuJoCo"></a><br>
      <b>Three tasks</b>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/06_demo4_bimanual_handoff_and_limit.gif"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/06_demo4_bimanual_handoff_and_limit.gif" width="100%" alt="Two arms passing a red block, with a disturbance and with identical distractors"></a><br>
      <b>Block handoff</b>
    </td>
  </tr>
</table>

<p align="center"><sub>MuJoCo demos by <a href="https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/README.md">vanwayplus/open_solved_jepa</a> · Click any preview for the original GIF</sub></p>

## Contents

- [Original announcement](#original-announcement)
- [Community projects (26)](#community-projects)
  - 🦾 [open_solved_jepa](#open_solved_jepa) · Language-guided manipulation
  - 🔬 [tiny-mm-jepa](#tiny-mm-jepa) · Multimodal learning
  - 🍽️ [jepa-audit](#audit) · Plate reversal test
  - 🦾 [open-solved-jepa-repro](#repro) · MuJoCo replication
  - 🧩 [split-jepa-world-models](#split-jepa) · Multimodal skill recognition
  - 🔬 [jepa-flow-robotwin](#jepa-flow-robotwin) · RoboTwin bimanual stress tests
  - 🔬 [solved-jepa-robotics](#solved-jepa-robotics) · Six-simulator visual control
  - 🔬 [Sun-JEPA Reappear](#sun-jepa-reappear) · Public checkpoint audit
  - 🔬 [jepa-independent-verification](#jepa-independent-verification) · SADL checkpoint and robustness audit
  - 🔬 [jepa-p-sadl](#jepa-p-sadl) · Tangent-space prototype
  - 🦾 [JEPA-Robot](#jepa-robot) · LIBERO replication and fusion ablation
  - 🦾 [Omni-JEPA](#omni-jepa) · Tabletop reversal and control
  - 🔬 [ETA-JEPA](#eta-jepa) · Grid9 planning audit
  - 🦾 [Open-JEPA-VEM](#open-jepa-vem) · Memory under camera blackout
  - 🔬 [JEPA-Lite](#jepa-lite) · CPU-trained text prototype
  - 🔬 [Push-T JEPA](#pusht-jepa) · Supply regularization ablation
  - 🔬 [INTACT action-head fine-tuning](#intact-head-finetune) · Search-free control audit
  - 🔬 [SP-SDL](#sp-sdl) · SADL regularizer and LIBERO-40
  - 🦾 [INTACT-Zero-Hi3403](#intact-zero-hi3403) · NPU deployment
  - 🔬 [StreamSADL](#streamsadl) · Batch normalization and collapse audit
  - 🦾 [Sphere-WM](#sphere-wm) · LIBERO-10 camera blackout
  - 🔬 [LatentLab](#latentlab) · Ten-task MuJoCo comparison
  - 🔬 [JEPA Ball Lab](#jepa-ball-lab) · Goal-state difference ablation
  - 🔬 [jepa-gramreg](#jepa-gramreg) · Multitask visual control
  - 🔬 [WXY-JEPA](#wxy-jepa) · Guarded planning in 2-D pushing
  - 🔬 [JEPA-RSI](#jepa-rsi) · Latent reranking for text and code
- [Community resources and trackers (8)](#community-resources-and-trackers)
  - 🧭 [JEPA Radar](#jepa-radar) · Interactive guide
  - 📚 [solved-jepa](#solved-jepa) · Event archive
  - 🔔 [jepa-watch](#jepa-watch) · Release alerts
  - 📝 [junhan_sun_jepa](#junhan-sun-jepa) · Evidence summary
  - 📚 [Has JEPA been solved?](#has-jepa-been-solved) · Visual field guide
  - 🧭 [JEPA Solved Tracker](#jepa-solved-tracker) · Release status board
  - 📚 [World Model Atlas](#world-model-atlas) · Checkpoint index and verification rubric
  - 📚 [JEPA reproducibility audit](#jepa-reproducibility-audit) · Claim and evidence registry
- [Discussion on X](#discussion-on-x)
- [Contributing](#contributing)

## Original announcement

> **I’ve completely solved JEPA.**<br>
> A new era—the multimodal era—is coming. I will open-source it.

**[Junhan Sun][sun-profile] · December 13, 2026**<br>
[Original post][sun] · [Yann LeCun’s reply][eyes] · [X topic][topic]

Sun is a PhD student at Zhejiang University. His [research advisors][advisors] are [Prof. Guofeng Zhang][guofeng] at Zhejiang University and [Asst. Prof. Hao Zhao][hao-zhao] at Tsinghua University’s Institute for AI Industry Research (AIR).

> [!IMPORTANT]
> **December 25, 2026** · We found no official paper, code or weights released for this announcement. Sun did not define “solved” in the post. The projects below are independent experiments. None is a verified reproduction of the announced work.
>
> Checked [Sun’s GitHub][sun-github], [ZJU3DV][lab-github], [arXiv][sun-arxiv] and [Sun’s Hugging Face account][sun-weights]. The [SADL updates][sadl-dec-update] and [INTACT-JEPA fix][intact-dec-update] merged on December 19 (Beijing time) maintain the earlier releases. SADL corrected Direct rollout alignment and updated evaluation sampling. INTACT-JEPA aligned rollout history, restored evaluation defaults and updated installation and data instructions.
>
> **December 23** · [Sun posted INTACT-Zero demos][intact-zero-post]. The [project page][intact-zero-site] describes a roughly 18-million-parameter policy trained from scratch on 500–1,000 simulated trajectories per task and deployed on physical robots without real-world fine-tuning. The [public repository snapshot][intact-zero-source] contains the site and media. We found no associated paper, model code or weights, and Sun’s demo post does not link INTACT-Zero to the December 13 release promise.

## Community projects

The descriptions and results below come from the authors’ READMEs and reports.

<a name="open_solved_jepa"></a>

### ⭐ open_solved_jepa [![GitHub stars](https://img.shields.io/github/stars/vanwayplus/open_solved_jepa.svg?style=social)](https://github.com/vanwayplus/open_solved_jepa)

[Repository][solved] · [README][solved-readme] · [Technical report][report] · [中文 FAQ][faq] · [Benchmark][bench]

**By vanwayplus** · From the [project README][solved-readme]

> An independent, zero-search PyTorch & 3D MuJoCo reproduction and stress-test audit of **Tangent-Bundle Language Grounding for JEPA Action World Models** across all **40 `LIBERO` 3D manipulation tasks** (`LIBERO-Spatial`, `LIBERO-Object`, `LIBERO-Goal`, `LIBERO-10`, 360 live closed-loop rollouts) plus a **3-camera Bimanual Red-Block Handoff & Clutter Stress Test**.

- **Language grounding.** The project builds on SADL and INTACT-JEPA. It aligns language with the change in visual state (Δz) using frozen SigLIP text embeddings.
- **Original LIBERO benchmark.** The project reports **51.7%** closed-loop success for Platonic INTACT (V0), **17.5%** for static alignment and **38.3%** for the visual-goal oracle with future frames. Platonic INTACT reached **16.7%** on the long-horizon LIBERO-10 suite.
- **[V1 comparison][v1].** With 20 demonstrations per task and 120 closed-loop trials per variant across 40 LIBERO tasks, the author reports **48/120** successes (**40.0%**) for synchronous V1 and **53/120** (**44.2%**) for [dual-rate V1][dual]. Both fell short of V0 at **62/120** (**51.7%**).
- **[Centered Δz update][centered-readme].** With 20 demos per task and 120 rollouts per variant, the template-free V0 reached **46.7%** on [LIBERO-40][centered-libero] and **23.3%** on LIBERO-10. In a separate [800-rollout MuJoCo test][centered-reversal], the bilinear head scored **75.0%** on the four aligned antonym pairs by requiring success in both directions, versus **26.6%** for static alignment and **0.0%** with one-way training data. [Original reversal GIF][centered-gif].
- **[Drawer demo][gif].** The README reports a **4.39×** speed ratio between the fastest and slowest runs. In the [trial log][trials], only the fastest run opened the drawer, at step 122. The other two timed out at 340.

<p align="center">
  <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/00_architecture_alignment.png"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/00_architecture_alignment.png" width="100%" alt="open_solved_jepa · Architecture and tangent-space alignment"></a><br>
  <sub>open_solved_jepa · Architecture and tangent-space alignment</sub>
</p>

<details>
<summary><strong>Original benchmark figure, code and trial records</strong></summary>

<p align="center">
  <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/02_three_panel_benchmark.png"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/02_three_panel_benchmark.png" width="100%" alt="open_solved_jepa · LIBERO results, alignment and action reversal"></a><br>
  <sub>open_solved_jepa · LIBERO results, alignment and action reversal</sub>
</p>

[Speed control][speed] · [Trial log][trials] · [Training][train] · [Data split][split] · [Evaluation][eval] · [LIBERO results][tasks]

</details>

<br>

<a name="tiny-mm-jepa"></a>

### ⭐ tiny-mm-jepa [![GitHub stars](https://img.shields.io/github/stars/mingyangbj/tiny-mm-jepa.svg?style=social)](https://github.com/mingyangbj/tiny-mm-jepa)

[Repository][tiny] · [README][tiny-readme] · [Quick start][tiny-start] · [Results JSON][results] · [Credits][notice]

**By mingyangbj** · Translated from the [Chinese README][tiny-readme]

> A lightweight, reproducible **JEPA + SADL prototype for learning and testing the fundamentals** (PyTorch, with native support for Apple Silicon MPS, CUDA and CPU).

- **Three experiments.** The author reimplemented SADL and SIGReg in PyTorch and built a **32 × 32** synthetic world with vision, text and radar. The experiments cover representation collapse, cross-modal learning and scaling.
- **[Cross-modal learning][exp].** With SADL in both runs, the author reports **59.8%** mean accuracy for vision-only training and **70.5%** for multimodal training on frozen visual features. Position R² was **0.48** and **0.94**, respectively.
- **Scaling.** The README reports mean visual probe accuracies of **69.2%**, **70.5%** and **72.0%** for the small, medium and large models.

<p align="center">
  <a href="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/multimodal_and_scaling.svg"><img src="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/multimodal_and_scaling.svg" width="100%" alt="tiny-mm-jepa · Cross-modal learning and model scaling"></a><br>
  <sub>tiny-mm-jepa · Cross-modal learning and model scaling</sub>
</p>

<details>
<summary><strong>Original collapse figure, experiment code and results</strong></summary>

<p align="center">
  <a href="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/collapse_dynamics.svg"><img src="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/collapse_dynamics.svg" width="100%" alt="tiny-mm-jepa · Representation collapse and SADL"></a><br>
  <sub>tiny-mm-jepa · Representation collapse and SADL</sub>
</p>

[Experiment 2][exp] · [Setup][setup] · [Metrics][metrics] · [Vision-only run][vision] · [Multimodal run][multi]

</details>

<br>

<a name="audit"></a>

### ⭐ jepa-audit [![GitHub stars](https://img.shields.io/github/stars/leehomyc/jepa-audit.svg?style=social)](https://github.com/leehomyc/jepa-audit)

**By leehomyc** · [Repository][audit] · [README][audit-readme] · [Plate test][audit-source]

> A JEPA replication with a simple object-level test.

The authors trained [open_solved_jepa][solved] in simulation. In **10 paired rollouts** from matching starts, switching from “push” to “pull” moved the gripper back at least 2 cm in **10/10** trials and the plate in **0/10**. At a 1 cm threshold, **3/10** plates qualified.

![Matched trials with continued pushing on the left and a retreating gripper on the right][audit-image]

<br>

<a name="repro"></a>

### ⭐ open-solved-jepa-repro [![GitHub stars](https://img.shields.io/github/stars/chenlongsong0725/open-solved-jepa-repro.svg?style=social)](https://github.com/chenlongsong0725/open-solved-jepa-repro)

**By chenlongsong0725** · [Repository][repro] · [Report (Chinese)][repro-report] · [Interactive demos (Chinese)][repro-source]

> Trained from scratch for 2,200 steps on a single H100 in a cluster, with offline caching and real-time 3D MuJoCo rendering in closed loop.

The author reran [open_solved_jepa][solved] and reports success on **3/3** tasks starting from identical images with different instructions. In a separate offline test of 180 antonym pairs, the action reversal rate was **66.1%** overall and **0%** for “open” versus “close”.

![Training curves, action reversal by antonym pair and drawer speed by prompt][repro-image]

<br>

<a name="split-jepa"></a>

### ⭐ split-jepa-world-models [![GitHub stars](https://img.shields.io/github/stars/atveit/split-jepa-world-models.svg?style=social)](https://github.com/atveit/split-jepa-world-models)

**By atveit** · [Repository][split-jepa] · [README][split-jepa-readme] · [CALVIN results][split-jepa-source]

> Split-JEPA World Models across Vision, Robotics, Neural Games, Text, and Code

The author cites Sun’s December teaser and earlier SADL and INTACT work. On CALVIN (ABC → D, 900 episodes), the author reports **35.0%** accuracy for vision-only training, **40.0%** with shuffled text and **54.2%** with paired text. The test identifies 34 skills from vision alone and does not measure task completion.

![CALVIN skill recognition and cross-modal retrieval results][split-jepa-image]

<br>

<a name="jepa-flow-robotwin"></a>

### ⭐ jepa-flow-robotwin [![GitHub stars][jepa-flow-robotwin-stars]][jepa-flow-robotwin]

**By sudomarcma** · [Repository][jepa-flow-robotwin] · [README][jepa-flow-robotwin-readme] · [Benchmark][jepa-flow-robotwin-results] · [Stress-test logs][jepa-flow-robotwin-stress]

> JEPA-Flow-50: Independent Bimanual Verification of the “Solved JEPA” Claim on RoboTwin 2.0

Inspired by [open_solved_jepa][solved], the author trained a flow-matching policy with frozen Meta V-JEPA 2 features. Across 10 selected RoboTwin 2.0 tasks in SAPIEN, the policy succeeded in **48/100** Easy and **6/100** Hard rollouts, with no pixel augmentation during training. In matched stress tests, neither of two mid-run “pull back” prompts reversed motion, and both prompts in the same-scene branching test reached for the red block.

![The robot continues placing the cup after the prompt switches to pull back][jepa-flow-robotwin-image]

<br>

<a name="solved-jepa-robotics"></a>

### ⭐ solved-jepa-robotics [![GitHub stars][solved-jepa-robotics-stars]][solved-jepa-robotics]

**By primorLee** · [Repository][solved-jepa-robotics] · [README][solved-jepa-robotics-readme] · [Benchmark tables][solved-jepa-robotics-results] · [Policy code][solved-jepa-robotics-policy]

> One 7.87M End-to-End CNN Across 6 Physics Simulators

The author credits [open_solved_jepa][solved] for representation training ideas. Across 92 tasks in six simulators, the two-frame, task-conditioned RGB policy reports **42.0%** closed-loop success for the baseline CNN, **66.5%** for behavior cloning with the JEPA losses and **82.5%** after DAgger, including **60.0%** on ManiSkill3. The highest score includes DAgger training, and the policy uses task-specific conditioning. The study did not evaluate open-language prompts.

![Examples of robot control across six physics simulators][solved-jepa-robotics-image]

<br>

<a name="sun-jepa-reappear"></a>

### ⭐ Sun-JEPA Reappear [![GitHub stars][sun-jepa-reappear-stars]][sun-jepa-reappear]

**By Spirtxiaoqi7** · [Repository][sun-jepa-reappear] · [README][sun-jepa-reappear-readme] · [Results CSV][sun-jepa-reappear-results] · [Methods][sun-jepa-reappear-methods]

> I started by testing what his team had already released.

The author revisits the December 13 claim through released checkpoints and separate retraining experiments. On four simulated tasks with a strict success criterion and a goal refreshed every five steps, the correct-goal run succeeded in **3,249/3,600** trials and the wrong-goal run met the original goal in **717/3,600**. In a larger-data TwoRoom retraining setup, adding SADL changed success from **296/300** to **292/300**. The results concern earlier public work.

<br>

<a name="jepa-independent-verification"></a>

### ⭐ jepa-independent-verification [![GitHub stars][jepa-independent-verification-stars]][jepa-independent-verification]

**By hallo-me** · [Repository][jepa-independent-verification] · [README][jepa-independent-verification-readme] · [Episode results][jepa-independent-verification-results] · [Source audit][jepa-independent-verification-audit]

> Independent verification of JEPA world models | SADL × INTACT Direct

The source audit checks the December announcement against earlier public releases. Using released November SADL weights and a custom evaluation adapter, the author reports **3,412/3,600** successes across Reacher, PushT, Cube and TwoRoom, with starting states reused across checkpoints. In a separate paired TwoRoom test with zero action history, success fell from **60/60** on original images to **20/60** with half brightness and **20/60** with central occlusion.

<br>

<a name="jepa-p-sadl"></a>

### ⭐ jepa-p-sadl [![GitHub stars][jepa-p-sadl-stars]][jepa-p-sadl]

**By stepupgaming** · [Repository][jepa-p-sadl] · [README][jepa-p-sadl-readme] · [Cloth results][jepa-p-sadl-results] · [Alignment code][jepa-p-sadl-alignment]

> Independent Prototype JEPA-P + SADL World Model & Millisecond System-2 Planning Lab.

The prototype credits [open_solved_jepa][solved] for its tangent-space language alignment module. In a separate short-horizon simulated cloth benchmark with 128 held-out goals, INTACT Direct averaged **9.78 cm** vertex error and CEM-64 averaged **7.06 cm** with the jointly trained model. These are shape-goal control results.

<br>

<a name="jepa-robot"></a>

### ⭐ JEPA-Robot [![GitHub stars][jepa-robot-stars]][jepa-robot]

**By WPR001** · [Repository][jepa-robot] · [README][jepa-robot-readme] · [LIBERO report (Chinese)][jepa-robot-libero] · [RoboDojo logs][jepa-robot-robodojo]

> Search-Free Embodied JEPA World Models (Open-Source Release)

The authors reproduce [open_solved_jepa][solved]’s tangent-bundle policy and test a learned fusion variant with the same 1,800 training demonstrations. In 2,000 MuJoCo rollouts per model on LIBERO-40, the authors report **53.30%** for the first tangent-bundle run and **64.00%** for fusion. Fusion scored **27.6%** on LIBERO-10 and **0.00%** in the offline antonym reversal probe. A separate scaled fusion model transferred to RoboDojo with **0/50** successes on each of two tasks.

![Closed-loop success by LIBERO suite for the tangent-bundle and fusion models][jepa-robot-image]

<br>

<a name="omni-jepa"></a>

### ⭐ Omni-JEPA [![GitHub stars][omni-jepa-stars]][omni-jepa]

**By 172412593** · [Repository][omni-jepa] · [README][omni-jepa-readme] · [Benchmark report][omni-jepa-benchmarks]

> Collapse-Free Tangent-Bundle World Models with Anchor-Relative Reversal, Approximate Translation Equivariance, and Hierarchical Execution

Building on SADL and [open_solved_jepa][solved], the author tests continuous 2-D tabletop control. On 96 reverse-block trials from shared default starts, changing the stopping rule from absolute state to anchor-relative raised success from **2/96** to **72/96**. Forward pushes of the red block still succeeded in only **4/24** trials. The report also documents variance in a separate single-seed compound-task retraining experiment.

![Per-task results for tabletop reversal, spatial generalization and compound control][omni-jepa-image]

<br>

<a name="eta-jepa"></a>

### ⭐ ETA-JEPA [![GitHub stars][eta-jepa-stars]][eta-jepa]

**By plouis01** · [Repository][eta-jepa] · [README][eta-jepa-readme] · [Audit results][eta-jepa-results]

> A small JEPA world model and a planner, with an audit of how much of the score is learning.

The author cites the December 13 post and [open_solved_jepa][solved]. In CleanJepa’s Grid9 tests with 1,000 fresh tasks per benchmark, ETA-JEPA solved **975/1,000** L2 tasks with distant goals, the deterministic ceiling. A training-frame lookup table with the same planner solved **0/1,000** on that benchmark and kept up with ETA-JEPA on seven of the ten benchmarks. The results cover small grid worlds.

![Grid9 success counts for ETA-JEPA and a training-frame lookup table across ten benchmarks][eta-jepa-image]

<br>

<a name="open-jepa-vem"></a>

### ⭐ Open-JEPA-VEM [![GitHub stars][open-jepa-vem-stars]][open-jepa-vem]

**By Carlos Hu (ada-jh4026)** · [Repository][open-jepa-vem] · [README][open-jepa-vem-readme] · [Blind-start results][open-jepa-vem-results]

> Surprise-Gated Visual-Proprioceptive Episodic Memory for Latent World Models

The author extends [open_solved_jepa][solved] with a memory buffer. During a 20-tick camera blackout in LIBERO-10, using JEPA predictions to bridge missing observations raised success from **30% to 38%** on 50 development rollouts and **32% to 40%** on 50 blind rollouts. In a separate object-displacement test, resetting memory tied the Markov policy at **9%** over 100 pooled rollouts.

![LIBERO-10 success rates on development and blind starts under clean observations, camera blackout and object displacement][open-jepa-vem-image]

<br>

<a name="jepa-lite"></a>

### ⭐ JEPA-Lite [![GitHub stars][jepa-lite-stars]][jepa-lite]

**By Lei Qi (leiqi-ai)** · [Repository][jepa-lite] · [README (Chinese)][jepa-lite-readme] · [Evaluation code][jepa-lite-eval]

> A lightweight joint-embedding predictive architecture for text.

The author discusses Sun’s December 13 announcement and builds a CPU-trained text prototype from published SADL and INTACT ideas. After 299 pretraining steps and 300 readout steps on a four-document, 16,548-token corpus, the author reports an encoder effective rank of **117.04 out of 320** and character-level perplexity of **4.54** on the project corpus. The evaluation covers neither a public benchmark nor multimodal inputs.

<br>

<a name="pusht-jepa"></a>

### ⭐ Push-T JEPA [![GitHub stars][pusht-jepa-stars]][pusht-jepa]

**By zhengboju** · [Repository][pusht-jepa] · [README (Chinese)][pusht-jepa-readme] · [Research notes (Chinese)][pusht-jepa-notes] · [Rollout code][pusht-jepa-rollout]

> A vision–action model trained from scratch, with `sadl`, `no-supply` and `bc` runs.

The author checks the December 13 claim against public evidence and tests a vision-only Push-T model with an INTACT-style action head and a variance-based demand term. In a one-seed, 600-step CPU pilot, test action RMSE was **25.65** with the SADL-style loss, **26.78** without supply regularization and **25.59** with behavior cloning. All three scored **0/30** from matched starts at the **95%** target coverage threshold.

<br>

<a name="intact-head-finetune"></a>

### ⭐ INTACT action-head fine-tuning [![GitHub stars][intact-head-finetune-stars]][intact-head-finetune]

**By Kewei Duan (Keweid)** · [Repository][intact-head-finetune] · [README][intact-head-finetune-readme] · [PushT comparison][intact-head-finetune-pusht] · [Cube analysis][intact-head-finetune-cube]

> Fine-tuning INTACT's action head for search-free control

With the released INTACT predictor frozen, fine-tuning only the action head raised search-free PushT success from **88.5% to 92.5%** on 1,000 confirmation episodes per base checkpoint across three checkpoints. On a prespecified set of 1,000 Cube episodes, success fell from **100.0% to 98.4%**. Adding an open-loop imitation term restored **100.0%** on that set.

<br>

<a name="sp-sdl"></a>

### ⭐ SP-SDL [![GitHub stars][sp-sdl-stars]][sp-sdl]

**By Yipeng Cheng (cryptoSUN2049)** · [Repository][sp-sdl] · [README][sp-sdl-readme] · [Benchmark tables][sp-sdl-benchmarks] · [Results JSON][sp-sdl-results]

> A Faster 1-Line Upgrade to SADL

Replacing the SADL regularizer with SP-SDL v3.3 raised LeWM CEM planning success from **59.50% to 75.83%** across 1,200 PushT, Cube, Reacher and TwoRoom episodes. In the author’s separate LIBERO-40 implementation, the first 120-episode comparison with two-step action chunks scored **67/120** with SP-SDL and **63/120** with SADL (paired p = 0.704). With five-step chunks, SP-SDL scored **56/120** and SADL **63/120** (paired p = 0.291). The author reports a legacy data-loader issue affecting **14.9%** of transitions identically across variants.

<br>

<a name="intact-zero-hi3403"></a>

### ⭐ INTACT-Zero-Hi3403 [![GitHub stars][intact-zero-hi3403-stars]][intact-zero-hi3403]

**By GitBubble** · [Repository][intact-zero-hi3403] · [README (Chinese)][intact-zero-hi3403-readme] · [Test report][intact-zero-hi3403-report] · [Board results][intact-zero-hi3403-results]

> INTACT-JEPA / SADL edge deployment kit for closed-loop world model inference entirely on the HiSilicon Hi3403 / SS928 NPU (OrangePi AIFLY).

The quantized SADL model ran on an OrangePi 3403 board while the tasks ran in simulation. It matched the PyTorch FP32 baseline on TwoRoom (**10/10**) and PushT (**8/10**). The reconstructed three-camera INTACT-Zero model was benchmarked on the board for module parity and latency. The closed-loop counts above are for the public SADL model.

![TwoRoom, PushT and UR5e simulation demos driven by the Hi3403 board][intact-zero-hi3403-image]

<br>

<a name="streamsadl"></a>

### ⭐ StreamSADL [![GitHub stars][streamsadl-stars]][streamsadl]

**By thahoa04** · [Repository][streamsadl] · [README][streamsadl-readme] · [TwoRoom results][streamsadl-results]

> Gauge-Locked, Dropout-Invariant & Streaming-Covariance Supply-Demand Regularization for JEPA

On the public SADL TwoRoom data, the authors trained ViT-Tiny for 380 steps with 64 frames per batch. StreamSADL raised the projector’s amplitude-gated effective rank (RankMe) from **55.56 to 90.64** versus vanilla BatchNorm SADL, while saved-checkpoint action MSE worsened from **0.3504 to 0.5626**. The run measured prediction and representation statistics on recorded data.

<br>

<a name="sphere-wm"></a>

### ⭐ Sphere-WM [![GitHub stars][sphere-wm-stars]][sphere-wm]

**By William Muskus (William-muskus)** · [Repository][sphere-wm] · [README][sphere-wm-readme] · [Protocol][sphere-wm-protocol] · [Blackout results][sphere-wm-results]

> Curved world models on a Fisher-Rao Principal Bundle

The project uses [open_solved_jepa][solved]’s MuJoCo test harness. With the agent-view camera occluded for 40% of the episode in 50 LIBERO-10 trials, additive fusion raised success from **7/50 to 18/50** compared with joint fusion using the same checkpoint and no retraining. Both configurations scored **0/5** on each of two tasks.

<br>

<a name="latentlab"></a>

### ⭐ LatentLab [![GitHub stars][latentlab-stars]][latentlab]

**By Wayne Jin (WayneJin0918)** · [Repository][latentlab] · [README][latentlab-readme] · [Robotics benchmark][latentlab-robo] · [Results JSON][latentlab-results]

> Why JEPA, What JEPA: an open, reproducible benchmark &amp; toolbox for JEPA

LatentBench-Robo compares language and visual-goal variants inspired by [open_solved_jepa][solved] on ten MuJoCo tasks across three seeds. The language variant scored **11.7%** on the five Simple tasks and **0.0%** on the five Hard tasks. The visual-goal variant, given an oracle goal frame, scored **8.3%** and **0.6%**, respectively. Both are community implementations.

<br>

<a name="jepa-ball-lab"></a>

### ⭐ JEPA Ball Lab [![GitHub stars][jepa-ball-lab-stars]][jepa-ball-lab]

**By yhklag** · [Repository][jepa-ball-lab] · [README (Chinese)][jepa-ball-lab-readme] · [Lesson 36 results][jepa-ball-lab-results]

> Learn self-supervised learning step by step with motion prediction, random backgrounds and reversed trajectories.

Lesson 36 adapts [open_solved_jepa][solved]’s state differences to a single simulated ball and a visual goal. The authors used images and a direct action head in **12,288** trials across three seeds and four shifted conditions. Averaging the paired comparisons with and without auxiliary prediction, they reported **0.012 percentage points** higher success with relative goal features than with absolute ones. Averaged across both goal representations, auxiliary prediction raised success by **0.110 percentage points**.

![Ball trajectories under familiar physics, drag, gravity and a hidden barrier][jepa-ball-lab-image]

<br>

<a name="jepa-gramreg"></a>

### ⭐ jepa-gramreg [![GitHub stars][jepa-gramreg-stars]][jepa-gramreg]

**By TPFLegionaire** · [Repository][jepa-gramreg] · [README][jepa-gramreg-readme] · [Three-camera results][jepa-gramreg-results]

> A pure-PyTorch plugin layer for action-conditioned JEPA world models.

The authors compare a controllability-based regularizer with a co-trained SADL baseline using an INTACT-style action head. In the v1.5 three-camera benchmark, with five seeds and 120 trials per condition, full visual shift gave **59.17%** per-task docking success within 4 cm versus **50.00%** for SADL. On the clean digital twin, the same comparison gave **63.33%** versus **90.83%**.

![jepa-gramreg v1.5 results for clean, shifted and camera-blackout conditions][jepa-gramreg-image]

<br>

<a name="wxy-jepa"></a>

### ⭐ WXY-JEPA [![GitHub stars][wxy-jepa-stars]][wxy-jepa]

**By WXY-JEPA Contributors (chy3xyz)** · [Repository][wxy-jepa] · [README][wxy-jepa-readme] · [Experiment report][wxy-jepa-results]

> A Tri-Source World Model · 物 → 象 → 义

The authors test an INTACT-style intent head and SADL in a 32 × 32 synthetic pushing task. Across three CPU seeds, the combined model with one-step guarded planning averaged **66.67%** success, versus **28.33%** for the base model with CEM. The combined model’s greedy controller averaged **49.44%**. The guarded comparison changes both the learned model and the planner.

<br>

<a name="jepa-rsi"></a>

### ⭐ JEPA-RSI [![GitHub stars][jepa-rsi-stars]][jepa-rsi]

**By Chleba** · [Repository][jepa-rsi] · [README][jepa-rsi-readme] · [Engineering report][jepa-rsi-report] · [Evaluation JSON][jepa-rsi-results]

> Post-training on a single RTX 5090

The project adapts the tangent predictor from [open_solved_jepa][solved] to rerank written solutions. Using 4 samples per task across 104 tasks, the authors report that estimated `pass@1` rose from **53.61%** for the baseline to **65.87%** for v2 overall, but fell from **45.8% to 40.3%** on the 18 LiveCodeBench v6 tasks. On the 30 tasks with both correct and incorrect candidates, the v2 verifier selected a correct answer on **24/30** without executing the candidates.


## Community resources and trackers

<a name="jepa-radar"></a>

### JEPA Radar [![GitHub stars](https://img.shields.io/github/stars/wenyu-robot/jepa-radar.svg?style=social)](https://github.com/wenyu-robot/jepa-radar)

**By wenyu-robot** · [Repository][radar] · [README][radar-readme] · [Interactive site (Chinese)][radar-site]

This interactive guide traces 11 milestones in JEPA research, covering work by Yann LeCun and Junhan Sun’s team. Adjust supply and demand in the SADL simulator or compare INTACT with CEM search.

> **Speculative analysis.** The author’s predictions about future model capabilities remain unverified.

<p align="center">
  <a href="https://wenyu-robot.github.io/jepa-radar/"><img src="https://raw.githubusercontent.com/wenyu-robot/jepa-radar/08820ab631ebe9d26404d7fcde1498990e6b14ba/og-cover.png" width="600" alt="JEPA Radar cover in Chinese, linking to the interactive research guide"></a><br>
  <sub>JEPA Radar · Original cover by wenyu-robot</sub>
</p>

<a name="solved-jepa"></a>

### solved-jepa [![GitHub stars](https://img.shields.io/github/stars/hhxpoint/solved-jepa.svg?style=social)](https://github.com/hhxpoint/solved-jepa)

**By hhxpoint** · [Repository][archive] · [README][archive-readme] · [arXiv script][arxiv-script]

A community archive of the December 13 announcement and the discussion that followed. It brings together a timeline, posts, screenshots, paper figures and results from INTACT and SADL. The included script fetches recent JEPA papers from arXiv.

<a name="jepa-watch"></a>

### jepa-watch [![GitHub stars](https://img.shields.io/github/stars/hcpdf/jepa-watch.svg?style=social)](https://github.com/hcpdf/jepa-watch)

**By hcpdf** · [Repository][watch] · [Setup guide][watch-readme] · [Workflow][watch-workflow]

A GitHub Actions workflow that tracks Junhan Sun’s public releases. It sends DingTalk notifications for new GitHub repositories or pushes, new Hugging Face models or datasets, and new arXiv papers listing Sun as an author.

<a name="junhan-sun-jepa"></a>

### junhan_sun_jepa [![GitHub stars](https://img.shields.io/github/stars/ThePeeps191/junhan_sun_jepa.svg?style=social)](https://github.com/ThePeeps191/junhan_sun_jepa)

**By ThePeeps191** · [Repository][junhan-sun-jepa] · [README][junhan-sun-jepa-readme] · [Page source][junhan-sun-jepa-source]

> A one-page summary of Junhan Sun's December 2026 claim to have "completely solved" JEPA: what he said, what leaked, what the unofficial code shows, and what is still missing.

The author marks paraphrased chat messages as unverified.

<a name="has-jepa-been-solved"></a>

### Has JEPA been solved? [![GitHub stars][has-jepa-been-solved-stars]][has-jepa-been-solved]

**By alexisdpc** · [Repository][has-jepa-been-solved] · [README][has-jepa-been-solved-readme] · [Technical notes source][has-jepa-been-solved-notes] · [Online guide][has-jepa-been-solved-site]

> A visual field guide to Junhan Sun’s December announcement and the research that preceded it.

Alexis Plascencia’s guide uses an animated falling-glass example to explain latent prediction and representation collapse. The accompanying technical notes work through the equations and link to the papers.

<a name="jepa-solved-tracker"></a>

### JEPA Solved Tracker

**By JEPA Solved Tracker** · [Website][jepa-solved-tracker] · [Paper reading list][jepa-solved-tracker-papers]

> Status board, timeline and sources, with last-checked times.

An independent site that tracks paper, code, weights and independent reproduction separately. It links to Sun’s post, earlier SADL and INTACT work, and [open_solved_jepa][solved]. The December 20 reading list groups JEPA papers by year and topic and adds reading notes.

<a name="world-model-atlas"></a>

### World Model Atlas [![GitHub stars][world-model-atlas-stars]][world-model-atlas]

**By Gerry Burde (Gerry9000)** · [Repository][world-model-atlas] · [README][world-model-atlas-readme] · [Catalog JSON][world-model-atlas-catalog]

> A curated, 3-tier research atlas, open-weights checkpoint index, collapse-prevention benchmark ledger, and six-gate verification tracker for Joint-Embedding Predictive Architectures (JEPA) and latent world models.

The catalog records Sun’s December 13 claim as unverified and gives the author’s criteria for verification, including cross-modal transfer, hardware trials and independent replication. It indexes public checkpoints and distinguishes the status of the announcement from the results of community experiments.

<a name="jepa-reproducibility-audit"></a>

### JEPA reproducibility audit [![GitHub stars][jepa-reproducibility-audit-stars]][jepa-reproducibility-audit]

**By ToniAdreal** · [Repository][jepa-reproducibility-audit] · [README][jepa-reproducibility-audit-readme] · [Claim registry][jepa-reproducibility-audit-registry]

> Replication package: Auditing the reproducibility of JEPA research software

The registry records the release evidence available for Sun’s announcement as of December 19 and documents an audit of checkpoint loading in [open_solved_jepa][solved]. The upstream project subsequently changed how it [loads and saves checkpoints][solved-checkpoint-update]. The package also records pending replications of results from earlier JEPA projects.


## Discussion on X

December 2026 · Beijing time · [X topic][topic]

| UTC+8 | Author | Discussion |
| :--- | :--- | :--- |
| Dec 13<br>22:39 | Junhan Sun | [Announced][sun] that he had solved JEPA, mentioned the multimodal era and promised to open-source the work. |
| Dec 14<br>04:36 | Yann LeCun | [Replied to Sun][eyes] with 👀. |
| Dec 14<br>19:02 | Yann LeCun | In a [reply to another user in the same thread][wait], LeCun wrote, “We'll see the results.” |

> **Reported reaction** · According to [X榜单’s December 14 summary][zhao-report], Hao Zhao described the results as strong. As of December 15, we could not verify a direct public statement from either advisor about the announcement.

## Contributing

Have a community experiment, resource, tracker or official release update related to [Sun’s announcement][sun]? Send a pull request or share the source in [Issues](https://github.com/Tesla-SHT/awesome-solved-jepa/issues). **Negative results are welcome.**

**How to contribute via pull request**

1. **Fork** this repository and create a branch. Check [open pull requests](https://github.com/Tesla-SHT/awesome-solved-jepa/pulls) for duplicates.
2. **Edit** `README.md` and `README.zh-CN.md` using the [contribution guide](CONTRIBUTING.md). Credit the authors, use their description and pin original media to a commit.
3. **[Open a pull request](https://github.com/Tesla-SHT/awesome-solved-jepa/compare)** against `main`. Link the source and explain how it relates to the announcement.

<p align="center"><b><a href="#awesome-solved-jepa">Back to top ↑</a> · <a href="https://github.com/Tesla-SHT/awesome-solved-jepa/compare">Open a PR</a></b></p>

[sun]: https://x.com/DavidSunok47/status/2132123317746499813
[solved]: https://github.com/vanwayplus/open_solved_jepa
[tiny]: https://github.com/mingyangbj/tiny-mm-jepa
[sun-profile]: https://davidsunok.github.io/
[advisors]: https://www.sohu.com/a/1114724896_122189055
[guofeng]: https://person.zju.edu.cn/0009726
[hao-zhao]: https://air.tsinghua.edu.cn/info/1046/1945.htm
[zhao-report]: https://xbangdan.com/words/2026-12-14/#hw-3
[gif]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/assets/04_demo2_voice_speed_control.gif
[speed]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/src/eval_mujoco.py#L441-L470
[trials]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/results/demos_metrics.json#L40-L65
[train]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/src/train.py#L253-L310
[split]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/src/dataset.py#L291-L347
[eval]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/src/eval_mujoco.py#L290-L304
[tasks]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/results/mujoco_closedloop.json
[exp]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/README.md?plain=1#L64-L71
[setup]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/scripts/run_experiments.py#L127-L167
[metrics]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/src/mm_jepa/metrics.py#L161-L187
[vision]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/experiment_results.json#L2014-L2025
[multi]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/experiment_results.json#L2449-L2460
[topic]: https://x.com/i/trending/2132374702953787479
[eyes]: https://x.com/ylecun/status/2132212969824227661
[wait]: https://x.com/ylecun/status/2132431062282244154
[solved-readme]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/README.md
[report]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/docs/TECHNICAL_REPORT.md
[faq]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/docs/FAQ_CN.md
[bench]: https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/README.md?plain=1#L73-L101
[tiny-readme]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/README.md
[tiny-start]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/README.md?plain=1#L85-L101
[notice]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/NOTICE.md
[results]: https://github.com/mingyangbj/tiny-mm-jepa/blob/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/experiment_results.json
[radar]: https://github.com/wenyu-robot/jepa-radar
[radar-readme]: https://github.com/wenyu-robot/jepa-radar/blob/08820ab631ebe9d26404d7fcde1498990e6b14ba/README.md
[radar-site]: https://wenyu-robot.github.io/jepa-radar/
[archive]: https://github.com/hhxpoint/solved-jepa
[archive-readme]: https://github.com/hhxpoint/solved-jepa/blob/c8de6420db8b501d4ec5f97a6610a73328f83673/README.md
[arxiv-script]: https://github.com/hhxpoint/solved-jepa/blob/c8de6420db8b501d4ec5f97a6610a73328f83673/scripts/fetch_latest_jepa.py
[watch]: https://github.com/hcpdf/jepa-watch
[watch-readme]: https://github.com/hcpdf/jepa-watch/blob/8182c214237d3318ae27410de8a797e5cb721590/README.md
[watch-workflow]: https://github.com/hcpdf/jepa-watch/blob/8182c214237d3318ae27410de8a797e5cb721590/.github/workflows/jepa-watch.yml
[v1]: https://github.com/vanwayplus/open_solved_jepa/blob/3f4dbce6fc7209f7fca75a9f1de1b8c7edd332ec/README.md?plain=1#L70-L81
[dual]: https://github.com/vanwayplus/open_solved_jepa/blob/3f4dbce6fc7209f7fca75a9f1de1b8c7edd332ec/benchmarks/04_latency_optimization/v1_dualrate_libero_closedloop.json
[audit]: https://github.com/leehomyc/jepa-audit
[audit-readme]: https://github.com/leehomyc/jepa-audit/blob/98c4d2e05c4bc7fdc588e9a061d3380fb891be39/README.md
[audit-source]: https://github.com/leehomyc/jepa-audit/blob/98c4d2e05c4bc7fdc588e9a061d3380fb891be39/experiments/plate_test.py
[audit-image]: https://raw.githubusercontent.com/leehomyc/jepa-audit/98c4d2e05c4bc7fdc588e9a061d3380fb891be39/assets/plate-test.gif
[repro]: https://github.com/chenlongsong0725/open-solved-jepa-repro
[repro-report]: https://github.com/chenlongsong0725/open-solved-jepa-repro/blob/da5b47b46ecc8974b89712d941644845735ac1e8/index.html
[repro-source]: https://chenlongsong0725.github.io/open-solved-jepa-repro/
[repro-image]: https://raw.githubusercontent.com/chenlongsong0725/open-solved-jepa-repro/da5b47b46ecc8974b89712d941644845735ac1e8/assets/repro_metrics_summary.png
[split-jepa]: https://github.com/atveit/split-jepa-world-models
[split-jepa-readme]: https://github.com/atveit/split-jepa-world-models/blob/7bf4d5cbc4bcba62315b97418e522e707ec1da20/README.md
[split-jepa-source]: https://github.com/atveit/split-jepa-world-models/blob/7bf4d5cbc4bcba62315b97418e522e707ec1da20/artifacts/claim2_v2/claim2_v2_report.json
[split-jepa-image]: https://raw.githubusercontent.com/atveit/split-jepa-world-models/7bf4d5cbc4bcba62315b97418e522e707ec1da20/artifacts/claim2_v2/fig_claim2_v1_vs_v2.png
[junhan-sun-jepa]: https://github.com/ThePeeps191/junhan_sun_jepa
[junhan-sun-jepa-readme]: https://github.com/ThePeeps191/junhan_sun_jepa/blob/18f4bfb5b0d62040db2938ec226b2a2904358148/README.md
[junhan-sun-jepa-source]: https://github.com/ThePeeps191/junhan_sun_jepa/blob/18f4bfb5b0d62040db2938ec226b2a2904358148/index.html
[jepa-flow-robotwin]: https://github.com/sudomarcma/jepa-flow-robotwin
[jepa-flow-robotwin-stars]: https://img.shields.io/github/stars/sudomarcma/jepa-flow-robotwin.svg?style=social
[jepa-flow-robotwin-readme]: https://github.com/sudomarcma/jepa-flow-robotwin/blob/cf2973dfb1e3b075429ddf81bb0eb7fa8df7777d/README.md
[jepa-flow-robotwin-results]: https://github.com/sudomarcma/jepa-flow-robotwin/blob/cf2973dfb1e3b075429ddf81bb0eb7fa8df7777d/benchmarks/leaderboard.json
[jepa-flow-robotwin-stress]: https://github.com/sudomarcma/jepa-flow-robotwin/blob/cf2973dfb1e3b075429ddf81bb0eb7fa8df7777d/benchmarks/02_zero_shot_stress_tests/stress_metrics.json
[jepa-flow-robotwin-image]: https://raw.githubusercontent.com/sudomarcma/jepa-flow-robotwin/cf2973dfb1e3b075429ddf81bb0eb7fa8df7777d/assets/stress2_counterfactual_place_empty_cup.gif
[solved-jepa-robotics]: https://github.com/primorLee/solved-jepa-robotics
[solved-jepa-robotics-stars]: https://img.shields.io/github/stars/primorLee/solved-jepa-robotics.svg?style=social
[solved-jepa-robotics-readme]: https://github.com/primorLee/solved-jepa-robotics/blob/30bd27373eab9c6d3617642316d3daea8bcd7ede/README.md
[solved-jepa-robotics-results]: https://github.com/primorLee/solved-jepa-robotics/blob/30bd27373eab9c6d3617642316d3daea8bcd7ede/results/benchmarks.md
[solved-jepa-robotics-policy]: https://github.com/primorLee/solved-jepa-robotics/blob/30bd27373eab9c6d3617642316d3daea8bcd7ede/solved_jepa/unified_cnn_jepa.py
[solved-jepa-robotics-image]: https://raw.githubusercontent.com/primorLee/solved-jepa-robotics/30bd27373eab9c6d3617642316d3daea8bcd7ede/assets/teaser.jpg
[sun-jepa-reappear]: https://github.com/Spirtxiaoqi7/Sun-JEPA-Reappear
[sun-jepa-reappear-stars]: https://img.shields.io/github/stars/Spirtxiaoqi7/Sun-JEPA-Reappear.svg?style=social
[sun-jepa-reappear-readme]: https://github.com/Spirtxiaoqi7/Sun-JEPA-Reappear/blob/4a5eace056c10ece9661bb9c00be86fdd5d5b7a5/README.md
[sun-jepa-reappear-results]: https://github.com/Spirtxiaoqi7/Sun-JEPA-Reappear/blob/4a5eace056c10ece9661bb9c00be86fdd5d5b7a5/docs/summary.csv
[sun-jepa-reappear-methods]: https://github.com/Spirtxiaoqi7/Sun-JEPA-Reappear/blob/4a5eace056c10ece9661bb9c00be86fdd5d5b7a5/docs/methods.md
[jepa-independent-verification]: https://github.com/hallo-me/jepa-independent-verification
[jepa-independent-verification-stars]: https://img.shields.io/github/stars/hallo-me/jepa-independent-verification.svg?style=social
[jepa-independent-verification-readme]: https://github.com/hallo-me/jepa-independent-verification/blob/52ae96e7101238f5210aa7ddf68191a390a4723f/README.md
[jepa-independent-verification-results]: https://github.com/hallo-me/jepa-independent-verification/blob/52ae96e7101238f5210aa7ddf68191a390a4723f/results/episodes.csv
[jepa-independent-verification-audit]: https://github.com/hallo-me/jepa-independent-verification/blob/52ae96e7101238f5210aa7ddf68191a390a4723f/source_audit.md
[jepa-p-sadl]: https://github.com/stepupgaming/jepa-p-sadl
[jepa-p-sadl-stars]: https://img.shields.io/github/stars/stepupgaming/jepa-p-sadl.svg?style=social
[jepa-p-sadl-readme]: https://github.com/stepupgaming/jepa-p-sadl/blob/3c221ef8e785cd76998ddb0fe9f7fbbdf238e461/README.md
[jepa-p-sadl-results]: https://github.com/stepupgaming/jepa-p-sadl/blob/3c221ef8e785cd76998ddb0fe9f7fbbdf238e461/results_intact_cloth.json
[jepa-p-sadl-alignment]: https://github.com/stepupgaming/jepa-p-sadl/blob/3c221ef8e785cd76998ddb0fe9f7fbbdf238e461/jepa_core/platonic_intact.py
[has-jepa-been-solved]: https://github.com/alexisdpc/jepa
[has-jepa-been-solved-stars]: https://img.shields.io/github/stars/alexisdpc/jepa.svg?style=social
[has-jepa-been-solved-readme]: https://github.com/alexisdpc/jepa/blob/03b448aa04ea6dc670c68c9f77f6c0f128b8efed/README.md
[has-jepa-been-solved-notes]: https://github.com/alexisdpc/jepa/blob/03b448aa04ea6dc670c68c9f77f6c0f128b8efed/technical.html
[has-jepa-been-solved-site]: https://alexisdpc.github.io/jepa/
[jepa-solved-tracker]: https://jepasolved.com/
[sun-github]: https://github.com/DavidSunok
[lab-github]: https://github.com/zju3dv
[sun-arxiv]: https://arxiv.org/search/?query=Junhan+Sun&searchtype=author&order=-announced_date_first
[sun-weights]: https://huggingface.co/DavidSunok
[sadl-dec-update]: https://github.com/zju3dv/SADL/compare/dc19e23622091251d84ce31cf69b6f8c9e5c493c...193a50621ddfc47a5a5f07c5a93c700b2b22fefc
[intact-dec-update]: https://github.com/zju3dv/INTACT-JEPA/commit/69f8a2e96c00417a1df1b321e736d2e2634ebe30
[centered-libero]: https://github.com/vanwayplus/open_solved_jepa/blob/83d3af6bd679f65f5573591074dbd1e550533523/benchmarks/01_libero_40/v0_20shot_closedloop.json
[centered-reversal]: https://github.com/vanwayplus/open_solved_jepa/blob/83d3af6bd679f65f5573591074dbd1e550533523/benchmarks/02_unseen_language/bidirectional_zero_wlex_3d.json
[centered-readme]: https://github.com/vanwayplus/open_solved_jepa/blob/83d3af6bd679f65f5573591074dbd1e550533523/README.md
[centered-gif]: https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/83d3af6bd679f65f5573591074dbd1e550533523/assets/07_emergent_reversal_zero_wlex.gif
[jepa-robot]: https://github.com/WPR001/jepa_robotic_public
[jepa-robot-stars]: https://img.shields.io/github/stars/WPR001/jepa_robotic_public.svg?style=social
[jepa-robot-readme]: https://github.com/WPR001/jepa_robotic_public/blob/7c0277e37e157dbda5bcf1358e89f182b188ea37/README.md
[jepa-robot-libero]: https://github.com/WPR001/jepa_robotic_public/blob/7c0277e37e157dbda5bcf1358e89f182b188ea37/results/libero_32gpu_dual_branch/libero_2000ep_eval_report.md
[jepa-robot-robodojo]: https://github.com/WPR001/jepa_robotic_public/blob/7c0277e37e157dbda5bcf1358e89f182b188ea37/results/scaling_v1_vitb16_64gpu/robodojo_eval_50x2/robodojo_summary.json
[jepa-robot-image]: https://raw.githubusercontent.com/WPR001/jepa_robotic_public/7c0277e37e157dbda5bcf1358e89f182b188ea37/results/figures/libero_32gpu_2000ep_sr.png
[omni-jepa]: https://github.com/172412593/omni-jepa
[omni-jepa-stars]: https://img.shields.io/github/stars/172412593/omni-jepa.svg?style=social
[omni-jepa-readme]: https://github.com/172412593/omni-jepa/blob/49eb4fdbb6e72186d196cee503b2b643e8346fd4/README.md
[omni-jepa-benchmarks]: https://github.com/172412593/omni-jepa/blob/49eb4fdbb6e72186d196cee503b2b643e8346fd4/docs/BENCHMARKS.md
[omni-jepa-image]: https://raw.githubusercontent.com/172412593/omni-jepa/49eb4fdbb6e72186d196cee503b2b643e8346fd4/assets/fig_v3_per_task_detail.png
[eta-jepa]: https://github.com/plouis01/ETA-JEPA
[eta-jepa-stars]: https://img.shields.io/github/stars/plouis01/ETA-JEPA.svg?style=social
[eta-jepa-readme]: https://github.com/plouis01/ETA-JEPA/blob/92127cfd812a150dbd38f10960cd56080d598183/README.md
[eta-jepa-results]: https://github.com/plouis01/ETA-JEPA/blob/92127cfd812a150dbd38f10960cd56080d598183/results/audit.md
[eta-jepa-image]: https://raw.githubusercontent.com/plouis01/ETA-JEPA/92127cfd812a150dbd38f10960cd56080d598183/assets/grid9-memory.png
[open-jepa-vem]: https://github.com/ada-jh4026/Open-JEPA-VEM
[open-jepa-vem-stars]: https://img.shields.io/github/stars/ada-jh4026/Open-JEPA-VEM.svg?style=social
[open-jepa-vem-readme]: https://github.com/ada-jh4026/Open-JEPA-VEM/blob/fbb020a624776207e58a434f91b7ac2a0e4f505f/README.md
[open-jepa-vem-results]: https://github.com/ada-jh4026/Open-JEPA-VEM/blob/fbb020a624776207e58a434f91b7ac2a0e4f505f/results/blind_demo45_49/blind45_49_dynamic_results.json
[open-jepa-vem-image]: https://raw.githubusercontent.com/ada-jh4026/Open-JEPA-VEM/fbb020a624776207e58a434f91b7ac2a0e4f505f/assets/figures/fig5_dev_vs_blind_replication.png
[jepa-lite]: https://github.com/leiqi-ai/JEPA-Lite
[jepa-lite-stars]: https://img.shields.io/github/stars/leiqi-ai/JEPA-Lite.svg?style=social
[jepa-lite-readme]: https://github.com/leiqi-ai/JEPA-Lite/blob/cc7f0583af1e859ff6ec662a7db32532fe9419ac/README.md
[jepa-lite-eval]: https://github.com/leiqi-ai/JEPA-Lite/blob/cc7f0583af1e859ff6ec662a7db32532fe9419ac/jepla/eval.py
[pusht-jepa]: https://github.com/zhengboju/jepa
[pusht-jepa-stars]: https://img.shields.io/github/stars/zhengboju/jepa.svg?style=social
[pusht-jepa-readme]: https://github.com/zhengboju/jepa/blob/db4709f51c9a8eb7e6446210fa1b8aea502946d8/README.md
[pusht-jepa-notes]: https://github.com/zhengboju/jepa/blob/db4709f51c9a8eb7e6446210fa1b8aea502946d8/RESEARCH.zh.md
[pusht-jepa-rollout]: https://github.com/zhengboju/jepa/blob/db4709f51c9a8eb7e6446210fa1b8aea502946d8/rollout.py
[jepa-solved-tracker-papers]: https://jepasolved.com/jepa-papers
[world-model-atlas]: https://github.com/Gerry9000/world-model-atlas
[world-model-atlas-stars]: https://img.shields.io/github/stars/Gerry9000/world-model-atlas.svg?style=social
[world-model-atlas-readme]: https://github.com/Gerry9000/world-model-atlas/blob/15eb54b8b4265bf364f0405a01254df62e70ffe3/README.md
[world-model-atlas-catalog]: https://github.com/Gerry9000/world-model-atlas/blob/15eb54b8b4265bf364f0405a01254df62e70ffe3/data/world-model-catalog.json
[intact-zero-post]: https://x.com/DavidSunok47/status/2135715950850867289
[intact-zero-site]: https://roboparty.github.io/INTACT-Zero/
[intact-zero-source]: https://github.com/Roboparty/INTACT-Zero/tree/d592ca1ab01f3c72c85cf135fb546392b3636644
[intact-head-finetune]: https://github.com/Keweid/intact-head-finetune
[intact-head-finetune-stars]: https://img.shields.io/github/stars/Keweid/intact-head-finetune.svg?style=social
[intact-head-finetune-readme]: https://github.com/Keweid/intact-head-finetune/blob/e90bfe9390bac6553aa595e6dd726c0221be565a/README.md
[intact-head-finetune-pusht]: https://github.com/Keweid/intact-head-finetune/blob/e90bfe9390bac6553aa595e6dd726c0221be565a/code/confirm_only.py
[intact-head-finetune-cube]: https://github.com/Keweid/intact-head-finetune/blob/e90bfe9390bac6553aa595e6dd726c0221be565a/code/cube_window.py
[sp-sdl]: https://github.com/cryptoSUN2049/SP-SDL-slim
[sp-sdl-stars]: https://img.shields.io/github/stars/cryptoSUN2049/SP-SDL-slim.svg?style=social
[sp-sdl-readme]: https://github.com/cryptoSUN2049/SP-SDL-slim/blob/ab02634e60c02049079ac373940e12c1d454a778/README.md
[sp-sdl-benchmarks]: https://github.com/cryptoSUN2049/SP-SDL-slim/blob/ab02634e60c02049079ac373940e12c1d454a778/docs/BENCHMARKS.md
[sp-sdl-results]: https://github.com/cryptoSUN2049/SP-SDL-slim/blob/ab02634e60c02049079ac373940e12c1d454a778/receipts/BENCHMARK_SUMMARY.json
[intact-zero-hi3403]: https://github.com/GitBubble/intact-zero-hi3403
[intact-zero-hi3403-stars]: https://img.shields.io/github/stars/GitBubble/intact-zero-hi3403.svg?style=social
[intact-zero-hi3403-readme]: https://github.com/GitBubble/intact-zero-hi3403/blob/242d2ef42579eb1b042a451283ce9fa0801317af/README.md
[intact-zero-hi3403-report]: https://github.com/GitBubble/intact-zero-hi3403/blob/242d2ef42579eb1b042a451283ce9fa0801317af/docs/TEST_REPORT.md
[intact-zero-hi3403-results]: https://github.com/GitBubble/intact-zero-hi3403/blob/242d2ef42579eb1b042a451283ce9fa0801317af/reports/live_board_v2_results.json
[intact-zero-hi3403-image]: https://raw.githubusercontent.com/GitBubble/intact-zero-hi3403/242d2ef42579eb1b042a451283ce9fa0801317af/assets/hero_demo.gif
[streamsadl]: https://github.com/thahoa04/streamsadl
[streamsadl-stars]: https://img.shields.io/github/stars/thahoa04/streamsadl.svg?style=social
[streamsadl-readme]: https://github.com/thahoa04/streamsadl/blob/ac7a3e83f6ee9fabc71914df7f8b047cfa91c7d3/README.md
[streamsadl-results]: https://github.com/thahoa04/streamsadl/blob/ac7a3e83f6ee9fabc71914df7f8b047cfa91c7d3/results/bench6_official_tworoom_cuda.json
[sphere-wm]: https://github.com/William-muskus/sphere-wm
[sphere-wm-stars]: https://img.shields.io/github/stars/William-muskus/sphere-wm.svg?style=social
[sphere-wm-readme]: https://github.com/William-muskus/sphere-wm/blob/ad5e86f5cf346bf36a22224d3758834ec9153713/README.md
[sphere-wm-protocol]: https://github.com/William-muskus/sphere-wm/blob/ad5e86f5cf346bf36a22224d3758834ec9153713/REPRODUCIBILITY.md
[sphere-wm-results]: https://github.com/William-muskus/sphere-wm/blob/ad5e86f5cf346bf36a22224d3758834ec9153713/results/libero10_multimodal_blackout.json
[latentlab]: https://github.com/WayneJin0918/LatentLab
[latentlab-stars]: https://img.shields.io/github/stars/WayneJin0918/LatentLab.svg?style=social
[latentlab-readme]: https://github.com/WayneJin0918/LatentLab/blob/93311c18ca37773dd6e0c6e7821a1afc0b2f649d/README.md
[latentlab-robo]: https://github.com/WayneJin0918/LatentLab/blob/93311c18ca37773dd6e0c6e7821a1afc0b2f649d/latentbench-robo/README.md
[latentlab-results]: https://github.com/WayneJin0918/LatentLab/blob/93311c18ca37773dd6e0c6e7821a1afc0b2f649d/benchmarks/v20_robo_v2_with_lewam_sft.json
[jepa-ball-lab]: https://github.com/yhklag/jepa-ball-lab
[jepa-ball-lab-stars]: https://img.shields.io/github/stars/yhklag/jepa-ball-lab.svg?style=social
[jepa-ball-lab-readme]: https://github.com/yhklag/jepa-ball-lab/blob/7ccfb8af489ec3e429a58551f306bf4dad153472/README.md
[jepa-ball-lab-results]: https://github.com/yhklag/jepa-ball-lab/blob/7ccfb8af489ec3e429a58551f306bf4dad153472/runs/lesson36.json
[jepa-ball-lab-image]: https://raw.githubusercontent.com/yhklag/jepa-ball-lab/7ccfb8af489ec3e429a58551f306bf4dad153472/lesson36.png
[jepa-gramreg]: https://github.com/TPFLegionaire/jepa-gramre
[jepa-gramreg-stars]: https://img.shields.io/github/stars/TPFLegionaire/jepa-gramre.svg?style=social
[jepa-gramreg-readme]: https://github.com/TPFLegionaire/jepa-gramre/blob/1241ba56dead242f00d2654645e6ae9bef47cf9d/README.md
[jepa-gramreg-results]: https://github.com/TPFLegionaire/jepa-gramre/blob/1241ba56dead242f00d2654645e6ae9bef47cf9d/results/v15_multitask_3cam_sim2wild_results.json
[jepa-gramreg-image]: https://raw.githubusercontent.com/TPFLegionaire/jepa-gramre/1241ba56dead242f00d2654645e6ae9bef47cf9d/docs/assets/card21_v15_multitask_3cam_sim2wild.png
[wxy-jepa]: https://github.com/chy3xyz/wxy-jepa
[wxy-jepa-stars]: https://img.shields.io/github/stars/chy3xyz/wxy-jepa.svg?style=social
[wxy-jepa-readme]: https://github.com/chy3xyz/wxy-jepa/blob/96cf9f8ef9732a5ac309cc964c821f3070a6e5ff/README.md
[wxy-jepa-results]: https://github.com/chy3xyz/wxy-jepa/blob/96cf9f8ef9732a5ac309cc964c821f3070a6e5ff/docs/experiments.md
[jepa-rsi]: https://github.com/Chleba/jepa_rsi_llm
[jepa-rsi-stars]: https://img.shields.io/github/stars/Chleba/jepa_rsi_llm.svg?style=social
[jepa-rsi-readme]: https://github.com/Chleba/jepa_rsi_llm/blob/e9208622cf133a3f4aea604bf345c59dae5267bf/README.md
[jepa-rsi-report]: https://github.com/Chleba/jepa_rsi_llm/blob/e9208622cf133a3f4aea604bf345c59dae5267bf/REPORT.md
[jepa-rsi-results]: https://github.com/Chleba/jepa_rsi_llm/blob/e9208622cf133a3f4aea604bf345c59dae5267bf/results/eval_full104_v2_c4.json
[jepa-reproducibility-audit]: https://github.com/ToniAdreal/jepa-reproducibility-audit
[jepa-reproducibility-audit-stars]: https://img.shields.io/github/stars/ToniAdreal/jepa-reproducibility-audit.svg?style=social
[jepa-reproducibility-audit-readme]: https://github.com/ToniAdreal/jepa-reproducibility-audit/blob/9f78e9704ae970e236a47b15313a89209aeac70f/README.md
[jepa-reproducibility-audit-registry]: https://github.com/ToniAdreal/jepa-reproducibility-audit/blob/9f78e9704ae970e236a47b15313a89209aeac70f/CLAIM_REGISTRY.csv
[solved-checkpoint-update]: https://github.com/vanwayplus/open_solved_jepa/compare/83d3af6bd679f65f5573591074dbd1e550533523...bb911b701cae3786444c015038fde522f5601714
