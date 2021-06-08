# Tasks

| Task name      | Observation space shape | Action space shape | Have done | Max Timesteps | Create Task                        |
| -------------- | ----------------------- | ------------------ | --------- | ------------- | ---------------------------------- |
| HalfCheetah-v3 | 18                      | 6                  | False     | 1000          | env = neorl.make("HalfCheetah-v3") |
| Walker2d-v3    | 18                      | 6                  | True      | 1000          | env = neorl.make("Walker2d-v3")    |
| Hopper-v3      | 12                      | 3                  | True      | 1000          | env = neorl.make("Hopper-v3")      |
| IB             | 180                     | 3                  | False     | 1000          | env = neorl.make("Ib")             |
| FinRL          | 181                     | 30                 | False     | 2516          | env = neorl.make("Finance")        |
| CL             | 74                      | 14                 | False     | 1000          | env = neorl.make("Citylearn")      |

### Gym-MuJoCo

The Gym-MuJoCo continuous control tasks are the standard testbeds for online reinforcement learning algorithms. They are challenging because of their high-dimensional states and action spaces, especially for offline reinforcement learning tasks, even if the physical engines are deterministic. We select three environments and construct the offline RL tasks, i.e., Halfcheetah-v3, Walker2d-v3, and Hopper-v3. The subtle difference is that we augment the observation space with one dimension to record the position. Because part of these three environments' reward function is the distance moved forward, adding the location information simplifies the reward calculation for the current step. We have also found the impact of this position information on training policy can be ignored.

### IB 

The industrial benchmark (IB) is a reinforcement learning benchmark environment, which aims to simulate the characteristics presented in various industrial control tasks, such as wind or gas turbines, chemical reactors. It includes issues commonly encountered in real-world industrial environments, such as high-dimensional continuous states and action spaces, delayed rewards, complex noise patterns, and high stochasticity of multiple reactive targets. We have also augmented the original industrial benchmark environment by adding two dimensions of the system states to the observation space to calculate instant reward for each step. Since the industrial benchmark environment itself is a high-dimensional and highly stochastic environment, no explicit noise is added to the actions when sampling data on this environment.

### FinRL

The FinRL environment provides a way to build a trading simulator that replicates the real stock market and provides back testing support with important market frictions such as transaction costs, market liquidity, and investor risk aversion. In the Finance environment, one trade can be made per trading day for the stocks in the pool. The reward function is the difference of the total asset value between the end of the day and the previous day. The environment evolves itself as time elapses.

### CityLearn

The CityLearn environment is an OpenAI Gym-like environment that reshapes the aggregation curve of electricity demand by controlling energy storage in different types of buildings. High electricity demand raises the price of electricity and the overall cost of the distribution network. Flattening, smoothing, and narrowing the electricity demand curve help to reduce the operating and capital costs of generation, transmission, and distribution. The goal of optimization is to coordinate the control of domestic hot water and chilled water storage by the electricity consumers (i.e., buildings) to reshape the overall curve of electricity demand.