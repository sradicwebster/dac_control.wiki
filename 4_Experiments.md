All the experiment parameters are in [configuration files](https://github.com/sradicwebster/dac_control/configs) which can be run with the default values or overridden in the command line.

# Modelling

The key modelling choices are the kinetics and unit sizing. The kinetics determined the rate of adsorption and desorption whilst the sizing determines the cyclic capacity as well as power requirements.

To run the experiments with all combination of kinetics and sizing using the loading rule-based controller for two DAC units, run `scripts/modelling.sh` or:

```zsh
python system_simulation.py +naming=[kinetics,sizing]
python system_simulation.py kinetics=first_order_t90 +naming=[kinetics,sizing]
python system_simulation.py sizing=detailed_linear +naming=[kinetics,sizing]
python system_simulation.py kinetics=first_order_t90 sizing=detailed_first_order +naming=[kinetics,sizing]
```

# Controllers

Using the first-order kinetics and detailed sizing for two DAC units, to compare the loading rule-based controller, MPC based on discrete CEM with constant and perform wind prediction, run `scripts/controllers.sh` or:

```zsh
python system_simulation.py kinetics=first_order_t90 sizing=detailed_first_order +naming=[controller]
python system_simulation.py kinetics=first_order_t90 sizing=detailed_first_order +wind_max_only=True +naming=[controller,wind_max_only]
python system_simulation.py kinetics=first_order_t90 sizing=detailed_first_order controller=cem +dynamics_model=constant_wind +naming=[controller]
python system_simulation.py kinetics=first_order_t90 sizing=detailed_first_order controller=cem +dynamics_model=known_wind +naming=[controller]
```

The unit cycling rule-based controller is considered below when increasing the number of DAC unit from two. The RL controllers require training before comparison with the other controller, to train run:

```zsh
python train_rl_agent.py controller=ppo +naming=[controller]
python system_simulation.py controller=ppo +controller.wandb_name=PPO
```

## Hyperparameter optimisation

W&B sweeps can be used to optimise the parameters of the controllers. To perform a grid search on the rule limits and 10 iterations of Bayesian optimisation for CEM parameters, run:

```zsh
python sweep.py rule_limits_grid
python sweep.py cem_params_bo --count=10
```

The sweeps can be parallised by specifying the number of processes argument, for example:

```zsh
python python sweep.py rule_limits_grid --num_proc=4
```

## Desorption penalty

The objective function for the MPC and RL controllers above only consist of the amount of CO<sub>2</sub> adsorbed. The sorbent is regenerated when the wind power is sufficient with the average loading kept lower than the rule-based controller. By keeping the sorbent loading low, the process is able to continue by adsorbing during low wind power stages resulting in an overall higher throughput rate of CO<sub>2</sub>. However, this regular desorption may not be desirable and longer cycles can be promoted by penalising the start of a desorption in the objective function. To perform a sweep over different desorption penalties, run:

```zsh
python sweep.py cem_desorb_pen
python sweep.py ppo_desorb_pen
```

# Sizing and scaling

An important consideration is the sizing of the individual DAC units and the battery as well as scaling the number of units with different control modes. The maximum wind power is a set constant according to the turbine design. The CO2 capture rate can be maximised by increasing the size and number of DAC units and battery capacity but this results in higher capital costs. Without considering a full costing estimate and performing meta-optimisation over the sizing, the experiments here intend to indicate the diminishing returns which occurs with scaling.

## DAC unit sizing
By specifying a higher cyclic capacity during unit sizing will results in a greater amount of sorbent as well as adsorption and desorption power requirements. This increases the CO<sub>2</sub> rate up to a point whereby the power requirements are too large for the wind turbine. This can be demonstrated by running:

```zsh
python sweep.py unit_sizing
```

## Battery sizing
Increasing the battery capacity allows the units to keep running when wind power is low. However, battery is recharged by the excess power from the wind turbine and therefore over-sizing will have little effect on the CO2 rate.

```zsh
python sweep.py battery_capacity
```

## Number of units scaling
Increasing the number of unit whilst keeping the overall cyclic capacity the same increases the complexity of the controller but allows more fine control. 

```zsh
python sweep.py num_units
```