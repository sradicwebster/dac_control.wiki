A DAC process with a solid amine sorbent undergoes vacuum-pressure temperature swing adsorption (VTSA) cycles whereby a single unit periodically is loaded and regenerated. During adsorption the sorbent is contacted with air at ambient conditions and CO<sub>2</sub> (as well as H<sub>2</sub>O) adsorbes to the sorbent surface. The sorbent is regenerated at vacuum pressures (20 - 400 mbar) at 80 - 120 $\degree C$ where the gases desorb from the sorbent.

Table 1: Adsorption process conditions.

| $T$ | $p$ | $C_{CO_2}$ | $RH$ | 
| - | - | - | - |
| $283\ K$ | $1.02\ bar$ | $412\ ppm$ | $80\ \%$ | 

Table 2: Desorption process conditions.

| $T$ | $p$ |
| - | - |
$373\ K$ | $100\ mbar$ |

The modelling used and described is based on work by Sabatino et al [2021].

# Equilibrium loading

The selection of the sorbent is key for sizing and performance. Crucially the sorbent must meet minimum thermodynamic requirement of having a positive CO<sub>2</sub> cyclic working capacity (the difference between the equilibrium loading at adsorption and desorption conditions). Isotherm models provide equilibrium loadings $q^{eq}$ whose parameters are estimated using experimental adsorption data. 

## Carbon dioxide

For CO<sub>2</sub> adsorption a modified temperature-dependent Toth equation was used which has two terms to account for physisorption and chemisorption.

$$ q_{CO_2}^{eq} = \left[\frac{n_sbp}{(1+(bp)^t)^{1/t}}\right]_{chem} + \left[\frac{n_sbp}{(1+(bp)^t)^{1/t}}\right]_{phys} $$

where $n_s$, $b$ and $t$ are sorbent and temperature dependent parameters:

$$ n_s = n_{s0}\ \text{exp}\left[\mathcal{X}\left(1-\frac{T_0}{T}\right)\right] $$ 

$$ b = b_0\ \text{exp}\left[\frac{\Delta H}{RT_0}\left(\frac{T_0}{T}-1\right)\right] $$ 

$$ t = t_0+\alpha \left(1-\frac{T_0}{T}\right) $$ 

## Water

The Guggenheim-Anderson-de Boer (GAB) model was used to describe the adsorption of water:

$$ q_{H_2O}^{eq} = C_m \frac{C_G K_{ads} \frac{p_{H_2O}}{p_0}}{(1-K_{ads}\frac{p_{H_2O}}{p_0}) (1+(C_G-1)K_{ads}\frac{p_{H_2O}}{p_0})} $$

where $C_G$, $K_{ads}$ and $C_m$ are sorbent and temperature dependent parameters:

$$ C_G = C_{G0}\ \text{exp}\left(\frac{\Delta H_C}{RT_0}\right) $$

$$ K_{ads} = K_0\ \text{exp}\left(\frac{\Delta H_K}{RT_0}\right) $$

$$ C_m = C_{m,0}\ \text{exp}\left(\frac{\beta}{T} \right) $$

## Humidity

Water in the atmosphere interacts with CO<sub>2</sub> chemisorption adsorption and enhances the cyclic capacity at particular conditions. To capture this interaction an equivalent temperature $T_{eq}$ is used for the chemisorption part of the Toth equation given a relative humidity $RH$:

$$ T_{eq} = T - a\left(\frac{278}{T} \right)^b RH $$

where $a$ and $b$ are fixed parameters fitted from experimental data.

## Results

The Lewatit VP OC 106 sorbent gave the most promising equilibrium loadings for the given process conditions resulting in a working capacity of 2.14 mol CO<sub>2</sub> per kg sorbent.

Keep these tables?

Table 3: CO<sub>2</sub> equilibrium loadings (mol/kg sorbent)
| $q^{eq,ad}$ | $q^{eq,de}$ | 
| - | - |
| $2.16$ | $0.03$ | 

Table 4: H<sub>2</sub>O equilibrium loadings (mol/kg sorbent)
| $q^{eq,ad}$ | $q^{eq,de}$ |
| - | - |
| $10.40$ | $2.69$ |

# Kinetics

