## Agent

**[report](https://github.com/yimingjiang216-alt/report)**：每天早上 8:30 自动发到飞书和邮箱的科技新闻简报。从 60 多个来源抓新闻，让大模型挑 5 条，去掉重复的再发。到现在改了 105 次，大部分是线上出了问题再回头修：同一件事换个说法被当成两条、模型输出格式偶尔坏掉整期发不出去、GitHub 自带的定时任务老是晚点。

**[palantir-daily-brief](https://github.com/yimingjiang216-alt/palantir-daily-brief)**：每天定时抓取 Palantir 官方文档、GitHub 专题、YouTube 字幕等 8 类渠道，挑出 2 到 5 篇拉取全文：一边往飞书群发三句话卡片（痛点、做法、亮点与边界），一边把原文里真实存在的官方软件组件拆出来写进飞书多维表格，再按标记生成 PRD 初稿。

**[mini-codex](https://github.com/yimingjiang216-alt/mini-codex)**：OpenAI Codex CLI 的小版本，代码是 AI 协作写的，我负责对着源码核对它该有的行为（附带的 9 篇 `codex-rs` 源码阅读笔记在 `docs/source-notes/`）。用 Codex 官方 25 个 `apply_patch` 测试场景逐个跑过，全部通过。自建了 7 个带 bug 的小仓库来比较两种改文件的方式，结果是都能修好，但文件长到三四百行时，整文件重写输出的字数是打补丁的 30 到 40 倍，小文件只差两倍多。没做沙箱、权限审批、MCP 和上下文压缩。

## 具身智能

**[embodied-kb](https://github.com/yimingjiang216-alt/embodied-kb)**（[在线页面](https://yimingjiang216-alt.github.io/embodied-kb/) · [Archify 论文谱系全景图](https://yimingjiang216-alt.github.io/embodied-kb/panorama.html)）：具身智能学习路线笔记，36 篇（VLA、世界模型、全身控制），外加一张按「预测什么空间、结果给谁用」划分的谱系总图。按二级标题切块并加权标题词频做了个 BM25 检索和 MCP 接口，方便直接查。

**[vla-action-lab](https://github.com/yimingjiang216-alt/vla-action-lab)**（[Archify 页面](https://yimingjiang216-alt.github.io/vla-action-lab/)）：把原本分散的动作分词实验和 LIBERO 仿真合在了一起。上半部分在真实 TUM 位姿和 7 维操作轨迹上对比了均匀分档、残差量化（RVQ）、频域余弦分词（FAST-DCT）和流匹配加残差精炼：同一精度下 RVQ 比逐维分档省一个数量级的 token；但扩到带二值夹爪阶跃的 7 维动作时，直接在频域截断会在夹爪闭合处产生明显的吉布斯振铃（0.386），把夹爪通道单独拎出来编才消除。下半部分是在 Kaggle 免费 T4 上用开源的 π0.5 跑通 LIBERO 三个套件的第 0 号任务，记录了状态补零到 32 维和分位数反归一化的排障过程。

**[supermimic-g1-sim](https://github.com/yimingjiang216-alt/supermimic-g1-sim)**（[Archify 页面](https://yimingjiang216-alt.github.io/supermimic-g1-sim/)）：复现 CoRL 2026 的 SuperMimic，在 200Hz MuJoCo 里训练 29 自由度 Unitree G1 跟踪 LAFAN1 动捕动作。不用 PPO，而是训一个小世界模型（加了朝向归零和解析正运动学辅助头），顺着 8 步展开直接反传一阶梯度。在单张免费 T4 上跑了 900 轮（约 14.5 分钟），走、跑、跳、跳舞、踢腿、跌倒起身 6 个动作全部没摔（归一化回报 0.7982，刚体位置误差 5.44 cm）。

## 视觉几何

**[rgbd-slam](https://github.com/yimingjiang216-alt/rgbd-slam)**：不用 g2o、Ceres 这些现成的优化库，自己写 RGB-D 里程计、局部光束法平差、回环检测和位姿图优化，在 TUM 数据集上测。回环一开始没帮上忙：在 `fr1/xyz` 上加了回环，轨迹误差从 4.5 cm 涨到 19.8 cm。查下来是这个序列里相机基本在原地转，回环两端只隔十几厘米，算出来的旋转不准。后来加了一道基线门控，把基线太短的回环整条拒掉：`xyz` 上回环全被拒，误差回到和不加回环一样；换到有真实重访的 `fr1/room` 序列，误差降了 10.4%。

**[mcp-3dgs](https://github.com/yimingjiang216-alt/mcp-3dgs)**（[Archify 页面](https://yimingjiang216-alt.github.io/mcp-3dgs/)）：在 TUM `fr1/desk` 真实室内 RGB-D 序列上建三维语义高斯场景，包成 MCP 工具给大模型调（查物体三维坐标、合成候选视角、算避障路径）。修复了序列开头 0.58 秒深度流滞后造成的 30 厘米鬼影；做避障时发现只拿高斯中心点建图会漏掉大扁平高斯块的体积，改成按 3σ 椭球协方差膨胀构建距离场后，最小安全距离从 0.08 米提到 0.18 米。
