# 第2章 马尔可夫决策过程

**一句话**：`Markov decision process` 用 `state`、`action`、`reward function` 与 `discount factor` 把序贯决策写成可解的数学对象。

**为什么需要它**：现实决策里后果延迟、状态不确定。不写清「什么信息算进 `state`」「转移概率怎么给」「未来奖励怎么折现」，就无从谈最优。`Markov property` 把历史压缩成当前状态，是后面所有递归更新成立的前提。本地入门书从最优控制的视角切入，把 `MDP` 列为强化学习最基础的数学模型，再逐步放松它的限制。

**核心结构**：一个 `MDP` 由 `state space`、`action space`、状态转移、`reward function` 与 `discount factor` 构成。`policy` 是从状态到动作的映射，可以是确定性的也可以是随机性的。目标是最大化 `discounted return` 的期望。`optimal policy` 是让这个期望最大的策略，奖励确定时常存在确定性最优策略。Wikipedia 词条把四元组写得很直白：状态集、动作集、转移概率与即时奖励，再加上策略函数。

**关键设计**：`discount factor` 接近一意味着更看重长期回报，但方差与估计难度一起上升；接近零则只看眼前。`state space` 与 `action space` 都可以离散或连续，离散时转移是概率表，连续时是密度。`Bellman equation` 把长期回报写成「即时奖励加折扣后的下一状态价值期望」，这是整套值函数方法的代数核心。

**拆解**：
### 1. 马尔可夫性质压缩历史
`Markov property` 指下一状态只依赖当前 `state` 与 `action`，与更早的历史无关。这个假设让 `value function` 可以被递归定义；若状态信息不全，就得把缺失的历史补进状态，否则递归不成立。

### 2. 四元组与目标函数
`state space`、`action space`、转移概率与 `reward function` 构成 `MDP` 的骨架，`discount factor` 定义未来奖励的现值。目标是对 `trajectory` 上的奖励求折扣和再取期望，这决定了后面优化的方向。

### 3. 值函数与贝尔曼方程
`state-value function` 估计从某状态出发的长期回报，`action-value function` 估计从某状态动作对出发的回报。`Bellman equation` 把它们写成一步奖励加剩余价值的递归，让动态规划与自举更新都有了落点。

### 4. 折扣因子的双重作用
`discount factor` 既是现值折算系数，也是「多看重远期」的旋钮。它影响 `optimal policy` 的偏好，也影响 `variance`：折扣越接近一，`discounted return` 的波动越大，估计越难。

**今天怎么做**：把你的任务写成四元组清单：状态有哪些、动作有哪些、转移是否已知、奖励返回什么；再给 `discount factor` 取一个初值，检查它是否短视到忽略关键长期后果。写不全就说明问题还没建模完。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `MDP` 要求转移确定。它恰恰允许随机转移，`Markov property` 约束的是「依赖谁」，不是「结果是否唯一」。

**记住这一句**：`MDP` 把决策写成状态、动作、转移、奖励与折扣；`Markov property` 让历史可压缩，`Bellman equation` 让回报可递归。

</div>
