The DAC system has been formulated as a Markov decision process (MDP) which allows the use of a range of controllers including rule-based controllers, optimal control methods and reinforcement learning algorithm. An MDP consists of:
- states which contain all the information required to make a control decision,
- actions which are the possible control decision,
- reward (or cost) function which provides a scaler feedback for a state-action pair.

The state space for the DAC system is:
- Current wind power,
- Battery state of charge,
- Sorbent loading per each DAC unit,
- Current mode of each DAC unit.

The action space for the DAC system is discrete with 3 possible modes for each unit:
- Desorption,
- Adsorption with fan at rated power,
- Adsorption with no fan (reduced rate).

The reward function contains the following terms:
- Amount of CO<sub>2</sub> captured (reduction in the sorbent loading during desorption),
- Penalty for starting desorption.

The simulation of the DAC system occurs in discrete time with a time step which can be specified. At each time step, the controller set the mode of each unit based on the current state of the system. The system simulator takes the controller action and steps forward one time step. If the total DAC power requirement is higher than the available power (from wind energy and the battery) then the unit modes are altered (by initially turning off the fans and then stopping desorption if required) until the power balance is satisfied. The new battery SOC and sorbent loadings are returned for the next controller action.

# Sorbent loading

The baseline controller is a rule based controller based on the sorbent loading. The designer sets the high limit to start desorption and the low loading limit to restart adsorption, as a fraction of the maximum capacity.

Table 1: Sorbent loading rule-based controller parameters.

| Parameter | Default value | Description |
| - | - | - |
| Loading low | 0.1 | Fraction of maximum loading to start adsorption. |
| Loading high | 0.9 | Fraction of maximum loading to start desorption. |

# Unit cycling

This rule based controller is inspired by Climeworks who operate their DAC by cycling through the units with one desorption whilst all the others are adsorbing. 

Table 2: Unit cycling rule-based controller parameters.

| Parameter | Default value | Description |
| - | - | - |
| Regenration time | 30 | Minimum time in minutes for desorption  |
| Max steps | 6 | The maximum number of steps for a unit to undergo for a full cycle (adsorption and desorption). This only matters when the number of units > max cycles in which case the additional units will follow the same control sequence as an existing unit. |

# Discrete CEM

This optimal control method uses the cross entropy method (CEM) as the optimiser in a model predictive controller (MPC) scheme. MPC requires a dynamics model in order perform a finite horizon optimisation. The MPC controller has access to the underlying dynamics apart from the wind power. The wind power can be kept constant during optimisation or a prediction model can be used (perfect wind prediction can also be set to evaluate the performance of the controller). After performing the trajectory optimisation, only the first control action is selected before re-optimising at the next time step to account for prediction errors.

CEM is a population-based stochastic optimisation algorithm which has been popular in recent learning-based control algorithm. The underlying principle is to iteratively update an action distribution based upon performance a population of actions sampled from the distribution. Given this system has discrete controls (the DAC mode), the action distribution is a categorical distribution parameterised by $\theta$, the probably of selecting the 3 actions. The CEM algorithm is summarised below:

-  Initialise $\theta_h=[\frac13,\frac13,\frac13]$ for $h=1,...,H$ where $H$ is the control horizon
- For a set number of iterations:
    1. Sample a population with size $P$ of action sequences with length $H$
    2. Simulate all the action sequences using the dynamic model and calculate the trajectory cost/reward
    3. Use the top performing fraction (elite fraction) from the population to update $\theta_h\ \forall h$
- Return the best action: $argmax(\theta_1)$

Table 3: Discrete CEM controller parameters.

| Parameter | Default value | Description |
| - | - | - |
| Horizon | 10 | Number of time steps in the trajectory optimisation |
| Population_size | 200 | Number of action sequences to sample each iteration |
| Elite fraction: | 0.1 | Fraction of the population to use to update the action distribution each iteration |
| Iterations | 5 | Number of updates to the action distribution per planning step |
| Alpha | 0.7 | Polyak average weighting parameter: $\theta_{new} = \alpha * \theta_{old} + (1 - \alpha) * \theta_{est}$
| Replan  | False | Whether to replan from the uniform distribution each planning step or reuse $\theta$ from the previous time step |

