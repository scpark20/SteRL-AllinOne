<p align="center"><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html"><img src="images/cover.png" width="100%" alt="강화학습 총정리 교과서"></a></p>

<p align="center">
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html"><img src="images/btn_book.png" height="44" alt="책 읽기"></a>
</p>

# 강화학습 총정리 교과서

강화학습의 기초와, 그것이 LLM, 로봇(VLA), 그림과 소리와 영상(media generation)에 쓰인 방법을 한 권으로 엮었습니다. 슬롯머신을 고르는 문제에서 시작해 PPO와 GRPO, DPO, SAC, flow policy까지, 방법마다 왜 나왔는지와 식의 유도, 수도코드, 실제 코드를 나란히 놓았습니다. 장과 식의 번호는 처음부터 끝까지 하나로 이어집니다.

> 페이지 주소: **<https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html>**

## 기법마다 어디에 있나

같은 기법이 분야마다 어떻게 바뀌는지 옆으로 따라가면 됩니다. 책의 각 절 제목 아래에도 다른 분야의 같은 기법으로 건너가는 링크가 있습니다.

| 갈래 | 기법 | 기초 | LLM | VLA | Media |
|---|---|---|---|---|---|
| Value 배우기 | **Policy iteration** | [4.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.3) |  |  |  |
|  | **Value iteration** | [4.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.5) |  |  |  |
|  | **Monte Carlo** | [5.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.2) [5.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.4) |  |  |  |
|  | **TD** | [6.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.1) |  |  |  |
|  | **SARSA** | [6.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.2) [6.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.3) |  |  |  |
|  | **Q-learning** | [6.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.4) [7.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s7.4) |  |  |  |
|  | **DQN** | [8.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s8.2) [8.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s8.4) |  |  |  |
|  | **Rainbow, PQN** | [10.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.5) |  |  |  |
|  | **DDPG** | [10.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.4) |  |  |  |
|  | **TD3** | [10.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.4) |  | [23.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s23.1) |  |
|  | **SAC** | [10.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.4) |  | [23.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s23.2) |  |
|  | **RLPD, HIL-SERL** |  |  | [23.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s23.3) |  |
| 점수만큼 확률 고치기 | **REINFORCE** | [9.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.2) | [14.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s14.1) | [20.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.1) |  |
|  | **Baseline** | [9.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.3) | [14.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s14.1) | [20.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.1) |  |
|  | **Actor-critic** | [9.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.4) |  |  |  |
|  | **GAE** | [10.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.1) | [14.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s14.2) | [20.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.2) |  |
|  | **TRPO** | [10.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.2) |  |  |  |
|  | **PPO** | [10.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.2) | [14.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s14.2) | [20.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.2) | [29.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.2) |
|  | **KL로 묶기** | [10.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.2) | [12.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s12.2) |  | [29.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.3) |
|  | **VAPO** |  | [14.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s14.3) |  |  |
|  | **RLOO** | [10.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.3) | [14.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s14.1) | [20.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.3) |  |
|  | **GRPO** | [10.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.3) | [15.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.1) | [20.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.4) | [29.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.5) [33.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s33.1) [33.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s33.2) |
|  | **Dr. GRPO** |  | [15.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.2) |  |  |
|  | **DAPO** |  | [15.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.3) |  |  |
|  | **GSPO** |  | [15.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.4) | [20.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.5) |  |
|  | **CISPO, SAPO** |  | [15.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.5) |  |  |
|  | **Mirror descent** |  | [15.6](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.6) |  |  |
|  | **MixGRPO** |  |  |  | [29.6](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.6) |
|  | **PRIME** |  | [17.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s17.2) |  |  |
|  | **Agentic RL** |  | [17.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s17.3) |  |  |
| Flow 고치기 | **DPPO** | [10.8](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.8) |  |  |  |
|  | **Flow에 noise 섞기** | [10.8](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.8) |  | [21.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s21.2) | [29.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.4) |
|  | **FPO** |  |  | [21.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s21.3) |  |
|  | **NFT** |  |  | [21.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s21.4) | [30.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s30.1) |
|  | **AWM** |  |  |  | [30.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s30.2) |
| 골라서 따라 하기 | **Best-of-N** |  | [13.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s13.1) |  | [33.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s33.5) |
|  | **RAFT** |  | [13.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s13.1) |  | [29.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.1) |
|  | **AWR, RWR** |  |  | [24.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.1) | [29.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.1) |
|  | **STaR, ReST-EM** |  | [13.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s13.2) |  |  |
|  | **BOND** |  | [13.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s13.3) |  |  |
|  | **On-policy distillation** |  | [17.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s17.1) |  | [30.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s30.3) |
| 짝과 한 표 | **DPO** | [10.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.3) | [16.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.1) | [22.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s22.1) | [32.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s32.1) [32.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s32.2) [32.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s32.4) |
|  | **Online DPO** |  | [16.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.4) |  | [32.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s32.2) |
|  | **IPO** |  | [16.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.2) |  |  |
|  | **KTO** |  | [16.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.2) |  | [32.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s32.3) |
|  | **ORPO, SimPO** |  | [16.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.3) |  |  |
|  | **SPPO, Nash** |  | [16.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.5) |  |  |
|  | **TPO** |  |  | [22.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s22.2) |  |
| 기록만으로 배우기 | **CQL** | [10.7](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.7) |  | [24.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.2) |  |
|  | **IQL** | [10.7](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.7) |  | [24.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.3) |  |
|  | **Cal-QL** |  |  | [24.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.4) |  |
|  | **RECAP** |  |  | [24.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.5) |  |
| 앞을 내다보기 | **World model** | [10.6](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.6) |  | [25.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s25.1) |  |
|  | **MCTS** | [10.6](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.6) | [17.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s17.4) | [25.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s25.2) |  |
| 점수의 기울기 | **ReFL** |  |  |  | [31.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s31.1) |
|  | **DRaFT, AlignProp** |  |  |  | [31.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s31.2) |
|  | **DiffRO** |  |  |  | [31.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s31.3) |
| 점수 만들기 | **Reward model** |  | [12.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s12.1) |  | [28.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s28.1) |
|  | **Reward hacking** |  | [12.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s12.2) |  | [28.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s28.4) |
|  | **RLAIF** |  | [12.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s12.3) |  |  |
|  | **Process reward model** |  | [12.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s12.4) |  |  |
|  | **규칙과 VLM** |  |  |  | [28.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s28.3) |

