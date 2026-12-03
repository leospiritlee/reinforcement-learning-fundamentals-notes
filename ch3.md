# 第3章 动态规划与策略迭代

**一句话**：`dynamic programming` 在模型已知时用 `Bellman equation` 做全宽备份，`policy evaluation` 与 `policy iteration` 交替进行直到 `convergence`。

**为什么需要它**：如果环境的转移概率与 `reward function` 都已知，就不必靠试错采样，可以直接对 `Bellman equation` 做系统性求解。这是理解强化学习机制的入门阶梯：先把「全知」情形下的解法搞清楚，再逐步把模型拿掉，看哪些部分必须换成采样。本地入门书用一整章讲基于模型的 `dynamic programming`，还专门补了压缩映射来证明 `policy evaluation` 的收敛性。

**核心结构**：两条解法。`value iteration` 直接对最优值做反复备份，把 `Bellman equation` 当更新算子迭代到 `convergence`；`policy iteration` 分两步循环，先对当前 `policy` 做 `policy evaluation` 算出它的 `value function`，再按贪心做策略改善，直到策略不再变。`bootstrapping` 指用下一状态的估计值更新当前估计——这两条解法都靠它。

**关键设计**：模型已知是硬前提，全宽备份要把所有后续状态与动作都枚举一遍，代价随 `state space` 与 `action space` 爆炸。`policy iteration` 的收敛可由压缩映射保证；`value iteration` 则是它的特例。综合报告口径：当模型未知时，把 `Bellman equation` 里的期望换成采样估计，就得到 `temporal difference`，这是从动态规划走向无模型方法的桥。

**拆解**：
### 1. 模型已知是硬前提
`dynamic programming` 需要完整的转移概率与奖励期望，才能做全宽备份。没有模型时这一步无法执行，只能靠 `rollout` 采样去近似，这正是后续方法要补的缺口。

### 2. 策略评估与策略改善
`policy evaluation` 回答「当前策略有多好」，用递归把每个状态的 `value function` 算准；策略改善回答「能不能更好」，在每个状态换成看起来最优的动作。两者交替就是 `policy iteration`。

### 3. 值迭代与策略迭代的差别
`value iteration` 把评估与改善压进一次备份，直接逼近最优值；`policy iteration` 把两步分开，每步做到较充分再走下一步。两者在表格情形下都收敛到 `optimal policy`，差别在每轮的计算量与收敛速度。

### 4. 收敛从哪里来
压缩映射保证 `policy evaluation` 的迭代会收敛到唯一不动点，`discount factor` 小于一时这个性质成立。本地入门书把这部分作为数学基础单独讲解，说明收敛不是经验现象而是可证明的结论。

**今天怎么做**：在一个小格子世界里手写一个 `value iteration`：列出所有 `state-action pair`，按 `Bellman equation` 反复更新，观察多少轮后策略不再变化。再人为去掉模型，看看全宽备份哪里算不下去，你就明白采样方法要解决什么。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `dynamic programming` 就是「把策略跑几遍学出来」。它是精确求解已知模型，不产生新数据，与后来靠采样的 `model-free` 方法是两回事。

**记住这一句**：模型已知时，`dynamic programming` 用 `policy evaluation` 加策略改善精确求解；拿掉模型，就把期望换成采样。

</div>
