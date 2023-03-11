During simulation the controllers set the mode of each for the next time step. The modes are:
- Desorption
- Adsorption with fan at rated power
- Adsorption with no fan (reduced rate)

The system state which can be used by the controllers to determine the next action is:
- Current wind power
- Battery state of charge
- Sorbent loading per each DAC unit
- Current mode of each DAC unit

The system simulator takes the controller action and steps forward one time step. If the total DAC power requirement is higher than the available power (from wind energy and the battery) then the unit modes are altered (by initially turning off the fans and then stopping desorption if required) until the power balance is satisfied. The new battery SOC and sorbent loadings are returned for the next controller action.

# Sorbent loading

The baseline controller is a rule based controller based on the sorbent loading. The designer sets the high limit to start desorption and the low loading limit to restart adsorption, as a fraction of the maximum capacity

| Parameter | Default value | Description |
| - | - | - |
| Loading low | 0.1 | Fraction of maximum loading to start adsorption. |
| Loading high | 0.9 | Fraction of maximum loading to start desorption. |

# Unit cycling

This rule based controller is inspired by Climeworks who operate their DAC by cycling through the units with one desorption whilst all the others are adsorbing. 

| Parameter | Default value | Description |
| - | - | - |
| Regenration time | 30 | Minimum time in minutes for desorption  |
| Max steps | 6 | The maximum number of steps for a unit to undergo for a full cycle (adsorption and desorption). This only matters when the number of units > max cycles in which case the additional units will follow the same control sequence as an existing unit. |

# Discrete CEM