## 차례

장이나 절을 누르면 책의 그 자리가 바로 열립니다.

### [1부. 강화학습 기초](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#p1)

<table>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c1">1. Bandit Problem</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s1.1">1.1 Reinforcement learning이란</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s1.2">1.2 Bandit problem</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s1.3">1.3 평균을 고쳐 가는 식과 ε-greedy</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s1.4">1.4 구현과 실험</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s1.5">1.5 Non-stationary problem</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c2">2. Markov Decision Process</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s2.1">2.1 상황이 바뀌는 문제</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s2.2">2.2 Environment와 agent를 식으로 적기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s2.3">2.3 목표: return과 value</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s2.4">2.4 GridWorld</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c3">3. Bellman Equation</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s3.1">3.1 Bellman equation을 끌어내기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s3.2">3.2 두 칸짜리 세계에서 풀어 보기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s3.3">3.3 Action value function</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s3.4">3.4 Bellman optimality equation</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s3.5">3.5 두 칸짜리 세계의 optimal policy</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c4">4. Dynamic Programming</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.1">4.1 Iterative policy evaluation</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.2">4.2 GridWorld의 policy를 평가하기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.3">4.3 Policy iteration</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.4">4.4 Policy iteration을 GridWorld에</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.5">4.5 Value iteration</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c5">5. Monte Carlo Method</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.1">5.1 뽑아서 평균 내기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.2">5.2 Monte Carlo policy evaluation</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.3">5.3 GridWorld에서 평가하기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.4">5.4 Monte Carlo control</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.5">5.5 Off-policy와 importance sampling</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c6">6. Temporal Difference Method</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.1">6.1 TD policy evaluation</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.2">6.2 SARSA</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.3">6.3 Off-policy SARSA</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.4">6.4 Q-learning</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.5">6.5 확률을 적지 않는 코드</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4-6">4~6장 방법 비교</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c7">7. Neural Networks and Q-Learning</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s7.1">7.1 조금씩 내려가기: gradient descent</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s7.2">7.2 직선으로 맞추기: linear regression</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s7.3">7.3 Neural network</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s7.4">7.4 Q-learning과 neural network를 합치기</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c8">8. Deep Q-Network (DQN)</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s8.1">8.1 CartPole</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s8.2">8.2 두 가지 처방</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s8.3">8.3 DQN 한눈에 보기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s8.4">8.4 DQN을 넓힌 방법들</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c9">9. Policy Gradient Method</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.1">9.1 가장 간단한 policy gradient</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.2">9.2 REINFORCE</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.3">9.3 Baseline</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.4">9.4 Actor-critic</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.5">9.5 Policy를 직접 배우면 좋은 점</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c10">10. 지금 쓰는 방법들</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.1">10.1 GAE: Monte Carlo와 TD를 섞기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.2">10.2 TRPO와 PPO: 한 번에 너무 멀리 가지 않기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.3">10.3 RLOO와 GRPO: critic 없이 배우기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.4">10.4 DDPG, TD3, SAC: 연속한 action을 Q로 배우기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.5">10.5 Rainbow와 PQN: DQN의 두 갈래</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.6">10.6 MuZero와 DreamerV3: 머릿속에서 해 보기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.7">10.7 CQL과 IQL: 기록만 보고 배우기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.8">10.8 DPPO와 ReinFlow: 로봇의 policy를 다듬기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.9">10.9 Monte Carlo와 TD는 끝났는가</a></p>
</td>
</tr>
</table>

