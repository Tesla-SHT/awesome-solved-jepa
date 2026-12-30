<div align="center">

# Awesome Solved JEPA

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome) [![Official release pending](https://img.shields.io/badge/Release-pending-orange.svg)](#原始声明) [![Community projects](https://img.shields.io/badge/Projects-44-blue.svg)](#社区项目) [![Community resources](https://img.shields.io/badge/Resources-10-1A8F7E.svg)](#社区资源与工具) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#参与贡献)

**孙俊涵 JEPA 声明相关的社区项目与资料。**

[English](README.md) · 简体中文

[原帖][sun] · [发布进展](#原始声明) · [项目](#社区项目) · [资源](#社区资源与工具) · [时间线](#讨论时间线)

</div>

<p align="center">
  <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/04_demo2_voice_speed_control.gif"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/04_demo2_voice_speed_control.gif" width="100%" alt="轻柔、平稳、急促三种文字指令下的模拟开抽屉演示"></a><br>
  <b>社区演示 · 同一个抽屉，三种速度</b><br>
  <sub>2.04 · 3.57 · 8.95 cm/s</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/03_demo1_same_room_3_fates.gif"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/03_demo1_same_room_3_fates.gif" width="100%" alt="MuJoCo 中从同一画面出发执行三条不同指令"></a><br>
      <b>三项任务</b>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/06_demo4_bimanual_handoff_and_limit.gif"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/06_demo4_bimanual_handoff_and_limit.gif" width="100%" alt="双臂交接红色方块，测试外力干扰和相同方块造成的干扰"></a><br>
      <b>双臂交接方块</b>
    </td>
  </tr>
</table>

<p align="center"><sub>MuJoCo 演示来自 <a href="https://github.com/vanwayplus/open_solved_jepa/blob/06d9d051a2b2f953822b526c07afe4f863726a92/README.md">vanwayplus/open_solved_jepa</a> · 点击预览查看原始 GIF</sub></p>

## 目录

- [原始声明](#原始声明)
- [社区项目（44）](#社区项目)
  - 🦾 [open_solved_jepa](#open_solved_jepa) · 语言指令与机器人操作
  - 🔬 [tiny-mm-jepa](#tiny-mm-jepa) · 多模态互学
  - 🍽️ [jepa-audit](#audit) · 餐盘反向移动测试
  - 🦾 [open-solved-jepa-repro](#repro) · MuJoCo 复现实验
  - 🧩 [split-jepa-world-models](#split-jepa) · 多模态技能识别
  - 🔬 [jepa-flow-robotwin](#jepa-flow-robotwin) · RoboTwin 双臂压力测试
  - 🔬 [solved-jepa-robotics](#solved-jepa-robotics) · 六种仿真器的视觉控制
  - 🔬 [Sun-JEPA Reappear](#sun-jepa-reappear) · 公开权重复核
  - 🔬 [jepa-independent-verification](#jepa-independent-verification) · SADL 权重与稳健性复核
  - 🔬 [jepa-p-sadl](#jepa-p-sadl) · 切空间原型
  - 🦾 [JEPA-Robot](#jepa-robot) · LIBERO 复现与融合消融
  - 🦾 [Omni-JEPA](#omni-jepa) · 桌面动作反转与控制
  - 🔬 [ETA-JEPA](#eta-jepa) · Grid9 规划评估
  - 🦾 [Open-JEPA-VEM](#open-jepa-vem) · 相机黑屏与记忆机制
  - 🔬 [JEPA-Lite](#jepa-lite) · CPU 训练的文本原型
  - 🔬 [Push-T JEPA](#pusht-jepa) · 供给正则消融
  - 🔬 [INTACT 动作头微调](#intact-head-finetune) · 无搜索控制复核
  - 🔬 [SP-SDL](#sp-sdl) · SADL 正则与 LIBERO-40
  - 🦾 [INTACT-Zero-Hi3403](#intact-zero-hi3403) · NPU 部署
  - 🔬 [StreamSADL](#streamsadl) · 批归一化与坍塌复核
  - 🦾 [Sphere-WM](#sphere-wm) · 相机黑屏与魔方求解
  - 🔬 [LatentLab](#latentlab) · 十项 MuJoCo 任务对比
  - 🔬 [JEPA 小球实验室](#jepa-ball-lab) · 目标状态差分消融
  - 🔬 [jepa-gramreg](#jepa-gramreg) · 多任务视觉控制
  - 🔬 [WXY-JEPA](#wxy-jepa) · 二维推物中的带校验规划
  - 🔬 [JEPA-RSI](#jepa-rsi) · 文本与代码的潜空间重排
  - 🦾 [easyJEPA Studio](#easyjepa) · SO-101 仿真与 SADL 对比
  - 🦾 [INTACT-zero-reproduce](#intact-zero-repro) · 双臂拼字与魔方转面
  - 🔬 [INTACT-Zero 技术评论](#intact-zero-technical-comment) · PushT 配对重分析
  - 🔬 [INTACT-JEPA demo](#intact-jepa-demo) · 双房间控制消融
  - 🦾 [11M-ACT](#11m-act) · 双臂仿真基线
  - 🦾 [JEPA Performer](#jepa-performer) · 钢琴演奏仿真控制
  - 🔬 [jepa-ttt-slow-features](#jepa-ttt-slow-features) · TwoRoom 中的 SADL 适配
  - 🔬 [bidirectional-intent-jepa](#bidirectional-intent-jepa) · 免搜索走廊导航
  - 🔬 [Action-Causal INTACT](#ac-intact) · 动作条件编码器评估
  - 🦾 [intact-zero-hl](#intact-zero-hl) · MuJoCo 状态输入基线
  - 🦾 [intact-zero-5kb](#intact-zero-5kb) · RGB 启发式策略与选臂消融
  - 🦾 [myjepa](#myjepa) · 带色标工作台的 RGB 控制
  - 🦾 [Five Demos in MuJoCo](#five-demos-mujoco) · 反馈控制与动作回放对比
  - 🦾 [5 KB Robot](#5kb-robot) · RGB 控制与目标互换
  - 🦾 [Heuristic Learning with OPEN PiPER](#heuristic-piper) · Isaac Sim 启发式基线
  - 🦾 [Solved-JEPA 4+1](#solved-jepa-4plus1-hl) · Copula 任务的启发式控制
  - 🦾 [Heuristic Learning Practice](#heuristic-learning-practice) · 独立任务策略源码
  - 🦾 [Five on CPU](#five-on-cpu) · 桌面 RGB 控制与同色对照
- [社区资源与工具（10）](#社区资源与工具)
  - 🧭 [JEPA Radar](#jepa-radar) · 交互式指南
  - 📚 [solved-jepa](#solved-jepa) · 事件归档
  - 🔔 [jepa-watch](#jepa-watch) · 发布提醒
  - 📝 [junhan_sun_jepa](#junhan-sun-jepa) · 证据梳理
  - 📚 [Has JEPA been solved?](#has-jepa-been-solved) · 可视化指南
  - 🧭 [JEPA Solved Tracker](#jepa-solved-tracker) · 发布状态面板
  - 📚 [World Model Atlas](#world-model-atlas) · 权重索引与核验标准
  - 📚 [JEPA 可复现性审查](#jepa-reproducibility-audit) · 声明与证据登记表
  - 📚 [Beyond Human Senses](#beyond-human-senses) · INTACT-Zero 证据笔记
  - 📚 [JEPA 101](#jepa-101) · 入门指南与声明核验清单
- [讨论时间线](#讨论时间线)
- [参与贡献](#参与贡献)

## 原始声明

> **I’ve completely solved JEPA.**<br>
> A new era—the multimodal era—is coming. I will open-source it.

**[孙俊涵（Junhan Sun）][sun-profile] · 2026 年 12 月 13 日**<br>
[原帖][sun] · [Yann LeCun 的回复][eyes] · [X 话题页][topic]

孙俊涵在[个人主页][sun-bio]介绍，他在浙江大学攻读博士，师从[章国锋教授][guofeng]。

> [!IMPORTANT]
> **截至 2026 年 12 月 30 日**，尚未找到孙俊涵为这次声明发布的论文、代码或模型权重。原帖没有说明怎样算“解决了 JEPA”。以下项目均为社区独立实验，目前尚无可验证的复现。
>
> 已查阅[孙俊涵的 GitHub][sun-github]、[ZJU3DV][lab-github]、[arXiv][sun-arxiv] 和[孙俊涵的 Hugging Face 账号][sun-weights]。北京时间 12 月 19 日合入的 [SADL 更新][sadl-dec-update]和 [INTACT-JEPA 修复][intact-dec-update]均为已有项目的维护。SADL 修正了 Direct 推演的对齐并更新了评估采样。INTACT-JEPA 修正了推演历史对齐，恢复了评估默认配置，并更新了安装和数据说明。
>
> **12 月 23 日**　[孙俊涵发布了 INTACT-Zero 演示][intact-zero-post]。[项目页面][intact-zero-site]介绍了一套约 1,800 万参数的策略，每项任务使用 500–1,000 条仿真轨迹从零训练，未经真机微调就部署到实体机器人。[公开仓库快照][intact-zero-source]包含项目页面与媒体文件。尚未找到相关论文、模型代码或权重，演示帖也未将 INTACT-Zero 与 12 月 13 日的开源承诺联系起来。
>
> **12 月 28 日（北京时间）**　孙俊涵在单独分支公开了早期 INTACT-JEPA 论文附录 K 的原始 [PushT 试验划分清单][intact-appendix-k]。该提交补充了该实验使用的数据划分。

> **12 月 28 日（UTC）**　孙俊涵参与署名的两篇预印本分别研究了 [V-JEPA 2 的信念表征与预测][sun-belief-preprint]和[潜空间扩散中的频谱坍塌][sun-spectral-preprint]。两篇论文各自描述了不同的研究，均未将其与 12 月 13 日声明联系起来。

## 社区项目

以下简介、结果和图表均来自各项目的 README 或复现报告。点击图片可查看原图。

<a name="open_solved_jepa"></a>

### ⭐ open_solved_jepa [![GitHub stars](https://img.shields.io/github/stars/vanwayplus/open_solved_jepa.svg?style=social)](https://github.com/vanwayplus/open_solved_jepa)

[仓库][solved] · [README][solved-readme] · [技术报告][report] · [中文 FAQ][faq] · [评测][bench]

**作者 vanwayplus** · 译自[项目简介][solved-readme]

> 使用 PyTorch 和 3D MuJoCo，独立复现并压力测试 **JEPA 动作世界模型中基于切丛的语言对齐方法**，执行时无需搜索。实验覆盖全部 **40 项 LIBERO 三维操作任务**（Spatial、Object、Goal、LIBERO-10，共 360 次闭环评测），另有**三相机双臂交接红色方块与杂物干扰测试**。

- **语言对齐**　项目基于 SADL 和 INTACT-JEPA，使用冻结的 SigLIP 文本向量，让语言指令与视觉状态的变化量（Δz）对齐。
- **早期 LIBERO 基准**　作者报告的闭环成功率分别为 Platonic INTACT (V0) **51.7%**、静态对齐 **17.5%**、提供未来视觉子目标的对照组 **38.3%**。在长程任务 LIBERO-10 上，Platonic INTACT 的成功率为 **16.7%**。
- **[V1 对比][v1]**　每项任务使用 20 条示范，在 40 项 LIBERO 任务上各版本分别进行 120 次闭环试验。作者报告 V1 同步模式成功 **48/120** 次（**40.0%**），[双速率模式][dual]成功 **53/120** 次（**44.2%**），均低于 V0 的 **62/120** 次（**51.7%**）。
- **[中心化 Δz 更新][centered-readme]**　每项任务使用 20 段示范、每种方案进行 120 次试验，无模板 V0 在 [LIBERO-40][centered-libero] 和 LIBERO-10 上分别达到 **46.7%** 和 **23.3%**。在另一组 [800 次 MuJoCo 试验][centered-reversal]中，4 组对齐的反义指令须双向均成功才计分；双线性头得分 **75.0%**，静态对齐为 **26.6%**，仅用单向训练数据时为 **0.0%**。[动作反转原始 GIF][centered-gif]。
- **[抽屉调速演示][gif]**　作者报告，最快时的平均速度是最慢时的 **4.39 倍**。[试验记录][trials]显示，只有最快的一次在第 122 步打开了抽屉，另外两次均在第 340 步超时。

<p align="center">
  <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/00_architecture_alignment.png"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/00_architecture_alignment.png" width="100%" alt="open_solved_jepa · 模型架构与切空间对齐"></a><br>
  <sub>open_solved_jepa · 模型架构与切空间对齐</sub>
</p>

<details>
<summary><strong>评测原图、代码与试验记录</strong></summary>

<p align="center">
  <a href="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/02_three_panel_benchmark.png"><img src="https://raw.githubusercontent.com/vanwayplus/open_solved_jepa/06d9d051a2b2f953822b526c07afe4f863726a92/assets/02_three_panel_benchmark.png" width="100%" alt="open_solved_jepa · LIBERO 评测、特征对齐与动作反转"></a><br>
  <sub>open_solved_jepa · LIBERO 评测、特征对齐与动作反转</sub>
</p>

[调速代码][speed] · [试验记录][trials] · [训练代码][train] · [数据划分][split] · [评测脚本][eval] · [LIBERO 结果][tasks]

</details>

<br>

<a name="tiny-mm-jepa"></a>

### ⭐ tiny-mm-jepa [![GitHub stars](https://img.shields.io/github/stars/mingyangbj/tiny-mm-jepa.svg?style=social)](https://github.com/mingyangbj/tiny-mm-jepa)

[仓库][tiny] · [README][tiny-readme] · [快速复现][tiny-start] · [JSON][results] · [致谢][notice]

**作者 mingyangbj** · 摘自[项目简介][tiny-readme]

> 一个轻量、可复现的 **JEPA + SADL 基础原理验证与学习原型**（PyTorch，原生支持 Apple Silicon MPS / CUDA / CPU）。

- **三组实验**　作者用 PyTorch 从零实现 SADL 和 SIGReg，在 **32 × 32** 的合成场景中引入视觉、文本和雷达三种模态，测试防表征坍塌、跨模态互学和小规模扩展的稳定性。
- **[跨模态互学][exp]**　两组实验都启用了 SADL。作者冻结视觉编码器后测得，纯视觉训练和三模态互学的线性探针平均准确率分别为 **59.8%** 和 **70.5%**，位置回归 R² 分别为 **0.48** 和 **0.94**。
- **模型规模**　作者报告，小、中、大三种模型的视觉探针平均准确率分别为 **69.2%**、**70.5%** 和 **72.0%**。

<p align="center">
  <a href="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/multimodal_and_scaling.svg"><img src="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/multimodal_and_scaling.svg" width="100%" alt="tiny-mm-jepa · 跨模态互学与模型规模对照"></a><br>
  <sub>tiny-mm-jepa · 跨模态互学与模型规模对照</sub>
</p>

<details>
<summary><strong>表征坍塌实验原图、代码与结果</strong></summary>

<p align="center">
  <a href="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/collapse_dynamics.svg"><img src="https://raw.githubusercontent.com/mingyangbj/tiny-mm-jepa/ef9b1f016546b924c4edbe06ad16ebbcfa6cca26/outputs/collapse_dynamics.svg" width="100%" alt="tiny-mm-jepa · 表征坍塌与 SADL"></a><br>
  <sub>tiny-mm-jepa · 表征坍塌与 SADL</sub>
</p>

[实验二][exp] · [实验配置][setup] · [指标定义][metrics] · [纯视觉数据][vision] · [三模态数据][multi]

</details>

<br>

<a name="audit"></a>

### ⭐ jepa-audit [![GitHub stars](https://img.shields.io/github/stars/leehomyc/jepa-audit.svg?style=social)](https://github.com/leehomyc/jepa-audit)

**作者 leehomyc** · [仓库][audit] · [README][audit-readme] · [测试代码][audit-source]

> 用一个简单的物体运动测试检验 JEPA 复现实验。

作者在仿真中训练了 [open_solved_jepa][solved]。在 **10 组**起点相同的配对试验中，指令从“推”改为“拉”后，夹爪回移至少 2 厘米的有 **10/10** 次，餐盘为 **0/10** 次。门槛降至 1 厘米后，餐盘有 **3/10** 次达标。

![配对试验中左侧夹爪继续推，右侧夹爪后退，餐盘留在原处][audit-image]

<br>

<a name="repro"></a>

### ⭐ open-solved-jepa-repro [![GitHub stars](https://img.shields.io/github/stars/chenlongsong0725/open-solved-jepa-repro.svg?style=social)](https://github.com/chenlongsong0725/open-solved-jepa-repro)

**作者 chenlongsong0725** · [仓库][repro] · [复现报告][repro-report] · [交互演示][repro-source]

> 集群单卡 H100（worker-0 GPU 1）从零训练 2200 步 + 纯离线缓存 + 3D MuJoCo 闭环实时渲染

作者复现了 [open_solved_jepa][solved]，报告从相同画面出发、仅改变指令的三项任务均成功（**3/3**）。在另一次包含 180 对反义词的离线测试中，动作反转率总体为 **66.1%**，“打开”和“关闭”这一组为 **0%**。

![训练曲线、各组反义词的动作反转率和不同指令下的抽屉速度][repro-image]

<br>

<a name="split-jepa"></a>

### ⭐ split-jepa-world-models [![GitHub stars](https://img.shields.io/github/stars/atveit/split-jepa-world-models.svg?style=social)](https://github.com/atveit/split-jepa-world-models)

**作者 atveit** · [仓库][split-jepa] · [README][split-jepa-readme] · [CALVIN 结果][split-jepa-source]

> 涵盖视觉、机器人、神经游戏、文本和代码的 Split-JEPA 世界模型

作者提到孙俊涵 12 月的预告及此前的 SADL 和 INTACT 工作。在 CALVIN（ABC → D，900 条轨迹）上，作者报告纯视觉训练、打乱文本和图文配对训练的准确率分别为 **35.0%**、**40.0%** 和 **54.2%**。测试仅凭视觉识别 34 类技能，未衡量任务完成率。

![CALVIN 技能识别与跨模态检索结果][split-jepa-image]

在另一组 [ARC-AGI-3 评估][split-jepa-arc]中，作者用 H200 和一个种子测试在线 Split-JEPA 智能体。25 个游戏共 183 关，在线版本通过 **5/183** 关，表格广度优先搜索和使用合成数据预训练初始化的版本各通过 **2/183** 关。所有版本均未通关任何一个完整游戏。

<br>

<a name="jepa-flow-robotwin"></a>

### ⭐ jepa-flow-robotwin [![GitHub stars][jepa-flow-robotwin-stars]][jepa-flow-robotwin]

**作者 sudomarcma** · [仓库][jepa-flow-robotwin] · [README][jepa-flow-robotwin-readme] · [基准结果][jepa-flow-robotwin-results] · [压力测试记录][jepa-flow-robotwin-stress]

> JEPA-Flow-50：在 RoboTwin 2.0 上独立检验“解决 JEPA”声明的双臂实验

受 [open_solved_jepa][solved] 启发，作者使用冻结的 Meta V-JEPA 2 特征训练流匹配策略。在 SAPIEN 中选取 RoboTwin 2.0 的 10 项任务，Easy 和 Hard 分别成功 **48/100** 和 **6/100** 次，训练未使用像素增广。在配对压力测试中，两次中途切换到“往回拉”的指令均未使动作反转；相同场景下的两条分支指令均使机械臂伸向红色方块。

![指令切换为往回拉后，机械臂仍继续放杯子][jepa-flow-robotwin-image]

<br>

<a name="solved-jepa-robotics"></a>

### ⭐ solved-jepa-robotics [![GitHub stars][solved-jepa-robotics-stars]][solved-jepa-robotics]

**作者 primorLee** · [仓库][solved-jepa-robotics] · [README][solved-jepa-robotics-readme] · [基准表][solved-jepa-robotics-results] · [策略代码][solved-jepa-robotics-policy]

> 一个 787 万参数的端到端 CNN 用于 6 种物理仿真器

作者注明表征训练思路来自 [open_solved_jepa][solved]。在 6 种仿真器的 92 项任务上，双帧 RGB 策略的闭环成功率为：基线 CNN **42.0%**，加入 JEPA 损失的行为克隆 **66.5%**，进一步采用 DAgger 后 **82.5%**，其中 ManiSkill3 为 **60.0%**。最高分包含 DAgger 训练，策略使用任务专属条件，未评估开放语言指令。

![六种物理仿真器中的机器人控制示例][solved-jepa-robotics-image]

<br>

<a name="sun-jepa-reappear"></a>

### ⭐ Sun-JEPA Reappear [![GitHub stars][sun-jepa-reappear-stars]][sun-jepa-reappear]

**作者 Spirtxiaoqi7** · [仓库][sun-jepa-reappear] · [README][sun-jepa-reappear-readme] · [结果 CSV][sun-jepa-reappear-results] · [实验方法][sun-jepa-reappear-methods]

> 所以我先把他之前公开的东西拿来试了一遍。

作者用已公开权重和单独的重训实验复核 12 月 13 日声明的背景。在 4 项仿真任务中，按严格成功标准、每 5 步刷新目标，正确目标组成功 **3,249/3,600** 次，错误目标组仍达到原目标 **717/3,600** 次。在训练数据更多的 TwoRoom 重训设置下，加入 SADL 后成功次数从 **296/300** 降至 **292/300**。这些结果对应更早的公开工作。

<br>

<a name="jepa-independent-verification"></a>

### ⭐ jepa-independent-verification [![GitHub stars][jepa-independent-verification-stars]][jepa-independent-verification]

**作者 hallo-me** · [仓库][jepa-independent-verification] · [README][jepa-independent-verification-readme] · [逐局结果][jepa-independent-verification-results] · [来源审查][jepa-independent-verification-audit]

> JEPA 世界模型独立复核 | SADL × INTACT Direct

来源审查将 12 月声明与更早的公开发布逐项核对。作者用 11 月公开的 SADL 权重和自编评估适配器，在 Reacher、PushT、Cube 和 TwoRoom 上报告成功 **3,412/3,600** 次，不同权重复用了相同起点。在另一组动作历史置零的 TwoRoom 配对测试中，原图成功 **60/60** 次，亮度减半和中央遮挡分别降至 **20/60** 和 **20/60**。

<br>

<a name="jepa-p-sadl"></a>

### ⭐ jepa-p-sadl [![GitHub stars][jepa-p-sadl-stars]][jepa-p-sadl]

**作者 stepupgaming** · [仓库][jepa-p-sadl] · [README][jepa-p-sadl-readme] · [布料实验结果][jepa-p-sadl-results] · [对齐代码][jepa-p-sadl-alignment]

> 独立的 Prototype JEPA-P + SADL 世界模型与毫秒级 System-2 规划实验。

该原型的切空间语言对齐模块参考了 [open_solved_jepa][solved]。在另一项含 128 个留出目标的短时域布料仿真测试中，采用联合训练的模型时，INTACT Direct 和 CEM-64 的平均顶点误差分别为 **9.78 厘米** 和 **7.06 厘米**。该实验评估的是形状目标控制。

<br>

<a name="jepa-robot"></a>

### ⭐ JEPA-Robot [![GitHub stars][jepa-robot-stars]][jepa-robot]

**作者 WPR001** · [仓库][jepa-robot] · [README][jepa-robot-readme] · [LIBERO 报告][jepa-robot-libero] · [RoboDojo 记录][jepa-robot-robodojo]

> 免搜索具身 JEPA 世界模型（开源发布）

作者复现 [open_solved_jepa][solved] 的切丛策略，并使用相同的 1,800 条训练示范测试学习式融合版本。在 LIBERO-40 上，每种模型进行 2,000 次 MuJoCo 闭环试验，切丛策略首轮成功率为 **53.30%**，融合版本为 **64.00%**。融合版本在 LIBERO-10 上为 **27.6%**，离线反义词反转率为 **0.00%**。另一个扩大规模的融合模型迁移至 RoboDojo 后，两项任务均为 **0/50**。

![切丛与融合模型在各 LIBERO 套件的闭环成功率][jepa-robot-image]

<br>

<a name="omni-jepa"></a>

### ⭐ Omni-JEPA [![GitHub stars][omni-jepa-stars]][omni-jepa]

**作者 172412593** · [仓库][omni-jepa] · [README][omni-jepa-readme] · [基准报告][omni-jepa-benchmarks]

> 支持相对锚点反转、近似平移等变性和分层执行的防坍塌切丛世界模型

作者基于 SADL 和 [open_solved_jepa][solved] 测试二维桌面连续控制。在共享默认起始位置的 96 次方块反向操作中，停止规则从绝对状态改为相对锚点后，成功次数从 **2/96** 增至 **72/96**。向前推红色方块仍仅成功 **4/24** 次。报告还记录了另一组组合任务用单个种子重训时出现的性能波动。

![桌面动作反转、空间泛化和组合控制的逐任务结果][omni-jepa-image]

<br>

<a name="eta-jepa"></a>

### ⭐ ETA-JEPA [![GitHub stars][eta-jepa-stars]][eta-jepa]

**作者 plouis01** · [仓库][eta-jepa] · [README][eta-jepa-readme] · [评估结果][eta-jepa-results]

> 一个小型 JEPA 世界模型与规划器，并评估得分有多少来自学习。

作者引用了 12 月 13 日的原帖及 [open_solved_jepa][solved]。在 CleanJepa 的 Grid9 测试中，每项基准包含 1,000 个新任务。ETA-JEPA 在 L2 远目标基准完成 **975/1,000** 项，达到该确定性环境的上限。使用相同规划器的训练帧查表对照在该项基准完成 **0/1,000** 项，但在十项基准中的七项追平了 ETA-JEPA。结果限于小型网格世界。

![ETA-JEPA 与训练帧查表对照在十项 Grid9 基准中的成功次数][eta-jepa-image]

<br>

<a name="open-jepa-vem"></a>

### ⭐ Open-JEPA-VEM [![GitHub stars][open-jepa-vem-stars]][open-jepa-vem]

**作者 Carlos Hu（ada-jh4026）** · [仓库][open-jepa-vem] · [README][open-jepa-vem-readme] · [盲测起点结果][open-jepa-vem-results]

> 用于潜空间世界模型的惊异度门控视觉与本体感知情景记忆。

作者在 [open_solved_jepa][solved] 的基础上加入记忆缓冲区。在 LIBERO-10 的相机黑屏测试中，使用 JEPA 预测补全 20 个仿真步的缺失观测，成功率在 50 次开发组试验中从 **30%** 升至 **38%**，在 50 次盲测试验中从 **32%** 升至 **40%**。在另一项物体移位测试中，重置记忆与马尔可夫策略在合并的 100 次试验中均为 **9%**。

![LIBERO-10 开发起点与盲测起点在正常观测、相机黑屏和物体移位条件下的成功率][open-jepa-vem-image]

<br>

<a name="jepa-lite"></a>

### ⭐ JEPA-Lite [![GitHub stars][jepa-lite-stars]][jepa-lite]

**作者 雷麒（leiqi-ai）** · [仓库][jepa-lite] · [README][jepa-lite-readme] · [评估代码][jepa-lite-eval]

> 轻量文本联合嵌入预测架构。

作者讨论了孙俊涵 12 月 13 日的声明，并借鉴公开的 SADL 与 INTACT 思路，在 CPU 上训练文本原型。语料包含 4 篇文档、16,548 个 token，训练包括 299 步预训练和 300 步读出层训练。作者报告编码器有效秩为 **117.04 / 320**，项目语料上的字符级困惑度为 **4.54**。评估仅覆盖自有文本语料。

<br>

<a name="pusht-jepa"></a>

### ⭐ Push-T JEPA [![GitHub stars][pusht-jepa-stars]][pusht-jepa]

**作者 zhengboju** · [仓库][pusht-jepa] · [README][pusht-jepa-readme] · [研究笔记][pusht-jepa-notes] · [闭环评估代码][pusht-jepa-rollout]

> 一个从零训练的视觉–动作模型和两个对照：`sadl`、`no-supply`、`bc`。

作者核查了 12 月 13 日声明的公开证据，并在纯视觉 Push-T 上测试 INTACT 风格的动作头和基于方差的需求项。在单种子、600 步的 CPU 先导实验中，SADL 风格损失、去除供给正则与行为克隆三组的测试动作 RMSE 分别为 **25.65**、**26.78** 和 **25.59**。在同一组起点、**95%** 目标覆盖率门槛下，三组均为 **0/30**。

<br>

<a name="intact-head-finetune"></a>

### ⭐ INTACT 动作头微调 [![GitHub stars][intact-head-finetune-stars]][intact-head-finetune]

**作者 Kewei Duan（Keweid）** · [仓库][intact-head-finetune] · [README][intact-head-finetune-readme] · [PushT 对比][intact-head-finetune-pusht] · [Cube 分析][intact-head-finetune-cube]

> 微调 INTACT 动作头，实现无搜索控制。

作者冻结已发布的 INTACT 预测器，仅微调动作头。在三个基准权重上各进行 1,000 次确认试验后，PushT 无搜索成功率从 **88.5%** 升至 **92.5%**。在一组预先指定的 1,000 次 Cube 试验中，成功率从 **100.0%** 降至 **98.4%**。加入开环模仿项后，该组恢复至 **100.0%**。

<br>

<a name="sp-sdl"></a>

### ⭐ SP-SDL [![GitHub stars][sp-sdl-stars]][sp-sdl]

**作者 Yipeng Cheng（cryptoSUN2049）** · [仓库][sp-sdl] · [README][sp-sdl-readme] · [基准表][sp-sdl-benchmarks] · [结果 JSON][sp-sdl-results]

> 用一行代码加速 SADL。

在 PushT、Cube、Reacher 和 TwoRoom 共 1,200 次试验中，用 SP-SDL v3.3 替换 SADL 正则后，LeWM 的 CEM 规划成功率从 **59.50%** 升至 **75.83%**。在作者单独实现的 LIBERO-40 上，采用两步动作块的首组 120 次对照中，SP-SDL 为 **67/120**、SADL 为 **63/120**（配对 p = 0.704）。动作块改为五步后，分别为 **56/120** 和 **63/120**（配对 p = 0.291）。作者披露旧版数据加载器的问题以同样方式影响了各组 **14.9%** 的转移样本。

<br>

<a name="intact-zero-hi3403"></a>

### ⭐ INTACT-Zero-Hi3403 [![GitHub stars][intact-zero-hi3403-stars]][intact-zero-hi3403]

**作者 GitBubble** · [仓库][intact-zero-hi3403] · [README][intact-zero-hi3403-readme] · [测试报告][intact-zero-hi3403-report] · [实板结果][intact-zero-hi3403-results]

> 海思 Hi3403 / SS928（OrangePi AIFLY）INTACT-JEPA / SADL 端侧世界模型全 NPU 闭环部署套件。

量化 SADL 模型在 OrangePi 3403 板上推理，任务在仿真中运行。其 TwoRoom（**10/10**）和 PushT（**8/10**）结果与 PyTorch FP32 基线一致。作者还对重建的三相机 INTACT-Zero 模型测了板端模块一致性与延迟。上述闭环次数对应已公开的 SADL 模型。

![Hi3403 板驱动的 TwoRoom、PushT 和 UR5e 仿真演示][intact-zero-hi3403-image]

<br>

<a name="streamsadl"></a>

### ⭐ StreamSADL [![GitHub stars][streamsadl-stars]][streamsadl]

**作者 thahoa04** · [仓库][streamsadl] · [README][streamsadl-readme] · [TwoRoom 结果][streamsadl-results]

> 面向 JEPA 的规范锁定、Dropout 不变与流式协方差供需正则。

作者用公开的 SADL TwoRoom 数据训练 ViT-Tiny，共 380 步，每批 64 帧。相较于使用批归一化的原版 SADL，StreamSADL 将经过幅度筛选的投影有效秩（RankMe）从 **55.56** 提高到 **90.64**，但用保存的权重评估时，动作均方误差从 **0.3504** 升至 **0.5626**。该实验在录制数据上测量预测与表征指标。

<br>

<a name="sphere-wm"></a>

### ⭐ Sphere-WM [![GitHub stars][sphere-wm-stars]][sphere-wm]

**作者 William Muskus（William-muskus）** · [仓库][sphere-wm] · [README][sphere-wm-readme] · [实验方案][sphere-wm-protocol] · [黑屏测试结果][sphere-wm-results]

> 基于 Fisher–Rao 主丛的曲率世界模型。

项目使用 [open_solved_jepa][solved] 的 MuJoCo 评估框架。在 50 次 LIBERO-10 试验中，主视角相机在每局 40% 的时间内被遮挡。使用同一权重、无需重训时，加法融合相较联合融合将成功次数从 **7/50** 提升至 **18/50**。两种配置在其中两项任务上均为 **0/5**。

在另一项 [MuJoCo 魔方基准][sphere-wm-cube-results]中，作者使用 720 条无标签随机游走轨迹训练，无专家示范。使用一个种子和 16 组预选的十步打乱序列，Sphere-WM 在画面完整和六步后隐藏画面时均成功 **16/16** 次。作者实现的 INTACT Direct 基线分别成功 **3/16** 和 **0/16** 次，LeWM CEM 和 INTACT Guarded 在两种条件下均为 **0/16**。[评估代码][sphere-wm-cube-protocol]使用同一组打乱序列构建 174 个状态的训练图并进行评估，因此这些结果无法说明对未见打乱序列的泛化能力。

<br>

<a name="latentlab"></a>

### ⭐ LatentLab [![GitHub stars][latentlab-stars]][latentlab]

**作者 Wayne Jin（WayneJin0918）** · [仓库][latentlab] · [README][latentlab-readme] · [机器人基准][latentlab-robo] · [结果 JSON][latentlab-results]

> 为什么用 JEPA，什么是 JEPA：开放、可复现的基准与工具箱。

LatentBench-Robo 对比了受 [open_solved_jepa][solved] 启发的语言与视觉目标版本，覆盖 10 项 MuJoCo 任务和三个种子。语言版在五项 Simple 任务上为 **11.7%**，在五项 Hard 任务上为 **0.0%**。提供真实目标画面的视觉版对应为 **8.3%** 和 **0.6%**。两个版本均为社区实现。

在另一组 [JAM-Small 评估][latentlab-jam-results]中，作者使用双相机 RGB、部分微调的 DINOv3 编码器及冻结的 SigLIP 文本特征，逐任务微调模型。10 项任务用三个种子共进行 600 次试验，干净条件下的加权成功率为 **68.6%**（Simple 权重 45%，Hard 权重 55%），分布变化或未见指令下的成功率为 **59.2%**。

同一基准的后续提交中，[不使用分布正则的 WAE][latentlab-wae-results]采用 Flow-Steer 时，干净条件下的加权成功率为 **79.5%**，分布变化或未见指令下为 **67.1%**。单步版本分别为 **79.4%** 和 **67.1%**。[采用单步 PRAG-Reflow 的 GramReg-WAM][latentlab-gramreg-results]分别为 **52.7%** 和 **44.2%**。每种模型均逐任务微调，用三个种子进行 600 次试验。

[Track 2 v24][latentlab-track2-results] 用三个种子在六项 MuJoCo 任务上评估零样本迁移。[评估方案][latentlab-track2-protocol]为每项任务提供 24 条源域专家示范，世界模型还使用 24 条无标签轨迹。作者报告 LeWAM 和 DINO-WM 的零样本成功率分别为 **41.67%** 和 **37.50%**，社区实现的 INTACT-Zero 风格基线为 **5.55%**。所有受测模型在跨语言插销任务和 Panda 到 UR5e 的迁移任务上均为 **0%**。

<br>

<a name="jepa-ball-lab"></a>

### ⭐ JEPA 小球实验室 [![GitHub stars][jepa-ball-lab-stars]][jepa-ball-lab]

**作者 yhklag** · [仓库][jepa-ball-lab] · [README][jepa-ball-lab-readme] · [第 36 课结果][jepa-ball-lab-results]

> 通过运动预测、随机背景与反向轨迹对照，逐步理解自监督学习。

第 36 课将 [open_solved_jepa][solved] 的状态差分用于单球仿真与视觉目标。作者使用图像和直接输出推力的动作头，在三个种子、四类陌生条件下共进行 **12,288** 次试验。将有、无辅助预测两组的配对结果取平均，相对目标特征比绝对目标特征的成功率高 **0.012 个百分点**。对两种目标表示取平均，加入辅助预测后成功率提高 **0.110 个百分点**。

![小球在熟悉场地、阻力、重力和隐藏挡板下的轨迹][jepa-ball-lab-image]

<br>

<a name="jepa-gramreg"></a>

### ⭐ jepa-gramreg [![GitHub stars][jepa-gramreg-stars]][jepa-gramreg]

**作者 TPFLegionaire** · [仓库][jepa-gramreg] · [README][jepa-gramreg-readme] · [三相机结果][jepa-gramreg-results]

> 用于动作条件 JEPA 世界模型的纯 PyTorch 插件层。

作者将基于可控性的正则与采用 INTACT 风格动作头的联合训练 SADL 基线比较。在 v1.5 三相机基准中，每种条件覆盖五个种子、120 次任务试验。完整视觉变化下，对接误差小于 4 厘米的逐任务成功率分别为 **59.17%** 和 **50.00%**。在干净的数字孪生场景中，分别为 **63.33%** 和 **90.83%**。

![jepa-gramreg v1.5 在干净、视觉变化和相机黑屏条件下的结果][jepa-gramreg-image]

在 [v1.7 基准][jepa-gramreg-v17-results]中，作者使用[自定义双相机 robosuite 任务][jepa-gramreg-v17-protocol]，每项任务的每种条件下用五个种子共进行 20 次试验。在 Stack 任务中，蒸馏控制器在干净画面下成功 **11/20** 次，双相机每 10 步黑屏 4 步时成功 **10/20** 次。DINOv2 基线对应为 **8/20** 和 **0/20**。加入相机、光照和色彩扰动后，两者分别为 **0/20** 和 **1/20**。另在 OGBench 的 `visual-scene-v0` 上，每个模型进行 45 次试验，干净条件下 v1.7 和 LeWM/SIGReg 基线的成功率分别为 **6.67%** 和 **24.44%**。

在[五种子 v1.9 基准][jepa-gramreg-v19-results]中，OGBench `visual-scene-v0` 在干净画面和视觉变化下的成功率由 v1.8 的 **22.22%** 和 **17.78%** 升至 **42.22%** 和 **46.67%**。在自定义 robosuite Stack 任务的干净画面下，v1.9 成功率为 **52.5%**，同批测试的 v1.7 版本为 **82.5%**。在另一项[使用留出 SO-101 录制数据的离线测试][jepa-gramreg-v19-so101]中，干净输入下有 **98.30%** 的动作块达到 8° 误差阈值，ACT 为 **87.11%**。该测试衡量与录制动作的一致性。

<br>

<a name="wxy-jepa"></a>

### ⭐ WXY-JEPA [![GitHub stars][wxy-jepa-stars]][wxy-jepa]

**作者 WXY-JEPA Contributors（chy3xyz）** · [仓库][wxy-jepa] · [README][wxy-jepa-readme] · [实验报告][wxy-jepa-results]

> 三源世界模型 · 物 → 象 → 义

作者在 32 × 32 合成推物任务中测试 INTACT 风格的意图头与 SADL。在三个 CPU 种子上，联合模型采用单步带校验规划时平均成功率为 **66.67%**，使用 CEM 的基线模型为 **28.33%**。联合模型的贪心控制平均为 **49.44%**。带校验组与基线的模型和规划器均不同。

在另一组[单种子 ALOHA 方块交接仿真][wxy-jepa-aloha-adaptation]中，作者用无标签试验适配世界模型和价值头，同时对齐 RGB 统计量并冻结图像编码器。在 30 次未参与适配的光照变化试验中，带校验策略从适配前的 **14/30** 升至一轮后的 **20/30**，三轮后降回 **14/30**。

<br>

<a name="jepa-rsi"></a>

### ⭐ JEPA-RSI [![GitHub stars][jepa-rsi-stars]][jepa-rsi]

**作者 Chleba** · [仓库][jepa-rsi] · [README][jepa-rsi-readme] · [工程报告][jepa-rsi-report] · [评估 JSON][jepa-rsi-results]

> 在单张 RTX 5090 上进行后训练。

项目将 [open_solved_jepa][solved] 的切向预测器用于书面答案重排。作者在 104 道题上每题采样 4 次，估算的整体 `pass@1` 从基线的 **53.61%** 升至 v2 的 **65.87%**，但在 18 道 LiveCodeBench v6 题上从 **45.8%** 降至 **40.3%**。其中有 30 道题的候选答案有对有错，v2 验证器在不执行候选答案的情况下选对了 **24/30** 题。

[12 月 26 日的仓库快照][jepa-rsi-release]公开了另一个 950 亿参数后训练模型的评估代码。在 [Terminal-Bench 2.1 的 24 道分层抽样任务][jepa-rsi-terminal-bench]上，两组均使用标准模型权重和同一个智能体。作者报告后训练模型成功 **21/24** 次，NemoChonk 基线成功 **12/24** 次，失败均为超时。后训练配方仍未公开，这一对比衡量的是整套后训练流程的效果。

在 [12 月 28 日的 Terminal-Bench 报告][jepa-rsi-terminal-v4]中，三个模型使用同一智能体，并保留交错思考。在同样的 24 项任务上，NemoChonk 基线、v3.0 和 v4.0 分别通过 **17/24**、**20/24** 和 **21/24**。v4.0 有一次超时和两次其他失败。在 [2,396 项 Matilda-24 任务][jepa-rsi-matilda-v4]上，v4.0 通过 **2,031** 项，基线和 v3.0 分别通过 **2,003** 和 **2,033** 项。这些对比评估整套后训练后的模型。

在 [12 月 29 日更新][jepa-rsi-terminal-v5]中，v5.0 在同一 24 项分层子集上保留交错思考，通过 **22/24** 项（基线 **17/24**）。两次失败中一次超时。运行只使用标准模型权重。在同一批 [2,396 项 Matilda-24 任务][jepa-rsi-matilda-v5]上，关闭测试时 JEPA 重排后，v5.0 通过 **2,041** 项，基线通过 **2,003** 项。

<br>

<a name="easyjepa"></a>

### ⭐ easyJEPA Studio [![GitHub stars][easyjepa-stars]][easyjepa]

**作者 Jeffrey (Dongkyu) Kim（vkehfdl1）** · [仓库][easyjepa] · [README][easyjepa-readme] · [基准 JSON][easyjepa-results] · [评估代码][easyjepa-eval]

> 面向 Hugging Face LeRobot SO-101 六自由度机械臂的交互式机器人世界模型工作台。

项目采用 INTACT 风格的动作头，在 Apple Silicon MPS 上的 MuJoCo 仿真中测试 SADL。拾取放置使用相同的 10 个留出的随机起点，SADL 权重成功 **10/10** 次，原版权重为 **0/10**，编码器有效秩分别为 **75.77** 和 **2.39**（上限为 128）。两组分别训练 48 和 34 轮。SADL 权重在精准堆叠与接触推物中分别成功 **8/10** 和 **10/10** 次。报告仅对拾取放置提供了原版对照。

![MuJoCo 拾取放置中原版 JEPA 与 INTACT 加 SADL 的并排对照][easyjepa-image]

<br>

<a name="intact-zero-repro"></a>

### ⭐ INTACT-zero-reproduce [![GitHub stars][intact-zero-repro-stars]][intact-zero-repro]

**作者 Foreloop Lab** · [仓库][intact-zero-repro] · [README 与结果][intact-zero-repro-readme] · [评估代码][intact-zero-repro-eval]

> 两台 PiPER 机械臂在 MuJoCo 中学习拼出 **JEPA** 并将**魔方的一面转动一次**。

作者根据 [INTACT-Zero 演示][intact-zero-site]自行训练策略，并公开训练代码与权重。每种条件使用 80 个留出布局，拼字策略按严格标准在无扰动时成功 **80/80** 次，在移动 P、强制张开夹爪以打断 A 的抓取并延迟移动 J 的组合扰动下成功 **75/80** 次。采用更严的摆放容差后，后者降至 **53/80**。魔方策略在无扰动和左右夹爪各一次抓取受阻的条件下，均以 **80/80** 次成功完成单面 90° 转动。转动中途强制松爪仍是已知失败情形。测试覆盖 MuJoCo 和虚拟 CAN 总线，尚未测试实体机器人。

<br>

<a name="intact-zero-technical-comment"></a>

### ⭐ INTACT-Zero 技术评论 [![GitHub stars][intact-zero-technical-comment-stars]][intact-zero-technical-comment]

**作者 Lee7417** · [仓库][intact-zero-technical-comment] · [评论全文][intact-zero-technical-comment-readme] · [配对结果][intact-zero-technical-comment-results] · [复算说明][intact-zero-technical-comment-method]

> 即使每项演示都能复现，仍需要提供证据或修正原有表述。

作者对早期 CLEAR-LeWM v1.0.0 的 PushT 仿真记录做了 **1,800 对**重分析，分别在 Moderate 和 Strict 方案下按测试起点匹配 Direct 与 Guarded A，覆盖三个训练种子和三个评估种子。Moderate 的 900 对中，Direct 成功 **774** 次，Guarded A 成功 **789** 次。Strict 的 900 对中，两者分别成功 **665** 和 **662** 次，有 **179** 对的成败结果不同。这些是既有评估记录的统计，未测量 INTACT-Zero 或实体机器人表现。

<br>

<a name="intact-jepa-demo"></a>

### ⭐ INTACT-JEPA demo [![GitHub stars][intact-jepa-demo-stars]][intact-jepa-demo]

**作者 AlexWUrobot** · [仓库][intact-jepa-demo] · [README][intact-jepa-demo-readme] · [基准结果][intact-jepa-demo-results]

> 一个可运行的小型实现，用于复现方法的核心思路。

作者在 32 × 32 的双房间仿真中实现早期 INTACT 方法。门的位置随试验变化。目标在另一房间时，使用两项意图损失的直接控制成功率为 **71 ± 5%**，仅训练目标意图时为 **92 ± 3%**。使用两项损失的带校验搜索为 **58 ± 2%**。结果为三个训练种子的均值 ± 标准差，每个种子的每组目标使用 100 次留出试验。测试仅覆盖这个简化环境。

后续[消融实验][intact-jepa-demo-ablation]沿用三个训练种子、每组每种子 100 局的设置。减少训练数据后，随机门位置的跨房间任务中，两项损失的直接控制为 **53 ± 2%**，仅用目标意图为 **34 ± 2%**。[另一项固定门位置的诊断][intact-jepa-demo-search]使用同一双损失模型，按潜空间距离和解码位置距离对 CEM 轨迹评分，跨房间成功率分别为 **17 ± 3%** 和 **63 ± 4%**。位置评分额外使用了带坐标标签训练的读出器。

<br>

<a name="11m-act"></a>

### ⭐ 11M-ACT [![GitHub stars][11m-act-stars]][11m-act]

**作者 rippuzzle** · [仓库][11m-act] · [README 与结果][11m-act-readme] · [评估代码][11m-act-eval]

> 面向双臂操作的 1,100 万参数 ACT 策略。

作者在 MuJoCo 中用双 PiPER 机械臂和 Action Chunking with Transformers 实现 [INTACT-Zero 演示][intact-zero-site]中的四项任务。单任务策略在无扰动、轻度扰动和强扰动下的平均成功率分别为 **69.1%**、**51.6%** 和 **19.7%**。每项任务的三种条件共用相同的 80 个起始场景。魔方转面成功率从无扰动时的 **100%** 降至强扰动时的 **10.0%**。策略使用模仿学习，评估在仿真中进行。

<br>

<a name="jepa-performer"></a>

### ⭐ JEPA Performer [![GitHub stars][jepa-performer-stars]][jepa-performer]

**作者 CherryRH** · [仓库][jepa-performer] · [README][jepa-performer-readme] · [架构与基准][jepa-performer-results]

> 轻量级 MuJoCo 88 键音乐会钢琴仿真与自监督 JEPA 世界模型。

项目将 INTACT 风格的意图头和 SADL 用于灵巧手钢琴仿真控制。14 首评测曲各测试 5 次初始手腕扰动。分指 token 模型的起音 F1 为 **0.7360**，MLP 为 **0.7090**。逐帧 F1 从 **0.8380** 降至 **0.8177**，手腕移动范围有限，在需要换把位时会出现漏音。

<br>

<a name="jepa-ttt-slow-features"></a>

### ⭐ jepa-ttt-slow-features [![GitHub stars][jepa-ttt-slow-features-stars]][jepa-ttt-slow-features]

**作者 Alexander Panin** · [仓库][jepa-ttt-slow-features] · [README][jepa-ttt-slow-features-readme] · [实验方案][jepa-ttt-slow-features-protocol] · [结果 CSV][jepa-ttt-slow-features-results]

> 适配会改变慢特征规划的作用吗？

作者使用公开 SADL 权重，每组用 64 次试验收集数据进行适配，收集时仅用 L2 选择动作。在移动增益为 0.7 的 768 项留出 TwoRoom 远距离目标任务上，SADL 3073 使用慢特征评分时，适配前后分别成功 **48/768** 和 **203/768** 次。使用 L2 评分时分别为 **1/768** 和 **3/768**。评估时固定模型权重。L2 在这组试验中本就很少成功，实验只覆盖一种仿真环境。

[12 月 29 日的后续实验][jepa-ttt-followup]修正了原始 LeWM 对照的动作归一化。在正常移动增益、每种评分 768 项留出任务下，适配带来的慢特征评分相对 L2 的优势增量从 **30.21** 修正为 **10.81 个百分点**。使用慢特征评分时，按相同更新次数在新收集数据上适配，相较于用存档轨迹继续训练，在八种条件下高 **16.02–59.64 个百分点**。[配对结果 CSV][jepa-ttt-followup-csv]对应相同的远距离目标；数据分布和更新时机都发生了变化。

<br>

<a name="bidirectional-intent-jepa"></a>

### ⭐ bidirectional-intent-jepa [![GitHub stars][bidirectional-intent-jepa-stars]][bidirectional-intent-jepa]

**作者 drmysore** · [仓库][bidirectional-intent-jepa] · [README][bidirectional-intent-jepa-readme] · [结果 JSON][bidirectional-intent-jepa-results]

> 双向潜空间世界模型（`ReWorldModel`）与免搜索意图控制（`INTACT`）。

作者在 32 × 32 RGB 走廊仿真中将 INTACT 风格的控制器与双向潜空间模型结合。使用 CPU 和一个种子评估 24 项任务时，免搜索控制器成功 **16/24** 次，前向 CEM 成功 **12/24** 次。在八条最长路线中，免搜索控制器成功 **3/8** 次，双向搜索成功 **7/8** 次。模型使用仿真中收集的 220 条无奖励探索轨迹训练。

<br>

<a name="ac-intact"></a>

### ⭐ Action-Causal INTACT [![GitHub stars][ac-intact-stars]][ac-intact]

**作者 johnlowe0807** · [仓库][ac-intact] · [README 与结果][ac-intact-readme] · [扰动代码][ac-intact-eval]

> 基于 INTACT 架构，不用前向损失或 SIGReg 训练编码器的 JEPA 模型

作者不再将前向损失的梯度传给编码器，改用逆动力学动作目标，并保留 INTACT 的动作头损失。两组使用同一 Direct 规划器，每项任务的每种条件配对评估 500 次（种子 0、1、42、2、3 各 100 次）。相较于已发布的 INTACT 权重（训练种子 3072），像素噪声（σ = 25）下 PushT 成功率从 **21.2%** 升至 **75.6%**，相机在各轴 ±5 像素内随机偏移并叠加逐帧抖动时（`shift:5`），TwoRoom 从 **97.2%** 降至 **74.0%**。新模型只用一个训练种子，评估从训练数据集抽样。

<br>

<a name="intact-zero-hl"></a>

### ⭐ intact-zero-hl [![GitHub stars][intact-zero-hl-stars]][intact-zero-hl]

**作者 Copula Lab** · [仓库][intact-zero-hl] · [README][intact-zero-hl-readme] · [种子清单][intact-zero-hl-plan] · [结果 JSON][intact-zero-hl-results] · [策略][intact-zero-hl-policy]

> 一套 5,099 字节的纯 Python 策略

Copula Lab 针对受 [INTACT-Zero 演示][intact-zero-site]启发的五项任务编写了手工策略。在 MuJoCo 记录中，每项任务使用 500 个冻结的留出种子，共成功 **2,500/2,500** 次。控制器读取仿真关节状态、物体位姿和目标。复建的耳机任务使用 PiPER 机械臂，魔方放在支架上且只有一层可转动。

<br>

<a name="intact-zero-5kb"></a>

### ⭐ intact-zero-5kb [![GitHub stars][intact-zero-5kb-stars]][intact-zero-5kb]

**作者 ZhiyaoWen999** · [仓库][intact-zero-5kb] · [README][intact-zero-5kb-readme] · [逐局 CSV][intact-zero-5kb-trials] · [选臂消融][intact-zero-5kb-arms]

> 用一套手写 Python 策略控制两种仿真机器人配置。

4,430 字节的控制器在普通任务中各读取一帧 RGB 图像，在字母受扰归位任务中按四个预设时刻取图。MuJoCo 的五种条件共记录 **88/88** 次成功，原计划 100 次中有 12 次记录不完整。另在 384 个拼字布局的配对测试中，按字母固定用臂成功 **89/384** 次，按位置选臂并在操作后收臂成功 **378/384** 次。每个布局中两种策略的起始画面和状态相同。

![两台 PiPER 机械臂转动魔方一层，右侧为控制器看到的画面][intact-zero-5kb-image]

<br>

<a name="myjepa"></a>

### ⭐ myjepa [![GitHub stars][myjepa-stars]][myjepa]

**作者 HaochenZhao** · [仓库][myjepa] · [README][myjepa-readme] · [结果 JSON][myjepa-results]

> 用一套 4,335 字节、仅输入 RGB 图像的启发式策略完成五项仿真操作任务。

作者在带可见色标的自建 MuJoCo 工作台上复建 [INTACT-Zero 演示任务][intact-zero-site]。固定策略后，每项任务进行 5,000 次新试验，对位姿、摩擦和质量使用留出设置，共成功 **24,980/25,000** 次。两次推扰后的拼字成功次数最少，为 **4,987/5,000**。结果仅覆盖该带色标工作台及其测试分布。

<br>

<a name="five-demos-mujoco"></a>

### ⭐ Five Demos in MuJoCo [![GitHub stars][five-demos-mujoco-stars]][five-demos-mujoco]

**作者 YasinOlin** · [仓库][five-demos-mujoco] · [README][five-demos-mujoco-readme] · [配对结果][five-demos-mujoco-paired] · [压力测试结果][five-demos-mujoco-stress]

> 策略使用几何信息、反馈和接触物理。

作者用笛卡尔夹爪和已知物体形状复建 [INTACT-Zero 演示任务][intact-zero-site]。在 24 组有两次定时字母推扰的配对布局中，反馈策略归位 **24/24** 次，回放无扰动动作则为 **0/24**。另一组固定策略的试验将位姿噪声和偏差增至默认值的三倍，魔方任务通过 **98/100** 次。基准使用简化的 MuJoCo 工作台。

<br>

<a name="5kb-robot"></a>

### ⭐ 5 KB Robot [![GitHub stars][5kb-robot-stars]][5kb-robot]

**作者 ziangit** · [仓库][5kb-robot] · [README][5kb-robot-readme] · [留出结果][5kb-robot-holdout] · [目标互换试验][5kb-robot-swap]

> 一套 RGB 控制器完成五项 MuJoCo 双臂任务。

受 [INTACT-Zero 演示][intact-zero-site]启发，合计 4,948 字节的控制器和相机代码在随机留出测试中成功 **5,998/6,000** 次，每种条件 1,000 次。两次失败均发生在接近物体时受推扰的归位条件中，其中一次因无法生成有效推扰而判失败。配对核查保持物理场景不变、只更改图像中的目标，标记笔和耳机任务分别从 **100/100** 降至 **0/100** 和 **1/100**。场景几何与相机内参已知。

<br>

<a name="heuristic-piper"></a>

### ⭐ Heuristic Learning with OPEN PiPER [![GitHub stars][heuristic-piper-stars]][heuristic-piper]

**作者 hrm-666** · [仓库][heuristic-piper] · [README 与演示][heuristic-piper-readme] · [策略][heuristic-piper-policy] · [评估器][heuristic-piper-eval]

> 在 Isaac Sim 中用两台 PiPER 机械臂探索启发式学习方法。

作者为受 [INTACT-Zero 演示][intact-zero-site]启发的五项任务编写了手工控制器。项目 README 报告在 Isaac Sim 中每项任务使用 50 个随机种子，共成功 **248/250** 次，两次失败均发生在 JEPA 拼字任务。仓库提供评估器及带种子的演示，README 公开了汇总次数，逐局记录尚未公开。

![PiPER 机械臂在 Isaac Sim 中应对四次扰动并将字母归位][heuristic-piper-image]

<br>

<a name="solved-jepa-4plus1-hl"></a>

### ⭐ Solved-JEPA 4+1 [![GitHub stars][solved-jepa-4plus1-hl-stars]][solved-jepa-4plus1-hl]

**作者 PzMNo1** · [仓库][solved-jepa-4plus1-hl] · [README][solved-jepa-4plus1-hl-readme] · [结果与局限][solved-jepa-4plus1-hl-report] · [THANK 试验记录][solved-jepa-4plus1-hl-trials]

> 针对 Jiayi Weng 的“用启发式学习完成 solved JEPA 4+1”挑战的独立尝试

维护者说明控制器由自动化智能体编写，沿用 Copula Lab 的 MuJoCo 任务与评估器，使用仿真状态和数值逆运动学。20,956 字节的策略超过挑战的体积目标。在沿用相同笔画几何的 10 种子拼字测试中，THANK 成功 **8/10** 次，种子 3 和 6 超时。所引快照的完整留出测试仍待发布。

<br>

<a name="heuristic-learning-practice"></a>

### ⭐ Heuristic Learning Practice [![GitHub stars][heuristic-learning-practice-stars]][heuristic-learning-practice]

**作者 yokipan77-gif** · [仓库][heuristic-learning-practice] · [README][heuristic-learning-practice-readme] · [归位策略][heuristic-learning-practice-policy]

> 任务设计参考了 INTACT-Zero 的机械操作题目。

作者公开了五份受 [INTACT-Zero 演示][intact-zero-site]启发的任务策略源码，包括虚拟魔方求解和基于 RGB 的字母归位。仓库记录拆分后的每份策略各复跑一局。核验所述大规模测试还需要完整仿真环境和原始留出试验记录。

<br>

<a name="five-on-cpu"></a>

### ⭐ Five on CPU [![GitHub stars][five-on-cpu-stars]][five-on-cpu]

**作者 gaoypeng** · [项目目录][five-on-cpu-directory] · [README][five-on-cpu-readme] · [留出试验 CSV][five-on-cpu-trials] · [同色对照试验][five-on-cpu-same-color]

> 同一程序控制两个笛卡尔夹爪，接收任务名称和合成的俯视 RGB 图像。

作者用简化的 MuJoCo 夹爪复建了五项受 [INTACT-Zero 演示][intact-zero-site]启发的任务。各任务共用同一组 100 个种子，固定启发式策略后共通过 **499/500** 次留出试验，唯一失败是耳机盒盖超出角度阈值。将拼字和标记笔任务内的所有可动物体改成相同的紫色后，回放各通过 **100/100** 次。策略仍依赖高饱和度的前景颜色。

## 社区资源与工具

<a name="jepa-radar"></a>

### JEPA Radar [![GitHub stars](https://img.shields.io/github/stars/wenyu-robot/jepa-radar.svg?style=social)](https://github.com/wenyu-robot/jepa-radar)

**作者 wenyu-robot** · [仓库][radar] · [README][radar-readme] · [在线体验][radar-site]

单页交互式 JEPA 研究指南，梳理 Yann LeCun 与浙大孙俊涵团队的 11 个研究里程碑。可以在 SADL 模拟器中调节编码器供给与投影端需求，也可以对比 INTACT 与 CEM 搜索。

> **前瞻推演**　作者对未来模型能力的推测尚未得到实验验证。

<p align="center">
  <a href="https://wenyu-robot.github.io/jepa-radar/"><img src="https://raw.githubusercontent.com/wenyu-robot/jepa-radar/08820ab631ebe9d26404d7fcde1498990e6b14ba/og-cover.png" width="600" alt="JEPA Radar 交互式研究指南封面，点击访问网站"></a><br>
  <sub>JEPA Radar · 封面来自 wenyu-robot</sub>
</p>

<a name="solved-jepa"></a>

### solved-jepa [![GitHub stars](https://img.shields.io/github/stars/hhxpoint/solved-jepa.svg?style=social)](https://github.com/hhxpoint/solved-jepa)

**作者 hhxpoint** · [仓库][archive] · [README][archive-readme] · [arXiv 抓取脚本][arxiv-script]

归档 12 月 13 日的声明和后续讨论，汇集事件时间线、帖文、截图，以及 INTACT、SADL 等论文的主图和核心结果。仓库附有从 arXiv 抓取最新 JEPA 论文的脚本。

<a name="jepa-watch"></a>

### jepa-watch [![GitHub stars](https://img.shields.io/github/stars/hcpdf/jepa-watch.svg?style=social)](https://github.com/hcpdf/jepa-watch)

**作者 hcpdf** · [仓库][watch] · [部署指南][watch-readme] · [工作流][watch-workflow]

通过 GitHub Actions 跟踪孙俊涵的公开发布动态。发现 GitHub 新仓库或新推送、Hugging Face 新模型或数据集，或 arXiv 上有他署名的新论文时，通过钉钉机器人发送通知。

<a name="junhan-sun-jepa"></a>

### junhan_sun_jepa [![GitHub stars](https://img.shields.io/github/stars/ThePeeps191/junhan_sun_jepa.svg?style=social)](https://github.com/ThePeeps191/junhan_sun_jepa)

**作者 ThePeeps191** · [仓库][junhan-sun-jepa] · [README][junhan-sun-jepa-readme] · [页面源码][junhan-sun-jepa-source]

> 用一页梳理孙俊涵 2026 年 12 月声称“彻底解决”JEPA 一事，涵盖原话、流出的材料、非官方代码展示的结果和尚缺的证据。

作者将转述的聊天内容标为未经核实。

<a name="has-jepa-been-solved"></a>

### Has JEPA been solved? [![GitHub stars][has-jepa-been-solved-stars]][has-jepa-been-solved]

**作者 alexisdpc** · [仓库][has-jepa-been-solved] · [README][has-jepa-been-solved-readme] · [技术笔记源码][has-jepa-been-solved-notes] · [在线指南][has-jepa-been-solved-site]

> 用可视化方式介绍孙俊涵 12 月的声明及此前的研究。

Alexis Plascencia 以玻璃杯掉落的动画讲解潜空间预测和表征坍塌，配套技术笔记推导公式并链接到原始论文。

<a name="jepa-solved-tracker"></a>

### JEPA Solved Tracker

**作者 JEPA Solved Tracker** · [网站][jepa-solved-tracker] · [论文阅读清单][jepa-solved-tracker-papers]

> 状态面板、时间线和来源，并标注最近核查时间。

独立站点，分别追踪论文、代码、权重和独立复现进展，并链接到孙俊涵原帖、此前的 SADL 和 INTACT 工作，以及 [open_solved_jepa][solved]。12 月 20 日新增的清单按年份和主题整理 JEPA 论文，并附阅读提示。

<a name="world-model-atlas"></a>

### World Model Atlas [![GitHub stars][world-model-atlas-stars]][world-model-atlas]

**作者 Gerry Burde（Gerry9000）** · [仓库][world-model-atlas] · [README][world-model-atlas-readme] · [目录 JSON][world-model-atlas-catalog]

> 面向 JEPA 和潜空间世界模型的三层研究图谱、开放权重索引、防坍塌基准记录与六项核验进度。

目录将孙俊涵 12 月 13 日的声明标为未经验证，并列出作者设定的核验标准，包括跨模态迁移、实机试验和独立复现。目录也收录公开权重，并将声明进展与社区实验结果分别记录。

<a name="jepa-reproducibility-audit"></a>

### JEPA 可复现性审查 [![GitHub stars][jepa-reproducibility-audit-stars]][jepa-reproducibility-audit]

**作者 ToniAdreal** · [仓库][jepa-reproducibility-audit] · [README][jepa-reproducibility-audit-readme] · [声明登记表][jepa-reproducibility-audit-registry]

> JEPA 研究软件可复现性审查的复现材料。

登记表记录了截至 12 月 19 日孙俊涵声明的公开发布证据，以及对 [open_solved_jepa][solved] 权重加载方式的审查。上游项目随后修改了[权重加载与保存方式][solved-checkpoint-update]。材料也登记了仍在复测的早期 JEPA 项目结果。

<a name="beyond-human-senses"></a>

### Beyond Human Senses [![GitHub stars][beyond-human-senses-stars]][beyond-human-senses]

**作者 MagicKidd** · [仓库][beyond-human-senses] · [README][beyond-human-senses-readme] · [证据时间线][beyond-human-senses-evidence]

独立笔记汇总 12 月 13 日的声明、回复和演示录像，并列出验证策略是否使用在线世界模型预测所需的证据。非视觉传感实验仍处于提案阶段。

<a name="jepa-101"></a>

### JEPA 101 [![GitHub stars][jepa-101-stars]][jepa-101]

**作者 divine-benevolence** · [仓库][jepa-101] · [在线指南（英文）][jepa-101-site] · [声明章节（英文）][jepa-101-claim]

这份交互式指南介绍 JEPA 的训练与评估。12 月 29 日核查的章节梳理孙俊涵的声明，区分此前的 INTACT、SADL 和社区工作，并列出核查发布证据时可检查的事项。


## 讨论时间线

2026 年 12 月 · 北京时间 · [X 话题页][topic]

| UTC+8 | 发言人 | 讨论 |
| :--- | :--- | :--- |
| 12/13<br>22:39 | 孙俊涵 | [发帖称已解决 JEPA][sun]，提到多模态时代即将到来，并承诺开源。 |
| 12/14<br>04:36 | Yann LeCun | [在孙俊涵原帖下回复][eyes] 👀。 |
| 12/14<br>19:02 | Yann LeCun | [在同一讨论串中回复另一位用户][wait]时写道：“We'll see the results.”（等结果出来再看。） |

> **导师回应（转述）** · 据 [X 榜单 12 月 14 日的话题摘要][zhao-report]，[赵昊][hao-zhao]认为结果很强。截至 12 月 15 日，尚未核实章国锋或赵昊是否就这次声明公开发言。

## 参与贡献

欢迎提交与[孙俊涵原帖][sun]相关的社区实验、资料、追踪工具或官方发布进展。可以直接提交 PR，也可以在 [Issues](https://github.com/Tesla-SHT/awesome-solved-jepa/issues) 中分享来源。**实验未达预期也欢迎投稿。**

**如何提交 Pull Request**

1. **Fork 本仓库**并新建分支。先查看[已有 PR](https://github.com/Tesla-SHT/awesome-solved-jepa/pulls)，避免重复提交。
2. **同步编辑** `README.md` 和 `README.zh-CN.md`。参照[贡献指南](CONTRIBUTING.md)，注明作者，沿用或忠实翻译原项目简介，原图和演示链接请固定到具体提交。
3. **[提交 PR](https://github.com/Tesla-SHT/awesome-solved-jepa/compare)** 到 `main` 分支，附上原始来源，说明它与这次声明的关系。

<p align="center"><b><a href="#awesome-solved-jepa">返回顶部 ↑</a> · <a href="https://github.com/Tesla-SHT/awesome-solved-jepa/compare">提交 PR</a></b></p>

[sun]: https://x.com/DavidSunok47/status/2132123317746499813
[solved]: https://github.com/vanwayplus/open_solved_jepa
[tiny]: https://github.com/mingyangbj/tiny-mm-jepa
[sun-profile]: https://davidsunok.github.io/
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
[jepa-gramreg-v17-results]: https://github.com/TPFLegionaire/jepa-gramre/blob/4f3aa46ed040a37ab9c77929034e3b1ee15da3bb/results/v17_ogbench_and_libero_results.json
[jepa-gramreg-v17-protocol]: https://github.com/TPFLegionaire/jepa-gramre/blob/4f3aa46ed040a37ab9c77929034e3b1ee15da3bb/benchmarks/v17_ogbench_and_libero_benchmarks.py
[jepa-rsi-release]: https://github.com/Chleba/jepa_rsi_llm/blob/5d145591d79b9aae86e1af3299bd68d6a8443d8f/README.md
[jepa-rsi-terminal-bench]: https://github.com/Chleba/jepa_rsi_llm/blob/5d145591d79b9aae86e1af3299bd68d6a8443d8f/results/terminal_bench_2_1/TB21_PURE_WEIGHTS_REPORT.md
[easyjepa]: https://github.com/vkehfdl1/easyjepa
[easyjepa-stars]: https://img.shields.io/github/stars/vkehfdl1/easyjepa.svg?style=social
[easyjepa-readme]: https://github.com/vkehfdl1/easyjepa/blob/488d9174fec29cb39b039e645f8028a4be457291/README.md
[easyjepa-results]: https://github.com/vkehfdl1/easyjepa/blob/488d9174fec29cb39b039e645f8028a4be457291/engine/checkpoints/benchmark_summary.json
[easyjepa-eval]: https://github.com/vkehfdl1/easyjepa/blob/488d9174fec29cb39b039e645f8028a4be457291/engine/train_checkpoints.py
[easyjepa-image]: https://raw.githubusercontent.com/vkehfdl1/easyjepa/488d9174fec29cb39b039e645f8028a4be457291/docs/assets/compare-vanilla-vs-sadl.png
[latentlab-jam-results]: https://github.com/WayneJin0918/LatentLab/blob/93311c18ca37773dd6e0c6e7821a1afc0b2f649d/benchmarks/v21_robo_v2_jam_small_sft.json
[wxy-jepa-aloha-adaptation]: https://github.com/chy3xyz/wxy-jepa/blob/96cf9f8ef9732a5ac309cc964c821f3070a6e5ff/results/bench_gym_aloha_v8_online_adapt_s0.json
[split-jepa-arc]: https://github.com/atveit/split-jepa-world-models/blob/103ded4ced667848ab19202f18973c04ac8b4fb3/artifacts/arc3_split_jepa_report.json
[latentlab-wae-results]: https://github.com/WayneJin0918/LatentLab/blob/32317b15b6ac070e3becb710e904ca91e44383bf/benchmarks/v22_robo_v2_wae_no_reg_sft.json
[latentlab-gramreg-results]: https://github.com/WayneJin0918/LatentLab/blob/32317b15b6ac070e3becb710e904ca91e44383bf/benchmarks/v21_robo_v2_with_jepa_gramreg.json
[jepa-gramreg-v19-results]: https://github.com/TPFLegionaire/jepa-gramre/blob/2f899e29c81a8eef05ea3438f493a043b691dca2/results/v19_complete_column_sweep_results.json
[jepa-gramreg-v19-so101]: https://github.com/TPFLegionaire/jepa-gramre/blob/2f899e29c81a8eef05ea3438f493a043b691dca2/results/v19_real_so101_complete_sweep_results.json
[intact-zero-repro]: https://github.com/Foreloop-Lab/INTACT-zero-reproduce
[intact-zero-repro-stars]: https://img.shields.io/github/stars/Foreloop-Lab/INTACT-zero-reproduce.svg?style=social
[intact-zero-repro-readme]: https://github.com/Foreloop-Lab/INTACT-zero-reproduce/blob/cd96ed3ccd8d9ee9adedebad657a0eefb8f1c61b/README.md
[intact-zero-repro-eval]: https://github.com/Foreloop-Lab/INTACT-zero-reproduce/blob/cd96ed3ccd8d9ee9adedebad657a0eefb8f1c61b/simulation/rollout.py
[intact-zero-technical-comment]: https://github.com/Lee7417/intact-zero-technical-comment
[intact-zero-technical-comment-stars]: https://img.shields.io/github/stars/Lee7417/intact-zero-technical-comment.svg?style=social
[intact-zero-technical-comment-readme]: https://github.com/Lee7417/intact-zero-technical-comment/blob/8aa6fded1504b329769736fac4a4288110a4f2ac/README.zh-CN.md
[intact-zero-technical-comment-results]: https://github.com/Lee7417/intact-zero-technical-comment/blob/8aa6fded1504b329769736fac4a4288110a4f2ac/audit/summary.csv
[intact-zero-technical-comment-method]: https://github.com/Lee7417/intact-zero-technical-comment/blob/8aa6fded1504b329769736fac4a4288110a4f2ac/audit/README.md
[latentlab-track2-results]: https://github.com/WayneJin0918/LatentLab/blob/116ab69dabe0eec1dc338764a01064bc690db0e5/benchmarks/v24_robo_platonic_action_primary.json
[latentlab-track2-protocol]: https://github.com/WayneJin0918/LatentLab/blob/116ab69dabe0eec1dc338764a01064bc690db0e5/latentbench-robo/README.md
[intact-appendix-k]: https://github.com/zju3dv/INTACT-JEPA/blob/e88a8f10cf1fc31d90b6bd6bc898ab5156de3f8e/manifests/appendix_k/pusht_80_10_10_seed20260719.json
[sphere-wm-cube-results]: https://github.com/William-muskus/sphere-wm/blob/fdd5c530b2c4c8b044e7c2cafcb7ededf640d739/results/mujoco_rubiks_zero_demo.json
[sphere-wm-cube-protocol]: https://github.com/William-muskus/sphere-wm/blob/fdd5c530b2c4c8b044e7c2cafcb7ededf640d739/lewm_crown/bench_mujoco_rubiks_zero_demo.py
[jepa-rsi-terminal-v4]: https://github.com/Chleba/jepa_rsi_llm/blob/e4db8d494ab086cec081224a2000ad68898baa40/results/terminal_bench_2_1/TB21_PURE_WEIGHTS_REPORT.md
[jepa-rsi-matilda-v4]: https://github.com/Chleba/jepa_rsi_llm/blob/e4db8d494ab086cec081224a2000ad68898baa40/results/matilda24_nemochonk/MATILDA24_FULL_V4_0_VS_BASE.md
[intact-jepa-demo]: https://github.com/AlexWUrobot/intact-jepa-demo
[intact-jepa-demo-stars]: https://img.shields.io/github/stars/AlexWUrobot/intact-jepa-demo.svg?style=social
[intact-jepa-demo-readme]: https://github.com/AlexWUrobot/intact-jepa-demo/blob/0f083ab762e972125d9b4820fb7935be4e5731a1/README.md
[intact-jepa-demo-results]: https://github.com/AlexWUrobot/intact-jepa-demo/blob/0f083ab762e972125d9b4820fb7935be4e5731a1/docs/benchmark.md
[11m-act]: https://github.com/rippuzzle/11M-ACT
[11m-act-stars]: https://img.shields.io/github/stars/rippuzzle/11M-ACT.svg?style=social
[11m-act-readme]: https://github.com/rippuzzle/11M-ACT/blob/8533bf30343477ed0408229fa8af19685395bbd8/README.md
[11m-act-eval]: https://github.com/rippuzzle/11M-ACT/blob/8533bf30343477ed0408229fa8af19685395bbd8/evaluate.py
[jepa-performer]: https://github.com/CherryRH/JEPAPerformer
[jepa-performer-stars]: https://img.shields.io/github/stars/CherryRH/JEPAPerformer.svg?style=social
[jepa-performer-readme]: https://github.com/CherryRH/JEPAPerformer/blob/83980b1ffac63ab5417fe14ccd0aaf0be10f16f2/README.md
[jepa-performer-results]: https://github.com/CherryRH/JEPAPerformer/blob/83980b1ffac63ab5417fe14ccd0aaf0be10f16f2/docs/JEPA_ARCHITECTURE.md
[beyond-human-senses]: https://github.com/MagicKidd/Beyond-Human-Senses
[beyond-human-senses-stars]: https://img.shields.io/github/stars/MagicKidd/Beyond-Human-Senses.svg?style=social
[beyond-human-senses-readme]: https://github.com/MagicKidd/Beyond-Human-Senses/blob/e7ee4618a8be68fca4646abb207c67f60900db61/README.md
[beyond-human-senses-evidence]: https://github.com/MagicKidd/Beyond-Human-Senses/blob/e7ee4618a8be68fca4646abb207c67f60900db61/EVIDENCE.md
[jepa-ttt-slow-features]: https://github.com/panin1990/jepa-ttt-slow-features
[jepa-ttt-slow-features-stars]: https://img.shields.io/github/stars/panin1990/jepa-ttt-slow-features.svg?style=social
[jepa-ttt-slow-features-readme]: https://github.com/panin1990/jepa-ttt-slow-features/blob/668f5913e78e0d7458b176f6a567fcac48419b20/README.md
[jepa-ttt-slow-features-protocol]: https://github.com/panin1990/jepa-ttt-slow-features/blob/668f5913e78e0d7458b176f6a567fcac48419b20/PROTOCOL.md
[jepa-ttt-slow-features-results]: https://github.com/panin1990/jepa-ttt-slow-features/blob/668f5913e78e0d7458b176f6a567fcac48419b20/results.csv
[bidirectional-intent-jepa]: https://github.com/drmysore/bidirectional-intent-jepa
[bidirectional-intent-jepa-stars]: https://img.shields.io/github/stars/drmysore/bidirectional-intent-jepa.svg?style=social
[bidirectional-intent-jepa-readme]: https://github.com/drmysore/bidirectional-intent-jepa/blob/8497a09c8c32a8f320732dd272d8771a84e55306/README.md
[bidirectional-intent-jepa-results]: https://github.com/drmysore/bidirectional-intent-jepa/blob/8497a09c8c32a8f320732dd272d8771a84e55306/results/metrics.json
[sun-bio]: https://github.com/DavidSunok/DavidSunok.github.io/blob/10372ba96ce8afe4cd77797d3f4376a3b21a6702/index.html
[sun-belief-preprint]: https://arxiv.org/abs/2612.44217v1
[sun-spectral-preprint]: https://arxiv.org/abs/2612.44225v1
[jepa-rsi-terminal-v5]: https://github.com/Chleba/jepa_rsi_llm/blob/bf1d338cf28cba1a0b9d6055b199092af03f8210/results/terminal_bench_2_1/TB21_PURE_WEIGHTS_REPORT.md
[jepa-rsi-matilda-v5]: https://github.com/Chleba/jepa_rsi_llm/blob/bf1d338cf28cba1a0b9d6055b199092af03f8210/results/matilda24_nemochonk/MATILDA24_FULL_V5_0_VS_BASE.md
[intact-jepa-demo-ablation]: https://github.com/AlexWUrobot/intact-jepa-demo/blob/6fcb330b27279377b60c0bef47257138e724dfbe/docs/ablation.md
[intact-jepa-demo-search]: https://github.com/AlexWUrobot/intact-jepa-demo/blob/6fcb330b27279377b60c0bef47257138e724dfbe/docs/search.md
[jepa-ttt-followup]: https://github.com/panin1990/jepa-ttt-slow-features/blob/b65fdba14d5ec5b3daf94aa670b71bc40d74fbb4/followup/README.md
[jepa-ttt-followup-csv]: https://github.com/panin1990/jepa-ttt-slow-features/blob/b65fdba14d5ec5b3daf94aa670b71bc40d74fbb4/followup/results.csv
[ac-intact]: https://github.com/johnlowe0807/AC-INTACT
[ac-intact-stars]: https://img.shields.io/github/stars/johnlowe0807/AC-INTACT.svg?style=social
[ac-intact-readme]: https://github.com/johnlowe0807/AC-INTACT/blob/bed001eb1a80eb588c01adfa698826d52d5e8427/README.md
[ac-intact-eval]: https://github.com/johnlowe0807/AC-INTACT/blob/bed001eb1a80eb588c01adfa698826d52d5e8427/eval/perturb.py
[intact-zero-hl]: https://github.com/copula-lab/intact-zero-hl
[intact-zero-hl-stars]: https://img.shields.io/github/stars/copula-lab/intact-zero-hl.svg?style=social
[intact-zero-hl-readme]: https://github.com/copula-lab/intact-zero-hl/blob/6163712ea9c57bcf71b48c3b0063f58a51e15a58/README.md
[intact-zero-hl-plan]: https://github.com/copula-lab/intact-zero-hl/blob/6163712ea9c57bcf71b48c3b0063f58a51e15a58/eval/plan.json
[intact-zero-hl-results]: https://github.com/copula-lab/intact-zero-hl/blob/6163712ea9c57bcf71b48c3b0063f58a51e15a58/eval/summary.json
[intact-zero-hl-policy]: https://github.com/copula-lab/intact-zero-hl/blob/6163712ea9c57bcf71b48c3b0063f58a51e15a58/sim/policy.py
[intact-zero-5kb]: https://github.com/ZhiyaoWen999/intact-zero-5kb
[intact-zero-5kb-stars]: https://img.shields.io/github/stars/ZhiyaoWen999/intact-zero-5kb.svg?style=social
[intact-zero-5kb-readme]: https://github.com/ZhiyaoWen999/intact-zero-5kb/blob/0df5431e7e44b763e40d9a66d12c296a73e6da48/README.md
[intact-zero-5kb-trials]: https://github.com/ZhiyaoWen999/intact-zero-5kb/blob/0df5431e7e44b763e40d9a66d12c296a73e6da48/results/trials.csv
[intact-zero-5kb-arms]: https://github.com/ZhiyaoWen999/intact-zero-5kb/blob/0df5431e7e44b763e40d9a66d12c296a73e6da48/results/arms/summary.csv
[intact-zero-5kb-image]: https://raw.githubusercontent.com/ZhiyaoWen999/intact-zero-5kb/0df5431e7e44b763e40d9a66d12c296a73e6da48/preview.jpg
[myjepa]: https://github.com/HaochenZhao/myjepa
[myjepa-stars]: https://img.shields.io/github/stars/HaochenZhao/myjepa.svg?style=social
[myjepa-readme]: https://github.com/HaochenZhao/myjepa/blob/e95d4ab2b841a7b1eec80c48d42be0c1657407fc/README_CN.md
[myjepa-results]: https://github.com/HaochenZhao/myjepa/blob/e95d4ab2b841a7b1eec80c48d42be0c1657407fc/reports/rgb/rgb-test-1798549088498491896/summary.json
[five-demos-mujoco]: https://github.com/YasinOlin/five-demos-mujoco
[five-demos-mujoco-stars]: https://img.shields.io/github/stars/YasinOlin/five-demos-mujoco.svg?style=social
[five-demos-mujoco-readme]: https://github.com/YasinOlin/five-demos-mujoco/blob/443f7e3352bf3539ed4e2a0c7ee99a70fee92655/README.md
[five-demos-mujoco-paired]: https://github.com/YasinOlin/five-demos-mujoco/blob/443f7e3352bf3539ed4e2a0c7ee99a70fee92655/results/ablation.json
[five-demos-mujoco-stress]: https://github.com/YasinOlin/five-demos-mujoco/blob/443f7e3352bf3539ed4e2a0c7ee99a70fee92655/results/stress.json
[5kb-robot]: https://github.com/ziangit/5kb-robot
[5kb-robot-stars]: https://img.shields.io/github/stars/ziangit/5kb-robot.svg?style=social
[5kb-robot-readme]: https://github.com/ziangit/5kb-robot/blob/399c40902f9535fe8506730e3f0efdbcb32bf3bb/README.md
[5kb-robot-holdout]: https://github.com/ziangit/5kb-robot/blob/399c40902f9535fe8506730e3f0efdbcb32bf3bb/targets/results/holdout.txt
[5kb-robot-swap]: https://github.com/ziangit/5kb-robot/blob/399c40902f9535fe8506730e3f0efdbcb32bf3bb/targets/results/swap.csv
[heuristic-piper]: https://github.com/hrm-666/heuristic-piper
[heuristic-piper-stars]: https://img.shields.io/github/stars/hrm-666/heuristic-piper.svg?style=social
[heuristic-piper-readme]: https://github.com/hrm-666/heuristic-piper/blob/caa3709d4880ed2083079cb6f7c870692df674a1/README.md
[heuristic-piper-policy]: https://github.com/hrm-666/heuristic-piper/blob/caa3709d4880ed2083079cb6f7c870692df674a1/policy.py
[heuristic-piper-eval]: https://github.com/hrm-666/heuristic-piper/blob/caa3709d4880ed2083079cb6f7c870692df674a1/piper/__main__.py
[heuristic-piper-image]: https://raw.githubusercontent.com/hrm-666/heuristic-piper/caa3709d4880ed2083079cb6f7c870692df674a1/assets/demos/tracking.webp
[solved-jepa-4plus1-hl]: https://github.com/PzMNo1/solved-jepa-4plus1-hl
[solved-jepa-4plus1-hl-stars]: https://img.shields.io/github/stars/PzMNo1/solved-jepa-4plus1-hl.svg?style=social
[solved-jepa-4plus1-hl-readme]: https://github.com/PzMNo1/solved-jepa-4plus1-hl/blob/05ab4da09a08398c56939d2662f2c32492dc7fe2/README.md
[solved-jepa-4plus1-hl-report]: https://github.com/PzMNo1/solved-jepa-4plus1-hl/blob/05ab4da09a08398c56939d2662f2c32492dc7fe2/RESULTS.md
[solved-jepa-4plus1-hl-trials]: https://github.com/PzMNo1/solved-jepa-4plus1-hl/blob/05ab4da09a08398c56939d2662f2c32492dc7fe2/results/words/THANK.json
[heuristic-learning-practice]: https://github.com/yokipan77-gif/heuristic-learning-practice
[heuristic-learning-practice-stars]: https://img.shields.io/github/stars/yokipan77-gif/heuristic-learning-practice.svg?style=social
[heuristic-learning-practice-readme]: https://github.com/yokipan77-gif/heuristic-learning-practice/blob/3be9daad88860f23cbe2cc01988bafdc5882e1ae/README.md
[heuristic-learning-practice-policy]: https://github.com/yokipan77-gif/heuristic-learning-practice/blob/3be9daad88860f23cbe2cc01988bafdc5882e1ae/slices/push.py
[five-on-cpu]: https://github.com/gaoypeng/gaoypeng.github.io
[five-on-cpu-stars]: https://img.shields.io/github/stars/gaoypeng/gaoypeng.github.io.svg?style=social
[five-on-cpu-directory]: https://github.com/gaoypeng/gaoypeng.github.io/tree/4ee6d1f71594b4ecb7c70d24855195ea0638d203/code-solve-jepa
[five-on-cpu-readme]: https://github.com/gaoypeng/gaoypeng.github.io/blob/4ee6d1f71594b4ecb7c70d24855195ea0638d203/code-solve-jepa/README.md
[five-on-cpu-trials]: https://github.com/gaoypeng/gaoypeng.github.io/blob/4ee6d1f71594b4ecb7c70d24855195ea0638d203/code-solve-jepa/results/test.csv
[five-on-cpu-same-color]: https://github.com/gaoypeng/gaoypeng.github.io/blob/4ee6d1f71594b4ecb7c70d24855195ea0638d203/code-solve-jepa/results/same-color.csv
[jepa-101]: https://github.com/divine-benevolence/jepa
[jepa-101-stars]: https://img.shields.io/github/stars/divine-benevolence/jepa.svg?style=social
[jepa-101-site]: https://divine-benevolence.github.io/jepa/
[jepa-101-claim]: https://github.com/divine-benevolence/jepa/blob/31a20f03bcbfa7510e8054dc2836bdc91d271c3d/13_solved.md
