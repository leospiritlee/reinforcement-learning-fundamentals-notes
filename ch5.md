# 第5章 Q-learning 与表格方法

**一句话**：`Q-learning` 用「下一状态最大 `action value`」做目标，是 `off-policy` 的表格方法；`epsilon-greedy` 在 `exploration` 与 `exploitation` 之间摆动。

**为什么需要它**：把 `temporal difference` 的思想用到动作价值上，就得到表格型控制方法。`Q-learning` 更新 `state-action pair` 的价值，目标里对下一状态的所有动作取最大值，因此更新规则不依赖当前 `policy` 实际选了哪个动作——这叫 `off-policy`。它让历史数据可以被复用，是无模型异策略学习的理论起点。本地入门书把 `Q-learning` 与 `SARSA` 都放在「基于值函数」的篇章里，并配了编程实例。

**核心结构**：`Q-learning` 的更新把 `state-action pair` 的价值推向「即时 `reward` 加折扣乘下一状态最大动作价值」；`SARSA` 则用实际采样到的下一步动作，属于 `on-policy`。两者都是表格方法，价值存在一张表里，每个状态动作对一格。`multi-armed bandit` 是剥离了状态转移的最简探索问题，`regret` 衡量因为探索而少拿的累计奖励。

**关键设计**：`off-policy` 的关键收益是数据复用——任何 `transition` 都能拿来更新，不必它来自当前策略，这正是后面 `experience replay` 能成立的前提。`epsilon-greedy` 以小概率随机选动作、以大概率选 `greedy` 动作，用最简单的机制保证 `exploration`。综合报告口径：探索质量直接决定 `sample efficiency`，同策略方法探索不足会反复采集相似数据。

**拆解**：
### 1. 为什么最大化目标使它异策略
`Q-learning` 的目标取下一状态的最大 `action value`，不管当前策略实际会不会选那个动作。因此更新与行为策略解耦，`policy` 可以是探索性的，而价值估计收敛到 `optimal policy`。

### 2. SARSA 与 Q-learning 的差别
`SARSA` 的目标用实际采到的下一动作，遵循「边做边评」；`Q-learning` 用最大值，遵循「按最优评」。前者更保守，后者更激进，差别在悬崖一类任务上会被放大。

### 3. 探索与利用的代价
`exploration` 是尝试不确定动作换信息，`exploitation` 是执行当前最优动作拿回报。`epsilon-greedy` 用固定概率平衡二者，但这个概率定得不好，要么探索不够学不到，要么利用不够白花钱。

### 4. 悬崖问题暴露的差异
在悬崖任务里，`Q-learning` 会学到贴着悬崖走的最优路径，因为它的目标是最大值；`SARSA` 会因实际采样到掉落动作而绕远。这个差异说明「用什么目标」直接决定学到的是哪条 `policy`。

**今天怎么做**：实现表格 `Q-learning` 与 `SARSA`，在悬崖格世界里各跑一遍，画出两条路径。再调 `epsilon-greedy` 的概率，观察 `regret` 怎么变。动手做一遍比背结论更能记住异策略的含义。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `off-policy` 意味着「随便用什么数据都行」。它要求目标与行为策略解耦，但数据仍要覆盖足以评估的动作，否则价值估计会偏。

**记住这一句**：`Q-learning` 按最大值更新所以是 `off-policy`，`SARSA` 按实际动作更新；`epsilon-greedy` 决定你为 `exploration` 付多少代价。

</div>