### [2부. LLM](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#p2)

<table>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c11">11. LLM을 강화학습으로 보기</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s11.1">11.1 LLM이 하는 일</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s11.2">11.2 LLM의 일을 강화학습의 말로</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s11.3">11.3 이 책의 작은 LLM</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s11.4">11.4 점수는 어디서 오나</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s11.5">11.5 LLM을 고치는 길 여섯 갈래</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c12">12. 점수를 만든다</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s12.1">12.1 Reward model</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s12.2">12.2 Reward hacking과 KL penalty</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s12.3">12.3 RLAIF와 Constitutional AI</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s12.4">12.4 Process reward model</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c13">13. 잘한 답만 골라 따라 하기</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s13.1">13.1 Best-of-N과 RAFT</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s13.2">13.2 STaR와 ReST-EM</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s13.3">13.3 BOND</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c14">14. 점수만큼 확률을 고친다</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s14.1">14.1 REINFORCE와 baseline</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s14.2">14.2 PPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s14.3">14.3 VAPO</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c15">15. GRPO와 그 뒤</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.1">15.1 GRPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.2">15.2 Dr. GRPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.3">15.3 DAPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.4">15.4 GSPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.5">15.5 CISPO와 SAPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.6">15.6 Kimi의 mirror descent</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.7">15.7 한 식으로 모아 보기</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c16">16. 미리 모은 짝으로 배우기</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.1">16.1 DPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.2">16.2 IPO와 KTO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.3">16.3 ORPO와 SimPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.4">16.4 새로 뽑아 짝을 만든다: online DPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.5">16.5 SPPO와 Nash</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c17">17. 선생, 걸음, 도구</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s17.1">17.1 On-policy distillation</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s17.2">17.2 PRIME</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s17.3">17.3 Agentic RL: 도구를 쓰는 LLM</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s17.4">17.4 나무를 뒤진다: MCTS와 self-evolution</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c18">18. LLM 총정리</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s18.1">18.1 방법 한눈에 보기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s18.2">18.2 작은 LLM의 성적</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s18.3">18.3 어떤 LLM이 무엇을 썼나</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s18.4">18.4 무엇을 고를까</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s18.5">18.5 공부하는 순서</a></p>
</td>
</tr>
</table>

### [3부. VLA](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#p3)

