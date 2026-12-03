# 第6章 深度 Q 网络

**一句话**：`DQN` 把 `Q-learning` 接到卷积网络，用 `experience replay` 打散相关样本、用 `target network` 冻结自举目标，才让 `function approximation` 与自举结合稳定。

**为什么需要它**：表格装不下 `state space` 巨大的任务，`Atari` 的原始像素更不可能逐格存价值。用神经网络做 `function approximation` 是自然选择，但深度网络与 `bootstrapping` 直接结合会不稳定：目标随参数一起漂移，连续采样又高度相关。`DQN` 的两件套正是为这两件事而来，论文在 `Atari` 上展示了从像素直接学 `policy` 的可能。

**核心结构**：`replay buffer` 存历史 `transition`，训练时随机采样打散时间相关性，同时让每个样本被多次用于梯度更新。`target network` 是 `Q network` 的副本，参数冻结或慢更新，用来计算自举目标，避免「目标追着参数跑」。`Double DQN` 用在线网络选动作、目标网络评估动作，缓解 `overestimation`；`Dueling DQN` 把 `Q function` 拆成状态价值流与优势流；`prioritized experience replay` 按 `TD error` 大小分配采样概率；`Rainbow` 把这些相对独立的改进合并。

**关键设计**：`overestimation` 来自最大化操作对噪声的系统性偏好——取最大值会把正向误差放大。`Double DQN` 与 `Double Q-learning` 用解耦选与评来压它。综合报告口径：经验回放同时改善样本相关性复用与 `sample efficiency`；目标网络把自举目标暂时冻结，是训练稳定的关键；`Rainbow` 的消融里，分布式价值头、多步回报与优先回放贡献最大，但这一排序来自特定实验设置，不是普适结论。

**拆解**：
### 1. 经验回放为什么必要
深度网络假设样本独立同分布，而交互数据是连续的、强相关的。`experience replay` 把 `transition` 存进 `replay memory` 再随机采样，既打散相关性，又让同一批样本反复用于 `stochastic gradient descent`。

### 2. 目标网络冻结什么
自举目标里含有网络自己的估计，如果目标网络跟着在线参数实时变，目标就是一个移动靶。`target network` 把用于算目标的参数冻结一段时间，让更新方向稳定下来。

### 3. 过估计与 Double DQN
最大化会让正向误差被系统性放大，形成 `overestimation`。`Double DQN` 把「选哪个动作」与「给这个动作打多少分」交给两个网络，切断自我强化的链条。

### 4. Rainbow 把组件合并
`Dueling DQN`、`prioritized experience replay`、`n-step` 回报、分布式价值头等组件各自针对一个缺陷。`Rainbow` 把它们装进同一个智能体，论文报告在 `Atari` 上数据效率与最终表现都显著优于单项基线。

**今天怎么做**：在 `Atari` 或同类环境上先跑裸 `DQN`，再依次打开 `replay buffer`、`target network`、`Double DQN`，记录每次改动的回报曲线与 `TD error` 分布。你会直观看到哪一件组件在治哪种病。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `experience replay` 只是「存数据」。它同时承担打散相关性与复用样本两件事，缺了它，深度网络与自举结合很容易发散。

**记住这一句**：`DQN` 用 `function approximation` 换掉表格，靠 `experience replay` 与 `target network` 稳住自举；`Double DQN` 专门治 `overestimation`。

</div>
