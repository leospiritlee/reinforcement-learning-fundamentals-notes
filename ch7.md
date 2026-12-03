# 第7章 策略梯度

**一句话**：`policy gradient` 直接对 `policy` 参数做 `gradient ascent`，用 `REINFORCE` 的轨迹回报给动作对数概率加权，`baseline` 降 `variance` 却不引入偏差。

**为什么需要它**：价值路线要先学 `action value` 再导出 `policy`，连续或高维动作空间里「对所有动作取最大」这一步很难做。策略路线绕开它：直接把 `policy` 参数化，对期望回报求梯度再往好的方向走。代价是梯度估计的 `variance` 很大，而且 `REINFORCE` 得等整条轨迹结束才能更新。理解它的方差从哪来，才理解后面为什么要加 `baseline`。

**核心结构**：似然比技巧把「对期望回报求梯度」改写成「对动作对数概率求梯度，再乘以回报权重」，这就是 `policy gradient theorem` 的写法。`REINFORCE` 是最基础的蒙特卡洛策略梯度：用整条 `episode` 的实际 `discounted return` 给每个动作的对数概率加权。`vanilla policy gradient`（也叫 `VPG`）是它的标准实现。本地入门书把策略梯度放在「基于直接策略搜索」的一篇，并配了 Softmax 策略与损失函数的推导。

**关键设计**：加入 `baseline` 是降 `variance` 的标准做法，因为它与动作无关，减去它不改变梯度期望，所以不引入偏差。把 `state-value function` 当 `baseline`，就把「这个状态本身好不好」从「这个动作相对好不好」里剥离出来，自然引出 `advantage function`，也就是下一章的 `actor-critic`。综合报告口径：策略梯度的核心困难是方差而非偏差。

**拆解**：
### 1. 为什么不学价值而直接学策略
价值路线在连续动作上要对动作空间取最大或积分，代价高。`policy gradient` 直接参数化策略，采样动作就能更新，天然适配连续与高维动作空间。

### 2. 似然比与 REINFORCE
似然比技巧把不可微的「采样」变成可微的对数概率梯度。`REINFORCE` 用轨迹的实际回报做权重：回报高的动作对数概率被推高，回报低的被压低，形式简单但必须等轨迹结束。

### 3. 基线为什么无偏
`baseline` 只要不依赖动作，减去它就不改变梯度期望，因此降 `variance` 不引入偏差。常用的 `baseline` 是 `state-value function`，它把状态本身的价值从动作优势里扣掉。

### 4. 方差是主要困难
`REINFORCE` 的回报权重波动大，不同 `trajectory` 给出的梯度方向可能相矛盾。`gradient ascent` 本身简单，难的是把梯度估计稳住——这正是 `baseline`、`advantage` 与后续 `actor-critic` 要解决的问题。

**今天怎么做**：实现 `REINFORCE`，分别用「原始回报」和「回报减 `baseline`」两种方式训练，记录梯度范数的波动。你会看到后者曲线更稳，这就是方差被压下去的直接证据。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `policy gradient` 不需要 `value function`。基础版确实不用，但一旦加 `baseline` 降方差，就会重新引入一个 `state-value function` 估计器。

**记住这一句**：`policy gradient` 直接对期望回报做 `gradient ascent`；`REINFORCE` 用回报加权，`baseline` 降 `variance` 而不引入偏差。

</div>