<table>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c19">19. VLA를 강화학습으로 보기</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s19.1">19.1 VLA가 하는 일</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s19.2">19.2 로봇의 일을 강화학습의 말로</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s19.3">19.3 이 책의 작은 로봇</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s19.4">19.4 action을 내는 두 가지 길: token과 flow</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s19.5">19.5 policy를 고치는 길 여섯 갈래</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c20">20. 좋았던 action의 확률을 올린다</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.1">20.1 REINFORCE</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.2">20.2 PPO와 GAE</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.3">20.3 RLOO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.4">20.4 GRPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.5">20.5 GSPO</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c21">21. flow policy를 고친다</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s21.1">21.1 무엇이 막혀 있나</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s21.2">21.2 ReinFlow</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s21.3">21.3 FPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s21.4">21.4 π-StepNFT</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c22">22. 둘을 비교해 배운다</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s22.1">22.1 DPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s22.2">22.2 TPO</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c23">23. Q를 배워 겪은 것을 다시 쓴다</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s23.1">23.1 TD3와 잔차</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s23.2">23.2 SAC와 noise 고르기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s23.3">23.3 RLPD와 HIL-SERL</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c24">24. 쌓아 둔 기록에서 배운다</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.1">24.1 AWR</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.2">24.2 CQL</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.3">24.3 IQL</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.4">24.4 Cal-QL</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.5">24.5 RECAP</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c25">25. 앞을 내다본다</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s25.1">25.1 World model 안에서 PPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s25.2">25.2 MCTS</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c26">26. 스무 가지 총정리</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s26.1">26.1 무엇이 필요한가</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s26.2">26.2 작은 로봇의 성적</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s26.3">26.3 어떤 VLA가 썼나</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s26.4">26.4 무엇을 고를까</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s26.5">26.5 공부하는 순서</a></p>
</td>
</tr>
</table>

### [4부. Media generation](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#p4)

<table>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c27">27. Media generation을 강화학습으로 보기</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s27.1">27.1 Media generation이 하는 일</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s27.2">27.2 noise를 걷어 내는 model: flow matching</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s27.3">27.3 만드는 일을 강화학습의 말로</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s27.4">27.4 이 책의 작은 생성 model</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s27.5">27.5 고치는 길 여섯 갈래</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c28">28. 점수를 만든다</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s28.1">28.1 사람의 비교로 배우는 reward model</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s28.2">28.2 소리와 영상의 점수</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s28.3">28.3 규칙과 VLM으로 매기는 점수</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s28.4">28.4 Reward hacking과 다양성</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c29">29. 점수만큼 확률을 고친다</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.1">29.1 RWR과 RAFT</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.2">29.2 DDPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.3">29.3 DPOK</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.4">29.4 Flow에 noise 섞기</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.5">29.5 Flow-GRPO와 DanceGRPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.6">29.6 GRPO를 고친 판</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c30">30. 확률 없이 배운다</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s30.1">30.1 DiffusionNFT</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s30.2">30.2 AWM</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s30.3">30.3 On-policy distillation</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c31">31. 점수의 기울기를 흘려보낸다</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s31.1">31.1 ReFL</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s31.2">31.2 DRaFT와 AlignProp</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s31.3">31.3 DiffRO</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c32">32. 둘을 비교해 배운다</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s32.1">32.1 Diffusion-DPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s32.2">32.2 Flow-DPO와 영상의 DPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s32.3">32.3 Diffusion-KTO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s32.4">32.4 소리의 DPO</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c33">33. Token과 여러 미디어</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s33.1">33.1 그림 token의 GRPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s33.2">33.2 TTS의 GRPO</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s33.3">33.3 음악</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s33.4">33.4 영상과 소리를 함께</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s33.5">33.5 배우지 않고 고르기</a></p>
</td>
<td width="500" valign="top">
<h4><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#c34">34. Media generation 총정리</a></h4>
<p><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s34.1">34.1 한눈에</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s34.2">34.2 작은 model의 성적</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s34.3">34.3 어떤 model이 무엇을 썼나</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s34.4">34.4 무엇을 고를까</a><br>
<a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s34.5">34.5 공부하는 순서</a></p>
</td>
</tr>
</table>

## 동영상

그림을 누르면 재생됩니다. 모두 한국어 음성이 들어 있습니다.

### 강화학습 기초

