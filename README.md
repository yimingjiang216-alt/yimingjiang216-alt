# 蒋一鸣 (Yiming Jiang) — 具身智能 · 三维视觉几何 · Agent 工程闭环

这里整理了我围绕 **「具身智能三层认知架构（大脑空间规划 → 运动皮层 VLA → 小脑全身控制）」** 与 **「自动化 Agent 情报/产品拆解工作流」** 构建的 8 个核心仓库。所有项目均附带可复现实验脚本、提交在案的原始评测 JSON 与局限性复盘；核心具身项目均通过开源工具 **[Archify](https://github.com/tt-a1i/archify)** 构建了公开的在线交互式架构与实验拆解网页。

---

## 一、 具身智能与三维空间智能（附 Archify 在线交互网站）

| 项目仓库 | 在线交互图解 (Archify) | 核心工作与真实实验结论 |
| :--- | :--- | :--- |
| **[`embodied-kb`](https://github.com/yimingjiang216-alt/embodied-kb)**<br>具身智能全栈知识图谱与 MCP 检索 | [**谱系检索站 ↗**](https://yimingjiang216-alt.github.io/embodied-kb/)<br>[**Archify 一页图解 ↗**](https://yimingjiang216-alt.github.io/embodied-kb/archify.html)<br>[**交互架构全图 ↗**](https://yimingjiang216-alt.github.io/embodied-kb/architecture.html) | 按「三层认知架构 + 6 档世界模型光谱」精读拆解 **36 篇代表作**（含 π0/π0.5、Wall-OSS 1.0 Lite、ACT、Diffusion Policy、RDT-1B、GO-1、DP3、SuperMimic、BeyondMimic、X-Planner-9B、X2-Turn-4B 等）；通过二级标题切分与 `3:2:1` 标题词频加权构建 887 块 BM25 索引，在 30 题跨论文基准上将 `Recall@5` 从 `70.0%` 提升至 `86.7%`（核心架构题 `100%`），并封装为标准 `FastMCP` 服务。 |
| **[`supermimic-g1-sim`](https://github.com/yimingjiang216-alt/supermimic-g1-sim)**<br>Unitree G1 29-DoF 全身动捕跟踪 | [**Archify 一页图解 ↗**](https://yimingjiang216-alt.github.io/supermimic-g1-sim/)<br>[**交互架构全图 ↗**](https://yimingjiang216-alt.github.io/supermimic-g1-sim/architecture.html) | 复现 CoRL 2026 Oral *SuperMimic*：在 200Hz MuJoCo 接触仿真与单张免费 Kaggle Tesla T4 上，用**单一可微世界模型（朝向规范化 + 解析正运动学 FK 头）+ 想象轨迹一阶梯度反传（BPTT）**替代高方差无模型 PPO。900 次迭代（14.5 分钟）跑通步行、奔跑、街舞、跳跃、踢拳、倒地起身 6 类技能（**0/6 失败，归一化回报 0.7982，全身 14 刚体 3D 位置误差 5.44 cm**）。 |
| **[`vla-action-lab`](https://github.com/yimingjiang216-alt/vla-action-lab)**<br>VLA 动作表征对照与 π0.5 闭环操作 | [**Archify 一页图解 ↗**](https://yimingjiang216-alt.github.io/vla-action-lab/)<br>[**交互架构全图 ↗**](https://yimingjiang216-alt.github.io/vla-action-lab/architecture.html) | **上篇（离线表征基准）**：在真实 TUM 位姿与 7-DoF 操作轨迹（6D 连续位姿 + 二值夹爪阶跃）上对比 Uniform Bins、多级 RVQ、FAST-DCT 频域分词与 Flow Matching + 4 阶残差动作精炼，定量验证频域低通截断在二值夹爪上的 **吉布斯振铃（0.386 → 解耦后 0.000）** 以及四阶残差精炼对末端误差（`-14.9%`）与急动度（`-35.3%`）的压降。<br>**下篇（在线闭环仿真）**：在单卡 T4 上修复 LeRobot 0.6.1 的 8→32 维状态补零与分位数反归一化，用开源 **π0.5 (3.3B)** 跑通 LIBERO `spatial / object / goal` 三套件闭环操作。 |
| **[`mcp-3dgs`](https://github.com/yimingjiang216-alt/mcp-3dgs)**<br>基于 3DGS 的具身空间智能服务 | [**Archify 一页图解 ↗**](https://yimingjiang216-alt.github.io/mcp-3dgs/)<br>[**交互架构全图 ↗**](https://yimingjiang216-alt.github.io/mcp-3dgs/architecture.html) | 在真实室内 **TUM `fr1/desk`** RGB-D 场景上构建各向异性三维语义高斯场，封装为 `FastMCP` 空间工具（开放词汇 3D 定位、主动视角想象 `imagine_view`、3σ 椭球膨胀 ESDF 避障规划、反事实场景编辑）。排查修复起始 0.58s 深度流滞后导致的 30cm 鬼影点云（深度 RMSE ↓55.2%），避障安全裕度提升 `125%`（`0.08m → 0.18m`）。 |
| **[`rgbd-slam`](https://github.com/yimingjiang216-alt/rgbd-slam)**<br>从零手写 RGB-D 视觉 SLAM | [**实验报告与代码 ↗**](https://github.com/yimingjiang216-alt/rgbd-slam) | 不依赖 g2o/Ceres/GTSAM，从零实现 RGB-D 视觉里程计、局部光束法平差（Local BA）与 SE(3) 位姿图优化。定位出 `TUM fr1/xyz` 原地平移序列中短基线重访（中位数仅 `11.89 cm`）导致的回环旋转估计退化（ATE 从 `4.5 cm` 恶化至 `19.8 cm`），据此设计 `≥0.30 m` 几何基线门控：在 `fr1/xyz` 上拦截全部退化回环，在有真实重访的 `fr1/room` 上将全局轨迹误差降低 `10.4%`。 |

---

## 二、 实习实战与 Coding Agent 工程闭环

- **[`report`](https://github.com/yimingjiang216-alt/report)（科技前沿情报雷达 · 105+ 次线上提交迭代）**：
  覆盖大模型、AI 芯片、具身机器人、无人机、储能 5 大赛道 20+ 信源，每天早 8:30 自动投递飞书与邮箱。针对线上运行暴露的跨源同事件重复、模型位置偏置与幻觉问题，实现**事件级聚类归并**、**两轮正逆序交换 Borda 比较排序**以及 **`admit_event` 三层硬规则门控**（低分拦截、同源限流、跨赛道均衡），将原本每天 1–2 小时的手工筛讯压缩至 5 分钟审阅。
- **[`palantir-daily-brief`](https://github.com/yimingjiang216-alt/palantir-daily-brief)（Palantir 产品洞察与组件级拆解闭环）**：
  构建覆盖 Palantir 官方文档 21 个核心模块、GitHub 开源实现、YouTube 实操字幕等 8 路深度渠道的候选池（`pool.json`），通过 L1–L5 五层架构锁层与 12,000 字正文抓取，一端向飞书推送「痛点 / 做法 / 巧思与取舍」三段式日更卡片，另一端自动提取「后台怎么配 / 前台怎么用 / 系统怎么判」写入飞书多维表格组件台账，并支持基于组件台账自动生成 9 章节结构化 PRD 草案（`prd_drafter.py`）。
- **[`mini-codex`](https://github.com/yimingjiang216-alt/mini-codex)（OpenAI Codex CLI 极简复刻 + 9 篇 `codex-rs` 源码精读笔记）**：
  将对 `openai/codex` Rust 源码的 9 章逐段拆解笔记（[`docs/source-notes/`](https://github.com/yimingjiang216-alt/mini-codex/tree/main/docs/source-notes)）与 400 行 Python 最小实现合二为一。完整通过官方 25 个 `apply_patch` 边界测试场景，并在 7 个自建带 bug 的迷你仓库上定量证实：当文件增长到 350–460 行时，整文件重写（`write_file`）输出的字符数是补丁式编辑（`apply_patch`）的 **32 至 39 倍**。
