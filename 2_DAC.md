A DAC process with a solid amine sorbent undergoes vacuum-pressure temperature swing adsorption (VTSA) cycles whereby a single unit periodically is loaded and regenerated. During adsorption the sorbent is contacted with air at ambient conditions and CO<sub>2</sub> (as well as H<sub>2</sub>O) adsorbes to the sorbent surface. The sorbent is regenerated at vacuum pressures (20 - 400 mbar) at 80 - 120 $\degree C$ where the gases desorb from the sorbent.

Adsorption process conditions

| $T$ | $p$ | $C_{CO_2}$ | $RH$ | 
| - | - | - | - |
| $283\ K$ | $1.02\ bar$ | $412\ ppm$ | $80\ \%$ | 

Desorption process conditions

| $T$ | $p$ |
| - | - |
$373\ K$ | $100\ mbar$ |

# Equilibrium loading

The selection of the sorbent is key for sizing and performance. Crucially the sorbent must meet minimum thermodynamic requirement of having a positive CO<sub>2</sub> cyclic working capacity (the difference between the equilibrium loading at adsorption and desorption conditions). Equilibrium loadings $q^{eq}$ are found from isotherm models whose parameters are found by fitting to experimental adsorption data. 

## Carbon dioxide

For CO<sub>2</sub> adsorption a modified temperature-dependent Toth equation [Elfving et al] was used which has two terms to account for physisorption and chemisorption.

$$ q_{CO_2}^{eq} = \left[\frac{n_sbp}{(1+(bp)^t)^{1/t}}\right]_{chem} + \left[\frac{n_sbp}{(1+(bp)^t)^{1/t}}\right]_{phys} $$

where $n_s$, $b$ and $t$ are temperature dependent parameters:

$$ n_s = n_{s0}\ \text{exp}\left[\mathcal{X}\left(1-\frac{T_0}{T}\right)\right] $$ 

$$ b = b_0\ \text{exp}\left[\frac{\Delta H}{RT_0}\left(\frac{T_0}{T}-1\right)\right] $$ 

$$ t = t_0+\alpha \left(1-\frac{T_0}{T}\right) $$ 

## Water

The Guggenheim-Anderson-de Boer (GAB) model was used to describe the adsorption of water:

$$ q_{H_2O}^{eq} = C_m \frac{C_G K_{ads} \frac{p_{H_2O}}{p_0}}{(1-K_{ads}\frac{p_{H_2O}}{p_0}) (1+(C_G-1)K_{ads}\frac{p_{H_2O}}{p_0})} $$

where $C_G$, $K_{ads}$ and $C_m$ are temperature dependent parameters:

$$ C_G = C_{G0}\ \text{exp}\left(\frac{\Delta H_C}{RT_0}\right) $$

$$ K_{ads} = K_0\ \text{exp}\left(\frac{\Delta H_K}{RT_0}\right) $$

$$ C_m = C_{m,0}\ \text{exp}\left(\frac{\beta}{T} \right) $$

## Humidity

Water in the atmosphere interacts with CO<sub>2</sub> chemisorption adsorption and enhances the cyclic capacity at particular conditions. To capture this iteration an equivalent temperature $T_{eq}$ is used for the chemisorption part of the Toth equation given a relative humidity:

$$ T_{eq} = T - a\left(\frac{278}{T} \right)^b RH $$

## Results

The Lewatit VP OC 106 sorbent gave the most promising equilibrium loadings for the given process conditions resulting in a working capacity of 2.14 mol CO<sub>2</sub> per kg sorbent.

CO<sub>2</sub> equilibrium loadings (mol/kg sorbent)
| $q^{eq,ad}$ | $q^{eq,de}$ | 
| - | - |
| $2.16$ | $0.03$ | 

H<sub>2</sub>O equilibrium loadings (mol/kg sorbent)
| $q^{eq,ad}$ | $q^{eq,de}$ |
| - | - |
| $10.40$ | $2.69$ |

# Kinetics

The  rate of adsorption and desorption is controlled by mass transfer via convection and diffusion of CO<sub>2</sub> and H<sub>2</sub>O from the bulk fluid to the sorbent.

## Constant

A constant rate of adsorption is given by $\frac{dq}{dt}=\bar{q}$ when $q^{eq,ad}\le q \le q^{eq,de}$.

## First order

Alternatively, the linear driving force (LDF) model is given by:

$$ \frac{dq}{dt} = k(q^{eq}-q)$$

where $k$ is the mass transfer coefficient which can be specified or inferred from a given time to reach 90% loading. 

# Unit sizing

Sizing of the individual DAC units will determine the capture rate and power requirements of the overall system. The annual capture rate for a given sorbent with a working capacity at a set process conditions is set by the amount of sorbent and cyclic process time. The cyclic process time is in tern determined by the mass transfer limited kinetics whereas different methods to determine the amount of sorbent are discussed below.

## Simple sizing

The simple sizing method implemented relies on specifying a desired cyclic capture rate $r_{CO_2}$ to determine the amount of sorbent as well as adsorption and desorption power requirements ($P_{ad},P_{de}$). The mass of sorbent is found from:

$$m_{sorb} = \frac{r_{CO_2}}{M_{CO_2}\ (q^{eq,ad}-q^{eq,de})}$$

where $M_{CO_2}=0.044009\ kg/mol$, the molecular weight of CO<sub>2</sub>.

|  $r_{CO_2}$ | $P_{ad}$ | $P_{de}$ | $m_{sorb}$ |
| - | - | - | - |
| $1823\ kg$ | $2000\ kW$ | $8000\ kW$| ??? |

However, this method does not take into account air contactor geometry, air flow rate or heat and vacuum requirements.

## Complex sizing

This method determines the amount of sorbent by considering the air flow rate through the contactor and the maximum adsorption rate given by the kinetics. The air flow rate $Q$ through a unit is calculated from the contactor geometry and specifying the face velocity $v$. The air contactor geometry is based on work by Sabatino et al (2021) who adopted the design described in Climeworks' patents (ref). The geometry resembles an air ventilation system with plates of honeycomb adsorption filters whereby sorbent is fixed on a skeleton with circular cells.

| Volume $V_{cont}$ | Void fraction $\epsilon$ | Cell inner radius $r_i$ | Cell outer radius $r_o$ | Cell length $l$ |
| - | - | - | - | - | 
| $112.5\ m^3$ | $0.6$ | $5\ mm$ | $5.05\ mm$ | $50\ mm$ |

The volume of the skeleton is given by:

$$V_{skel} = \frac{\pi (r_o-r_i)^2 l}{\eta}$$

where $\eta=\frac{3^{0.5}\pi}{6}$ the packing density of circles in a hexagonal packing arrangement.

Assuming the sorbent particles, with diameter $d_{sorb}$, line the skeleton one particle thick, the volume of sorbent is given by:

$$V_{sorb}=\pi (r_i-d_{sorb})^2 l$$

The number of cells is given by:

$$n_{cell}=\frac{(1-\epsilon)\ V_{cont}}{V_{skel}+V_{sorb}}$$

The area for flow is:

$$A=2\pi\ (r_i-d_{sorb})\ n_{cell}$$

The flow rate is therefore:

$$Q = vA$$

The mass of sorbent is found using the required air flow rate per unit mass of sorbent at the maximum absorption rate $Q_{req}$.

$$m_{sorb} = \frac{Q}{Q_{req}}$$

$$Q_{req}=\frac{\bar{q}_{max}\ \rho_{air}}{C_{CO_2}\ M_{air}}$$

where $\rho_{air}=f(T,p)$ is the density of air, $M_{air}=0.02884\ kg/mol$ the molecular weight of air and $\bar{q}_{max}$ is the maximum adsorption rate of CO<sub>2</sub> per unit mass of sorbent which is dependent on the kinetics. For constant adsorption rate $\bar{q}_{max}=\bar{q}$ and for first order kinetics $\bar{q}_{max}=k(q^{eq,ad}-q^{eq,de})$.

| $Q$ | $m_{sorb}$ |
| - | - |
| ?? | ?? | 

The air blower was sized by estimating the pressure drop in honeycomb adsorption filters as proposed by Zhang et al (2021). The proposed method uses friction factors $f$ based on fixed bed reactor modelling. 

$$ \Delta P = \frac{f \rho_{air} v^2 L}{d_{sorb}} $$

$$ f=\alpha\ Re^{-0.5}\ (1-\epsilon_{AF})\epsilon_{AF}^m\ \left(\frac{2r_i}{d_{sorb}}\right)^{n_1}\ \left(\frac{l}{d_{sorb}}\right)^{n_2} $$



where $m = 1.6$, $n_1 = − 0.2$ and $n_2 = 0.05$ for adsorption filters with an aluminum skeleton, $\epsilon_{AF}$ is the filter void fraction and 

$$ Re = \frac{\rho_{air}\ v\ d_{sorb}}{\mu} $$

The air blower is then sized using:

$$ P_{ad} = \frac{\Delta P\ Q}{\eta_{fan}} $$

where $\eta_{fan}$ is the blower efficiency.

The sorbent regeneration process involves maintaining a vacuum and heating the filter to desorb the CO<sub>2</sub>. The heating requirements involve the heat of reaction for CO<sub>2</sub> and H<sub>2</sub>O as well as sensible heats of the skeleton, sorbent and adsorbed components.

$$ E_{de} = E_{reac} + E_{sens} $$

where 

$$ E_{reac,i} = \frac{\Delta H_i\ \Delta q_i}{M_i}\quad \text{where}\ i=CO_2,H_2O $$

$$ E_{sens,i} = c_{p,i}\ m_i\ (T_{de}-T_{ad})\quad \text{where}\ i=CO_2,\text{skel,sorb} $$

$$ E_{sens,H_2O} =  m_{H_2O} [c_{p,water}\ (T_{sat}-T_{ad})+c_{p,steam}\ (T_{de}-T_{sat})] $$

An assumption in the model is that no desorption occurs until the filter is at the desorption temperature.