<table>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/1.3_epsilon_greedy.mp4"><img src="images/1.3_epsilon_greedy.webp" alt="평균을 고쳐 가는 식과 ε-greedy"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s1.3">1.3</a> 평균을 고쳐 가는 식과 ε-greedy</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/1.5_non_stationary.mp4"><img src="images/1.5_non_stationary.webp" alt="Non-stationary problem"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s1.5">1.5</a> Non-stationary problem</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/2.1_mdp.mp4"><img src="images/2.1_mdp.webp" alt="상황이 바뀌는 문제"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s2.1">2.1</a> 상황이 바뀌는 문제</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/3.1_bellman_equation.mp4"><img src="images/3.1_bellman_equation.webp" alt="Bellman equation을 끌어내기"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s3.1">3.1</a> Bellman equation을 끌어내기</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/4.1_policy_evaluation.mp4"><img src="images/4.1_policy_evaluation.webp" alt="Iterative policy evaluation"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.1">4.1</a> Iterative policy evaluation</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/4.3_policy_iteration.mp4"><img src="images/4.3_policy_iteration.webp" alt="Policy iteration"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.3">4.3</a> Policy iteration</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/4.5_value_iteration.mp4"><img src="images/4.5_value_iteration.webp" alt="Value iteration"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.5">4.5</a> Value iteration</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/5.2_monte_carlo_policy_evaluation.mp4"><img src="images/5.2_monte_carlo_policy_evaluation.webp" alt="Monte Carlo policy evaluation"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.2">5.2</a> Monte Carlo policy evaluation</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/5.4_monte_carlo_control.mp4"><img src="images/5.4_monte_carlo_control.webp" alt="Monte Carlo control"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.4">5.4</a> Monte Carlo control</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/5.5_off_policy_importance_sampling.mp4"><img src="images/5.5_off_policy_importance_sampling.webp" alt="Off-policy와 importance sampling"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.5">5.5</a> Off-policy와 importance sampling</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/6.1_td_policy_evaluation.mp4"><img src="images/6.1_td_policy_evaluation.webp" alt="TD policy evaluation"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.1">6.1</a> TD policy evaluation</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/6.2_sarsa.mp4"><img src="images/6.2_sarsa.webp" alt="SARSA"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.2">6.2</a> SARSA</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/6.3_off_policy_sarsa.mp4"><img src="images/6.3_off_policy_sarsa.webp" alt="Off-policy SARSA"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.3">6.3</a> Off-policy SARSA</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/6.4_q_learning.mp4"><img src="images/6.4_q_learning.webp" alt="Q-learning"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.4">6.4</a> Q-learning</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/6.5_q_learning_sample_model.mp4"><img src="images/6.5_q_learning_sample_model.webp" alt="확률을 적지 않는 코드"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.5">6.5</a> 확률을 적지 않는 코드</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/7.4_q_learning_neural_network.mp4"><img src="images/7.4_q_learning_neural_network.webp" alt="Q-learning과 neural network를 합치기"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s7.4">7.4</a> Q-learning과 neural network를 합치기</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/8.2_experience_replay.mp4"><img src="images/8.2_experience_replay.webp" alt="Experience replay"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s8.2">8.2</a> Experience replay</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/8.2_target_network.mp4"><img src="images/8.2_target_network.webp" alt="Target network"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s8.2">8.2</a> Target network</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/9.1_policy_gradient.mp4"><img src="images/9.1_policy_gradient.webp" alt="가장 간단한 policy gradient"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.1">9.1</a> 가장 간단한 policy gradient</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/9.2_reinforce.mp4"><img src="images/9.2_reinforce.webp" alt="REINFORCE"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.2">9.2</a> REINFORCE</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/9.3_baseline.mp4"><img src="images/9.3_baseline.webp" alt="Baseline"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.3">9.3</a> Baseline</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/9.4_actor_critic.mp4"><img src="images/9.4_actor_critic.webp" alt="Actor-critic"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.4">9.4</a> Actor-critic</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/10.1_gae.mp4"><img src="images/10.1_gae.webp" alt="GAE: Monte Carlo와 TD를 섞기"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.1">10.1</a> GAE: Monte Carlo와 TD를 섞기</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/10.2_ppo.mp4"><img src="images/10.2_ppo.webp" alt="TRPO와 PPO: 한 번에 너무 멀리 가지 않기"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.2">10.2</a> TRPO와 PPO: 한 번에 너무 멀리 가지 않기</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/10.3_rloo_grpo.mp4"><img src="images/10.3_rloo_grpo.webp" alt="RLOO와 GRPO: critic 없이 배우기"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.3">10.3</a> RLOO와 GRPO: critic 없이 배우기</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/10.4_ddpg_td3_sac.mp4"><img src="images/10.4_ddpg_td3_sac.webp" alt="DDPG, TD3, SAC: 연속한 action을 Q로 배우기"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.4">10.4</a> DDPG, TD3, SAC: 연속한 action을 Q로 배우기</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/10.5_rainbow_pqn.mp4"><img src="images/10.5_rainbow_pqn.webp" alt="Rainbow와 PQN: DQN의 두 갈래"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.5">10.5</a> Rainbow와 PQN: DQN의 두 갈래</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/10.6_muzero_dreamer.mp4"><img src="images/10.6_muzero_dreamer.webp" alt="MuZero와 DreamerV3: 머릿속에서 해 보기"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.6">10.6</a> MuZero와 DreamerV3: 머릿속에서 해 보기</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/10.7_cql_iql.mp4"><img src="images/10.7_cql_iql.webp" alt="CQL과 IQL: 기록만 보고 배우기"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.7">10.7</a> CQL과 IQL: 기록만 보고 배우기</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/10.8_dppo_reinflow.mp4"><img src="images/10.8_dppo_reinflow.webp" alt="DPPO와 ReinFlow: 로봇의 policy를 다듬기"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.8">10.8</a> DPPO와 ReinFlow: 로봇의 policy를 다듬기</td>
</tr>
</table>

