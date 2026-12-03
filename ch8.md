# 第8章 Actor-Critic

**一句话**：`actor-critic` 让 `actor` 输出动作、`critic` 用 `value function` 评估，`advantage function` 把状态好坏从动作好坏里剥离，`GAE` 在偏差与方差之间连续调节。

**为什么需要它**：`REINFORCE` 的方差太大，根源是它用整条轨迹的回报做权重，却不知道「这个状态本来就好」。如果有一个 `critic` 估计 `state-value function`，就能把「状态本身好」从「动作相对好」里扣掉，只留下真正该归因给动作的部分。`actor-critic` 正是这个组合：`actor` 负责决策，`critic` 负责评估，给 `actor` 提供低方差的更新信号。

**核心结构**：`actor` 输出动作或动作分布，`critic` 估计当前状态或 `state-action pair` 的价值。`advantage function` 在数值上等于 `action value` 减 `state value`，衡量「在这个状态选这个动作，比按当前 `policy` 的平均行为好多少」。`generalized advantage estimation`（`GAE`）用多步 `TD error` 的加权和估计优势，引入一个衰减参数在单步 `TD` 与 `Monte Carlo` 回报之间插值。`A3C` 用多个 `asynchronous` 工作者并行采集与更新，`A2C` 是其同步版本。

**关键设计**：`advantage` 用基线相减的方式把状态好坏剥离出去，显著降低策略梯度的 `variance`。综合报告口径：`GAE` 的价值在于用同一个参数连续调节偏差与方差——参数接近零时偏向低方差高偏差，接近一时偏向低偏差高方差，它是现代 `actor-critic` 的事实组件。`A3C` 用并行性打散样本相关性，提升采样速度，不必依赖 `replay buffer`。

**拆解**：
### 1. actor 与 critic 的分工
`actor` 决定「做什么」，`critic` 决定「刚才那一步有多好」。两者分工让策略更新不再只靠整条轨迹的粗糙回报，而是靠 `critic` 提供的逐状态评估信号。

### 2. 优势函数剥离什么
`advantage function` 用 `action value` 减 `state value`，把「状态本身好」扣掉，只留下动作相对平均行为的好。这样归因更准，梯度 `variance` 更低。

### 3. GAE 调节偏差方差
`GAE` 对多步 `TD error` 做加权求和，一个参数就能从单步 `TD` 连续滑到 `Monte Carlo` 回报。它让实践者能在偏差与方差之间选点，而不必在两种方法间二选一。

### 4. A3C 用并行打散相关性
`A3C` 让多个工作者 `asynchronous` 地与环境交互并更新，用并行性让样本去相关，取代 `experience replay` 的角色。`A2C` 保留并行的采集但把更新同步化，实现更简单。

**今天怎么做**：在 `MuJoCo` 或同类连续控制任务上跑带 `GAE` 的 `actor-critic`，把 `GAE` 的衰减参数从接近零扫到接近一，记录回报曲线与梯度波动，找到你的任务上偏差方差的合适平衡点。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `critic` 就是「另一个 `policy`」。它输出的是价值估计，用来给 `actor` 打分，不直接决定动作；两者更新目标不同。

**记住这一句**：`actor` 决策、`critic` 评估；`advantage function` 扣掉状态好坏，`GAE` 用一个旋钮在偏差与方差之间滑动。

</div>
