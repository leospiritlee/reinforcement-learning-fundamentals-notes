# 第4章 蒙特卡洛与时间差分

**一句话**：`Monte Carlo` 用整条 `episode` 的实际回报更新，`temporal difference` 用一步 `bootstrapping` 目标在线更新，两者是偏差与方差的两端。

**为什么需要它**：模型拿掉之后，怎么估计 `value function`？最朴素的答案是「跑完整条轨迹，把实际回报当目标」，这就是 `Monte Carlo`。它无偏但要等 `episode` 结束，方差还高。另一个答案是「走一步就用下一步的估计值更新」，这就是 `temporal difference`，它能在每一步在线学习，却因为用了估计而引入偏差。理解这两端的取舍，后面所有算法都能定位。

**核心结构**：`Monte Carlo` 对每条完整 `trajectory` 计算 `discounted return`，用它更新访问过的 `state-action pair`，因为目标来自真实采样所以无偏。`TD` 用「当前 `reward` 加折扣乘下一状态估计值」做目标，一步就更新，靠 `bootstrapping` 提高效率但引入偏差。`TD error` 是预测值与自举目标之差，既是更新量，也是后续 `prioritized experience replay` 与多种探索机制的信号来源。`eligibility traces` 在两者之间插值。

**关键设计**：`n-step` 回报把「等到底」与「只等一步」连成一条谱，步数越长越接近 `Monte Carlo`，越短越接近单步 `TD`。综合报告口径：偏差方差折中是这一族方法的主轴——`Monte Carlo` 高方差零偏差，`TD` 低方差有偏差，中间形态用 `eligibility traces` 或 `n-step` 调节。`temporal-difference` 的名字就来自它用后继估计修正当前预测的方式。

**拆解**：
### 1. 采样回报为什么要等轨迹结束
`Monte Carlo` 的目标是整条 `episode` 的实际 `discounted return`，不拿到终局就算不出目标。这让它天然适合分幕任务，却无法在连续长任务里及时更新，也带来了高方差。

### 2. 自举带来什么
`bootstrapping` 用下一状态的估计值构造目标，因此不必等轨迹结束，每一步都能更新。代价是目标本身带着误差，误差会随更新传播，这是 `TD` 偏差的来源。

### 3. TD 误差是更新量也是信号
`TD error` 衡量「预测与自举目标差多少」，直接决定参数往哪挪、挪多少。它还能衡量一个 `transition` 有多「出乎意料」，被优先经验回放拿去分配采样概率。

### 4. 偏差方差的两端与中间
`Monte Carlo` 在方差端，`temporal difference` 在偏差端，`eligibility traces` 与 `n-step` 提供中间的连续调节。选哪一点，取决于任务能不能等、以及估计有多不稳。

**今天怎么做**：在同一个小环境上分别实现 `Monte Carlo` 与一步 `TD`，记录两者收敛到的价值曲线和震荡幅度。你会看到前者无偏却抖，后者平稳却偏，这就是后面所有折中设计的出发点。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `bootstrapping` 是「作弊」。它是用已有估计构造目标的合法手段，只是把偏差换成了在线更新与更低方差，不是凭空捏造奖励。

**记住这一句**：`Monte Carlo` 等轨迹拿无偏回报，`temporal difference` 用 `bootstrapping` 在线更新；`TD error` 是连接两者的那根线。

</div>