### LLM

<table>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/11.3_small_llm.mp4"><img src="images/11.3_small_llm.webp" alt="이 책의 작은 LLM"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s11.3">11.3</a> 이 책의 작은 LLM</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/12.4_reward_model.mp4"><img src="images/12.4_reward_model.webp" alt="Reward model과 PRM"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s12.4">12.4</a> Reward model과 PRM</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/13.3_best_of_n.mp4"><img src="images/13.3_best_of_n.webp" alt="Best-of-N, RAFT, BOND"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s13.3">13.3</a> Best-of-N, RAFT, BOND</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/14.3_reinforce_ppo.mp4"><img src="images/14.3_reinforce_ppo.webp" alt="REINFORCE와 PPO"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s14.3">14.3</a> REINFORCE와 PPO</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/15.7_grpo_family.mp4"><img src="images/15.7_grpo_family.webp" alt="GRPO와 그 뒤의 방법들"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.7">15.7</a> GRPO와 그 뒤의 방법들</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/16.5_dpo.mp4"><img src="images/16.5_dpo.webp" alt="DPO와 그 뒤의 방법들"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.5">16.5</a> DPO와 그 뒤의 방법들</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/17.4_distill_tools_mcts.mp4"><img src="images/17.4_distill_tools_mcts.webp" alt="Distillation, 도구, MCTS"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s17.4">17.4</a> Distillation, 도구, MCTS</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/18.5_which_method.mp4"><img src="images/18.5_which_method.webp" alt="무엇을 고를까"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s18.5">18.5</a> 무엇을 고를까</td>
</tr>
</table>

### VLA

<table>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/19.3_small_robot.mp4"><img src="images/19.3_small_robot.webp" alt="이 책의 작은 로봇"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s19.3">19.3</a> 이 책의 작은 로봇</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/20.2_reinforce_ppo.mp4"><img src="images/20.2_reinforce_ppo.webp" alt="REINFORCE와 PPO"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.2">20.2</a> REINFORCE와 PPO</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/20.5_grpo_gspo.mp4"><img src="images/20.5_grpo_gspo.webp" alt="GRPO와 GSPO"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.5">20.5</a> GRPO와 GSPO</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/21.4_flow_rl.mp4"><img src="images/21.4_flow_rl.webp" alt="flow policy를 고치는 세 방법"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s21.4">21.4</a> flow policy를 고치는 세 방법</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/22.2_dpo_tpo.mp4"><img src="images/22.2_dpo_tpo.webp" alt="DPO와 TPO"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s22.2">22.2</a> DPO와 TPO</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/23.3_q_learning.mp4"><img src="images/23.3_q_learning.webp" alt="TD3, SAC, RLPD"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s23.3">23.3</a> TD3, SAC, RLPD</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/24.5_offline.mp4"><img src="images/24.5_offline.webp" alt="쌓아 둔 기록에서 배우기"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.5">24.5</a> 쌓아 둔 기록에서 배우기</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/25.2_mcts.mp4"><img src="images/25.2_mcts.webp" alt="World model과 MCTS"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s25.2">25.2</a> World model과 MCTS</td>
</tr>
</table>

### Media generation