The  rate of adsorption and desorption is controlled by mass transfer via convection and diffusion of CO<sub>2</sub> and H<sub>2</sub>O from the bulk fluid to the sorbent. However, experimental data is limited so for this work simpler models are considered.

## Constant

Here we assume the a constant rate of adsorption is given by

$$\frac{dq}{dt}=\bar{q}$$

 when $q^{eq,ad}\le q \le q^{eq,de}$, else $\frac{dq}{dt}=0$.

## First order

Alternatively, the kinetics can be assumed to follow the linear driving force (LDF) model, as given by:

$$ \frac{dq}{dt} = k(q^{eq}-q)$$

where $k$ is the mass transfer coefficient (also known as the rate constant) which can be specified or inferred from a given time to reach 90% loading. 

# Unit sizing

Sizing of the individual DAC units will determine the capture rate and power requirements of the overall system. The annual capture rate for a given sorbent at set process conditions is determined by the amount of sorbent and cyclic process time. The power requirement arise from the air blower during adsorption and for heating and maintaining vacuum conditions during desorption. 

## Amount of sorbent

The amount of sorbent is determined from a specified cyclic capture rate $r_{CO_2}$ 

$$m_{sorb} = \frac{r_{CO_2}}{M_{CO_2}\ (q^{eq,ad}-q^{eq,de})}$$

where $M_{CO_2}=0.044009\ kg/mol$, the molecular weight of CO<sub>2</sub>.

## Constant power

A simple method is to assume the power requirement during adsorption and desorption is constant irrespective of the amount of CO<sub>2</sub> processes. This method requires the adsorption and desorption to be specified. However, this method does not take into account air contactor geometry, air flow rate or heat and vacuum requirements.

## Air blower

The air blower power requirement depends on the air flow rate and pressure drop. The air flow rate is calculated using the maximum adsorption rate $\bar{q}_{max}$ which depends on the kinetics. For constant adsorption rate $\bar{q}_{max}=\bar{q}$ and for first order kinetics $\bar{q}_{max}=k(q^{eq,ad}-q^{eq,de})$. The air flow rate is therefore given by

$$Q=\frac{\bar{q}_{max}\ M_{air}}{C_{CO_2}\ \rho_{air}}$$

where $M_{air}=0.02884\ kg/mol$, the molecular weights of air and $\rho_{air}$ is the density of air which is dependent on the temperature.

The pressure drop of the air contactor depends on the contactor geometry and configuration. As in the work by Sabatino et al [2021], the air contactor is modelled of consisting of plates of solid sorbent. The pressure drop can be calculated assuming these plates at like fixed bed reactors. The volume of the fixed beds $V_{fb}$ can be found using the calculated mass of sorbent as well as the known density and bulk factor. The flow area can be calculted by assuming a plate thickness $w$ such as $A_{flow}=\frac{V_p}{w}$. The particle air velocity is given by

$$v_p=\frac{Q}{A_{flow}}$$

The pressure drop $\Delta P$ is given as

$$ \Delta P = \frac{f \rho_{air} v_p^2 L}{d_{sorb}} $$

where $f$ is the friction factor which is depend on the Reynold number and $d_{sorb}$ is the sorbent particle diameter.

The fan power which is constant during adsorption is given by:

$$ P_{ad} = \frac{\Delta P\ Q}{\eta_{fan}} $$

where $\eta_{fan}$ is the blower efficiency.

## Heat requirement

The sorbent regeneration process involves maintaining a vacuum and heating the filter to desorb the CO<sub>2</sub>. The heating requirements involve the heat of reaction for CO<sub>2</sub> and H<sub>2</sub>O as well as sensible heats of the skeleton, sorbent and adsorbed components.

$$ E_{reac,i} = \frac{\Delta H_i\ \Delta q_i}{M_i}\quad \text{where}\ i=CO_2,H_2O $$

$$ E_{sens,i} = c_{p,i}\ m_i\ (T_{de}-T_{ad})\quad \text{where}\ i=CO_2,\text{skel,sorb} $$

$$ E_{sens,H_2O} =  m_{H_2O} [c_{p,water}\ (T_{sat}-T_{ad})+c_{p,steam}\ (T_{de}-T_{sat})] $$

An assumption in the model is that no desorption occurs until the desorption temperature is reached. The power required to draw and maintain a vacuum was assumed negligible compared to the heating energy and therefore not considered.