# Reinforcement learning

Reinforcement learning (RL) is a machine learning paradigm for decision-making under uncertainty. RL problems are formulated as a Markov decision process (MDP) and involve an agent interacting with an environment and learning from a feedback reward signal. RL algorithms can be considered model-free or model-based. Model-free algorithms learn directly fom the transitions collected from interaction whilst model-based algorithms have access to a dynamics model (either a known or learnt model) which enable planning. 

Actor-critic (AC) is a model-free RL algorithm which learns both a policy $\pi_\phi(s|a)$, a mapping from states to actions, and a value function which estimates the expected cumulative reward for the policy. The policy parameters $\phi$ (i.e. weights of a neural network) are updated via gradient accent:

$$\phi_{k+1} = \phi_k + \alpha \nabla_\phi J(\pi_\theta)$$

where $\alpha$ is the learning rate and $J$ is the objective function, the expected cumulative discounted reward $r$ over a trajectory $\tau$:

$$J(\pi_\phi) = \mathbb{E}_{\tau \sim \pi} [R(\tau)].$$

An expectation is required as the environment transitions and policy are stochastic inducing a probability distribution over trajectories. $R(\tau)$ the trajectory return (sum of discounted rewards):

$$R(\tau) = \left[\sum_{t=0}^T \gamma\ r(s_t,a_t,s_{t+1}) \right].$$

The gradient of $J$ can be derived using the policy-gradient theorem and is:

$$\nabla_\phi J(\pi_\phi) = \mathbb{E}_{\tau \sim \pi} \left[\sum_{t=0}^T\ \nabla_\phi\ log\ \pi_\phi(a_t|s_t)\  R(\tau)\right].$$

The expectation can be estimated from trajectories collected by running the policy in the environment which is the vanilla policy gradient algorithm (aka REINFORCE). To reduce the variance of the policy gradient, trajectory return $R(\tau)$ can be replaced with an estimated of the expected reward for the state-action pair, the Q-value $Q(s,a)$. The algorithm is then known as actor-critic (AC) with the policy update as:

$$\nabla_\phi J(\pi_\phi) = \mathbb{E}_{\tau \sim \pi} \left[\sum_{t=0}^T\ \nabla_\phi\ log\ \pi_\phi(a_t|s_t)\  Q(s,a)\right]$$

Typically the Q-function $Q(s,a)$ is estimated using the one-step temporal difference (TD) error using a learnt value function $V_\theta$:

$$Q(s_t,a_t) \approx r_t + \gamma\ V_\theta(s_{t+1}) - V_\theta(s_t)$$

The value function is learnt by minimising the one-step Bellman error via gradient decent:

$$\theta_{k+1} = arg\ \underset{\theta}{min} = \mathbb{E}[(r+\gamma\ V(s^\prime)-V(s))^2] $$

with the expectation estimated from samples. 

Synchronous Advantage Actor Critic ([A2C](https://arxiv.org/abs/1602.01783)) is an efficient implementation of the actor-critic algorithm by parallelising the environment and collecting samples using multiple actors.

Table 4: A2C (reinforcement learning algorithm) parameters.

| Parameter | Default value | Description |
| - | - | - |
| Learning rate | 0.0005 | Learning rate for both policy and value function |
| Number of steps | 16 | Number of environment steps per update |
| Gamma | 0.9 | Discount factor |

Proximal policy optimisation ([PPO](http://arxiv.org/abs/1707.06347)) also support parallelisation but differs from actor-critic algorithms by constraining the policy update to prevent the new policy changing too much compared to the old policy. This is done by clipping the objective function.

Table 5: PPO (reinforcement learning algorithm) parameters.

| Parameter | Default value | Description |
| - | - | - |
| Learning rate | 0.0005 | Learning rate for both policy and value function |
| Clip range | 0.1 | Clipping parameter. A small value keeps the policies similar during updates |
| Number of steps | 1024 | Number of environment steps per update |
| Batch size | 32 | Minibatch size to use for updates |
| Number of epochs | 10 | Number of minibatches to collect and optimise for during updates |
| Gamma | 0.9 | Discount factor |