<table>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/27.4_small_generator.mp4"><img src="images/27.4_small_generator.webp" alt="이 책의 작은 생성 model"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s27.4">27.4</a> 이 책의 작은 생성 model</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/28.4_reward_hacking.mp4"><img src="images/28.4_reward_hacking.webp" alt="Reward hacking과 다양성"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s28.4">28.4</a> Reward hacking과 다양성</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/29.6_flow_grpo.mp4"><img src="images/29.6_flow_grpo.webp" alt="Flow-GRPO와 MixGRPO"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.6">29.6</a> Flow-GRPO와 MixGRPO</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/30.3_nft_opd.mp4"><img src="images/30.3_nft_opd.webp" alt="DiffusionNFT와 on-policy distillation"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s30.3">30.3</a> DiffusionNFT와 on-policy distillation</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/31.3_reward_gradient.mp4"><img src="images/31.3_reward_gradient.webp" alt="DRaFT, AlignProp, DiffRO"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s31.3">31.3</a> DRaFT, AlignProp, DiffRO</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/32.4_dpo_kto.mp4"><img src="images/32.4_dpo_kto.webp" alt="DPO, online DPO, KTO"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s32.4">32.4</a> DPO, online DPO, KTO</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/33.5_tts_av_bon.mp4"><img src="images/33.5_tts_av_bon.webp" alt="TTS, 영상과 소리, Best-of-N"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s33.5">33.5</a> TTS, 영상과 소리, Best-of-N</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-AllinOne/videos/34.4_which_media.mp4"><img src="images/34.4_which_media.webp" alt="무엇을 고를까"></a><br><a href="https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s34.4">34.4</a> 무엇을 고를까</td>
</tr>
</table>

## 내려받아 보기

```bash
git clone https://github.com/scpark20/SteRL-AllinOne.git
```

`allinone_rl_book.html`을 브라우저로 엽니다. 글꼴과 수식은 파일 안에 있고 동영상은 `videos/`에서 읽으므로 인터넷 없이도 보입니다.

## 코드의 출처와 라이선스

책의 코드는 아래 저장소에서 가져왔습니다. 저작권 표시와 라이선스 전문은 책 맨 아래에 있습니다.

