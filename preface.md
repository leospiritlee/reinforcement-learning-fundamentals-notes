## 序：没有标签，只有反馈

监督学习把「输入到正确答案」的映射交给你，强化学习不给你这份答案。智能体在 `state` 下试一个 `action`，环境过一阵才回一个 `reward`，而且这个 `reward` 取决于之后还会发生什么。于是「这一步对不对」要等整条 `trajectory` 走完才知道，中间没有人随时纠正。把监督学习的直觉照搬过来，最常见的后果就是把即时 `reward` 当成动作标签，学出一堆短期得分高、长期后果差的 `policy`。

这本精读写的是强化学习的基础机制本身：从 `Markov decision process` 与 `Bellman equation` 起步，走过 `dynamic programming`、`Monte Carlo`、`temporal difference`、`Q-learning` 与 `DQN`，再转向 `policy gradient`、`actor-critic`、`PPO` 与连续动作的 `DDPG`、`TD3`、`SAC`，最后落到 `sample efficiency` 与 `offline reinforcement learning`。语料底线是一本地内的《深入浅出强化学习：原理入门》入门书，配 Wikipedia 核心词条、Spinning Up 与 Stable-Baselines3 官方文档，以及十二篇一手论文；涉及比例、倍数与趋势的判断一律标「综合报告口径」。

**分工**：与《RLHF与偏好对齐精读》分工——那本讲人类反馈与偏好对齐，这本只讲强化学习的基础机制。奖励模型、人类偏好信号与对齐链路的细节不在本册展开；本册停在「奖励信号已给定之后，智能体怎么学」。

## 一张全景图

```text
+----------------------------------------------------------------------+
| REINFORCEMENT LEARNING: FROM MDP TO SAMPLE EFFICIENCY                |
|                                                                      |
| [1] what RL learns -> [2] MDP + Bellman equation                     |
| [3] dynamic programming / policy iteration                           |
| [4] Monte Carlo + temporal difference -> [5] Q-learning              |
| [6] DQN + replay buffer + target network                             |
| [7] policy gradient -> [8] actor-critic + advantage                  |
| [9] TRPO trust region -> PPO clipping                                |
| [10] DDPG / TD3 / SAC for continuous action                          |
| [11] offline RL + simulation -> [12] when to use RL                  |
|                                                                      |
| reward signal -> value or policy -> updated policy -> limits         |
+----------------------------------------------------------------------+
```

这张图不是模块调用顺序，而是「一个奖励信号变成策略更新时，新的问题依次落在哪里」：先问决策怎么写成 `MDP`、回报怎么递归，再问无模型时怎么采样估计，随后问直接优化 `policy` 要付出什么方差代价、怎么把它降下来，最后问数据够不够省、以及什么时候根本不该启动。越往后，问题越像成本账而非公式。

## 十二章速查表

| 章 | 主题 | 一句话 |
|---|---|---|
| 1 | 强化学习到底在学什么 | `reward` 是反馈不是标签，目标是长期 `discounted return` |
| 2 | 马尔可夫决策过程 | `Markov property` 压缩历史，`Bellman equation` 写出递归 |
| 3 | 动态规划与策略迭代 | `policy evaluation` 与 `policy iteration` 在模型已知下交替 |
| 4 | 蒙特卡洛与时间差分 | `Monte Carlo` 等轨迹，`temporal difference` 用 `bootstrapping` |
| 5 | Q-learning 与表格方法 | `Q-learning` 最大化下一状态，`epsilon-greedy` 管 `exploration` |
| 6 | 深度 Q 网络 | `experience replay` 打散相关，`target network` 冻结目标 |
| 7 | 策略梯度 | `REINFORCE` 用回报加权，`baseline` 降 `variance` |
| 8 | Actor-Critic | `advantage function` 剥离状态好坏，`GAE` 折中偏差方差 |
| 9 | 信任域与近端优化 | `TRPO` 加 `trust region`，`PPO` 用 `clipping` |
| 10 | 连续动作与确定性策略 | `DDPG`、`TD3` 的保守估计与 `SAC` 的 `entropy` |
| 11 | 样本效率与离线学习 | `off-policy` 复用数据，`distribution shift` 是离线核心 |
| 12 | 什么时候该用强化学习 | 奖励可定义、试错可承受、成本账算得过来 |

## 三层读法：机制、工程、判断

看到一个新方法，先问它落在哪一层。`Markov property`、`Bellman equation`、`bootstrapping`、`policy gradient`、`advantage function`、`distribution shift` 是机制层，回答「反馈怎么变成可优化的量」；`replay buffer`、`target network`、`clipping`、`GAE`、`TD3`、`SAC`、`offline RL` 是工程层，给出能让训练跑稳的组件；`sample efficiency`、`overestimation`、`variance`、`regret`、`data distribution` 是判断层，告诉你什么时候这套方法根本不划算。

三层不能互相替代。机制漂亮不等于工程稳，工程能跑也不等于成本账划算。综合报告口径建议按「先定奖励能不能写清、再选价值还是策略路线、最后算试错成本」的顺序推进，每一步都用自己的任务做对照，而不是照搬别人的基准分数。

## 一个可验收的出口

读完十二章，出口不是记住某个算法名，而是能对着一个具体任务回答四句话：你的 `reward` 能不能写成可计算的数，而不是事后拍脑袋；你的 `state` 是不是满足 `Markov property`，缺的历史要不要补进去；你选的是 `value function` 路线还是 `policy gradient` 路线，凭什么；你的 `sample efficiency` 成本账怎么算——环境交互贵不贵，能不能用 `replay buffer` 或 `simulation` 把样本摊薄。四句都答得出，说明这套基础机制已经能用来做判断，而不只是读过一组缩写。

## 语料边界与口径

一手论文逐字留存，用于机制与术语的精确写法：DQN、Double DQN、Dueling DQN、A3C、GAE、TRPO、PPO、DDPG、TD3、SAC、Rainbow 与离线强化学习综述。官方文档给出接入形态：Wikipedia 的 Markov decision process、Q-learning、Policy gradient、Actor-critic、Temporal difference、Bellman equation、Multi-armed bandit、Reinforcement learning 词条，OpenAI Spinning Up 的概念与算法文档，以及 Stable-Baselines3 的指南。本地入门书《深入浅出强化学习：原理入门》是单本入门读物，提供中文语境下的讲解线索，不把它写成多本合读。

综合报告只补工程判断，比例、倍数、步数、排名与趋势一律标注「综合报告口径」。十二章的顺序、场景与速查表属于「延伸，非语料原文」，行内代码标识符只用语料中确实出现的原词。本册不构成法律意见。