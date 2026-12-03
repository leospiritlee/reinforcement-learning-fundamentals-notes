# 第1章 强化学习到底在学什么

**一句话**：`reward` 不是标签，`state` 与 `action` 也不是输入与输出；强化学习学的是「在什么状态下该选什么动作，才能让长期 `discounted return` 最大」。

**为什么需要它**：监督学习给你「输入到正确答案」的映射，只要把 `policy` 拟合到标签上就行。强化学习没有这份标签：智能体在 `state` 下试一个 `action`，环境过一段时间才回一个 `reward`，而且这个 `reward` 还取决于之后的状态。于是「哪一个动作对」要等整条 `trajectory` 走完才知道，中间没有老师随时纠正。把监督学习的直觉搬过来，最常见的错误是拿即时 `reward` 当动作好坏的标签，结果把短期得分高、长期后果差的动作学进去。本地入门书把这件事写成「智能体与环境反复交互」的闭环，并把问题形式化为 `MDP`。

**核心结构**：一次交互是 `state` 到 `action`，再到 `reward` 与下一 `state` 的循环。智能体用 `transition` 改进 `policy`，目标是最大化 `discounted return` 的期望。和监督微调不同，这里的数据由当前 `policy` 自己采集，因此「看到的数据」与「真正关心的数据」是耦合的。综合报告口径：主流教材按学习对象把算法分成基于价值、基于策略与 `actor-critic` 三类，再叠加「是否显式写环境模型」与「数据怎么用」两个正交维度。

**关键设计**：三条主线是估计「某状态或状态动作有多好」的 `value function`，直接改进 `policy` 的 `policy gradient`，以及两者结合降方差的 `actor-critic`。两个正交维度是无模型的 `model-free` 与显式的 `model-based`，以及 `on-policy` 与 `off-policy`。一个具体算法总落在三个维度的交叉点上，比如 `SAC` 同时是 `actor-critic`、`model-free` 与 `off-policy`。

**拆解**：
### 1. 没有标签，只有延迟的反馈
`reward` 是环境对「这一步做得怎样」的间接评价，不是对动作的对错标注。同一个 `action` 在不同 `state` 下后果可能完全相反，所以不能把 `reward` 当监督标签。本地入门书强调「面对局面采取方案，收益明确但下一步状态是概率的」，这正是标签范式失效的地方。

### 2. 数据是自己采出来的
`on-policy` 方法只能用当前 `policy` 产生的数据，数据分布随策略更新而移动；这和固定数据集的监督训练根本不同，也是 `exploration` 与 `sample efficiency` 问题的根源。你不是在拟合一个静态分布，而是在一边改变分布一边学习它。

### 3. 目标看长期不看一步
`discounted return` 用 `discount factor` 把未来奖励折算到现在。一步 `reward` 高不代表长期回报高，优化对象必须是累计折扣和。这一步决定了后面所有 `Bellman equation` 与 `value function` 的写法。

### 4. 三条主线与两个维度
基于价值、基于策略、`actor-critic` 是学习对象的三分；`model-free` 与 `model-based`、`on-policy` 与 `off-policy` 是两个正交维度。看懂一个算法，先把它放进这个坐标系，再谈细节。

**今天怎么做**：拿一个你熟悉的控制或推荐场景，先写下三件事：`state` 里放什么、`action` 有哪几种、`reward` 怎么定义。如果 `reward` 写不出来，问题大概率不是缺算法，而是任务还没被定义成一个 `MDP`。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `reward` 越大越好、把它当训练标签。它只是反馈信号，优化对象是长期 `discounted return`，不是一步得分的动作。

**记住这一句**：强化学习没有标签，只有延迟奖励；学的是长期回报下的 `policy`，不是一步得分的动作。

</div>