| 저장소 | 쓰인 절 |
|---|---|
| [WegraLee/deep-learning-from-scratch-4](https://github.com/WegraLee/deep-learning-from-scratch-4) | [1.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s1.3), [1.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s1.4), [1.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s1.5), [2.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s2.4), [4.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.1), [4.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.2), [4.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.4), [4.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s4.5), [5.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.1), [5.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.3), [5.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.4), [5.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s5.5), [6.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.1), [6.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.2), [6.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.3), [6.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.4), [6.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s6.5), [7.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s7.2), [7.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s7.3), [7.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s7.4), [8.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s8.1), [8.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s8.2), [9.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.1), [9.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.2), [9.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s9.4) |
| [vwxyzjn/cleanrl](https://github.com/vwxyzjn/cleanrl) | [10.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.1), [10.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.2), [10.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.4), [10.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.5) |
| [Stable-Baselines-Team/stable-baselines3-contrib](https://github.com/Stable-Baselines-Team/stable-baselines3-contrib) | [10.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.2) |
| [huggingface/trl](https://github.com/huggingface/trl) | [10.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.3), [12.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s12.1), [15.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.1), [15.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.2), [15.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.3), [15.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.5), [16.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.1), [16.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.2), [16.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.3), [17.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s17.1), [20.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.3), [20.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.4), [20.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.5) |
| [werner-duvaud/muzero-general](https://github.com/werner-duvaud/muzero-general) | [10.6](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.6) |
| [danijar/dreamerv3](https://github.com/danijar/dreamerv3) | [10.6](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.6) |
| [ikostrikov/implicit_q_learning](https://github.com/ikostrikov/implicit_q_learning) | [10.7](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.7) |
| [irom-princeton/dppo](https://github.com/irom-princeton/dppo) | [10.8](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.8) |
| [ReinFlow/ReinFlow](https://github.com/ReinFlow/ReinFlow) | [10.8](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s10.8), [21.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s21.2) |
| [volcengine/verl](https://github.com/volcengine/verl) | [12.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s12.2), [14.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s14.1) |
| [THUDM/slime](https://github.com/THUDM/slime) | [14.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s14.2), [15.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.4), [15.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s15.5) |
| [princeton-nlp/SimPO](https://github.com/princeton-nlp/SimPO) | [16.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.3) |
| [uclaml/SPPO](https://github.com/uclaml/SPPO) | [16.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s16.5) |
| [PRIME-RL/PRIME](https://github.com/PRIME-RL/PRIME) | [17.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s17.2) |
| [PeterGriffinJin/Search-R1](https://github.com/PeterGriffinJin/Search-R1) | [17.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s17.3) |
| [langfengQ/verl-agent](https://github.com/langfengQ/verl-agent) | [17.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s17.3) |
| [pytorch/examples](https://github.com/pytorch/examples) | [20.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.1) |
| [RLinf/RLinf](https://github.com/RLinf/RLinf) | [20.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s20.2), [23.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s23.1), [25.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s25.1) |
| [tuotuoLyu/FPO](https://github.com/tuotuoLyu/FPO) | [21.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s21.3) |
| [wangst0181/pi-StepNFT](https://github.com/wangst0181/pi-StepNFT) | [21.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s21.4) |
| [aiming-lab/GRAPE](https://github.com/aiming-lab/GRAPE) | [22.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s22.1), [22.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s22.2) |
| [nakamotoo/dsrl_pi0](https://github.com/nakamotoo/dsrl_pi0) | [23.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s23.2) |
| [rail-berkeley/hil-serl](https://github.com/rail-berkeley/hil-serl) | [23.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s23.3) |
| [xbpeng/awr](https://github.com/xbpeng/awr) | [24.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.1) |
| [tinkoff-ai/CORL](https://github.com/tinkoff-ai/CORL) | [24.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.2), [24.3](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.3), [24.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.4) |
| [MINT-SJTU/Evo-RL](https://github.com/MINT-SJTU/Evo-RL) | [24.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s24.5) |
| [cyrusneary/vlaps](https://github.com/cyrusneary/vlaps) | [25.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s25.2) |
| [KlingAIResearch/VideoAlign](https://github.com/KlingAIResearch/VideoAlign) | [28.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s28.1) |
| [kvablack/ddpo-pytorch](https://github.com/kvablack/ddpo-pytorch) | [29.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.2) |
| [yifan123/flow_grpo](https://github.com/yifan123/flow_grpo) | [29.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.4), [29.5](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s29.5) |
| [NVlabs/DiffusionNFT](https://github.com/NVlabs/DiffusionNFT) | [30.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s30.1) |
| [scxue/advantage_weighted_matching](https://github.com/scxue/advantage_weighted_matching) | [30.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s30.2) |
| [zai-org/ImageReward](https://github.com/zai-org/ImageReward) | [31.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s31.1) |
| [mihirp1998/AlignProp](https://github.com/mihirp1998/AlignProp) | [31.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s31.2) |
| [SalesforceAIResearch/DiffusionDPO](https://github.com/SalesforceAIResearch/DiffusionDPO) | [32.1](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s32.1) |
| [QwenAudio/CosyVoice](https://github.com/QwenAudio/CosyVoice) | [32.4](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s32.4), [33.2](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html#s33.2) |

## SteRL 시리즈

| 책 | 내용 | 저장소 |
|---|---|---|
| [강화학습 총정리 교과서](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html) | 아래 네 권을 한 권으로 엮은 책 | 이 저장소 |
| [밑바닥부터 시작하는 강화학습](https://scpark20.github.io/SteRL/rl_book.html) | 강화학습의 기초. Bandit부터 PPO, SAC, DreamerV3까지 | [SteRL](https://github.com/scpark20/SteRL) |
| [VLA에 적용된 강화학습 기법 총정리 교과서](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html) | 로봇을 움직이는 VLA에 쓰인 강화학습 | [SteRL-VLA](https://github.com/scpark20/SteRL-VLA) |
| [LLM에 적용된 강화학습 기법 총정리 교과서](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html) | LLM에 쓰인 강화학습 | [SteRL-LLM](https://github.com/scpark20/SteRL-LLM) |
| [Media Generation에 적용된 강화학습 기법 총정리 교과서](https://scpark20.github.io/SteRL-Media/media_rl_book.html) | 그림, 소리, 영상을 만드는 model에 쓰인 강화학습 | [SteRL-Media](https://github.com/scpark20/SteRL-Media) |
