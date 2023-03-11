To run the experiments with different models (as defined in the configuration files):

```zsh
bash scripts/modelling.sh
```

Controller experiments:

```zsh
bash scripts/controllers.sh
```

RL

```zsh
python train_rl_agent.py controller=ppo wind.file="wind_power_train"
python system_simulation.py controller=ppo +controller.wandb_name=WANDB_NAME
```

Hyperparameter optimisation

```zsh
python sweep.py rule_limits
python sweep.py cem_params
```

Desorption penalty

```zsh
python sweep.py cem_desorb_pen
python sweep.py ppo_desorb_pen
```

Sizing and scaling

```zsh
python sweep.py battery_capacity
python sweep.py num_units
```