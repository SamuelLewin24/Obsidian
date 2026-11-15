# **I; Thermodynamics** *

# **II; Electric Force, Field, and Potential** *
# **III; Circuits**
---
## <u>Summary:</u>

## <u>Current, Resistance, and Ohm’s Law</u>

#### **Electric current (I)**, is the rate for which charge flows through the cross-sectional area of a conductor 
$$I = \frac{\Delta Q}{\Delta t}$$
Conventional current flows from high to low potential. The SI unit is the ampere
$$(1  A=1  C/s)$$
#### **Ohm's Law** relates the potential difference across a capacitor to the current flowing through it
$$\Delta V=IR$$
* ∆V (voltage drop) is the **electric potential energy lost** per unit charge as charges move across the resistor.
	* ∆V is the change in current across a the whole circuit, if a battery has 50V, then it gradually shifts from 50V to 0V by the end of the circuit, this is the ∆V
* An ideal battery serves as a **constant Voltage source** not a constant current source
	* When under constant power from an ideal battery ∆V=0, so current (I) and resistance (R) are inversely proportional

#### The **Resistance** of uniform conductor depends on it's geometry and material:
$$R = \frac{\rho L}{A}$$
$$\rho \text{ is the resistance of a specific material, it is a material property and will not be solved for but will be given}$$   $$L \text{ is the Length of the specific conductor's geometry}$$ $$ A \text{ is the cross-sectional area of the conductor (ex: area of circle for a cyllinder)}$$


## <u>EMF Sources</u>

#### **Quick Concept:**
* an EMF source (**electromotive force source**) is any device that converts non-electrical energy into electrical energy to create and maintain an electric potential difference (voltage) across its terminals
* EMF is not a force, but the potential difference across two terminals

- In an electric circuit, charges naturally move from regions of high potential energy to low potential energy (like water flowing downhill through resistors).
- To keep current flowing continuously in a closed loop, something must “pump” charges back up from the low-potential terminal to the high-potential terminal against the internal electric field: $$\mathcal{E} = \frac{W_{\text{non-elec}}}{q}​$$ $$\mathcal{E}\text{ is the EMF (in volts, V)}​$$$$W_\text{non-elec}\text{ is the work done by the non-electrical mechanism (in joules, J)}$$ $$\text{q is the charge moved (in coulombs, C)}$$ * The EMF represents the **maximum work done per unit charge** by the source.

#### **Examples:**
| Source                        | Energy Conversion                           | Mechanism                                                                                        |
| ----------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Chemical Battery          | Chemical energy to Electrical energy        | Electrochemical redox reactions separate positive and negative ions.                             |
| Electric Generator        | Mechanical energy to Electrical energy      | Rotating a coil through a magnetic field induces an EMF via Faraday’s Law.                       |
| Solar / Photovoltaic Cell | Light energy (radiant) to Electrical energy | Photons knock electrons free in a semiconductor junction.                                        |
| Thermocouple                | Thermal energy to Electrical energy         | A temperature difference between two different metals produces a small voltage (Seebeck effect). |

#### **EMF vs Terminal Voltage** ($\mathcal{E}$ vs V)**:**
A key distinction in circuit analysis is between the source’s **ideal EMF** and its **actual output voltage**:

- **Ideal EMF** ($\mathcal{E}$): The theoretical open-circuit voltage when **no current** is drawn (I=0I = 0I=0).
- **Real Battery** (with internal resistance $r$): Real materials inside the source resist the flow of charge. When current $I$ flows out of the battery, there is an internal voltage drop $IR$:

$$V_{\text{terminal}} = \mathcal{E} - I r$$

- When the circuit is **open** (I=0I = 0I=0): $V_{\text{terminal}} = \mathcal{E}$
- When the circuit is **closed** (I>0I > 0I>0): $V_{\text{terminal}} < \mathcal{E}$

## <u>Series and Parallel Resistors</u>

Resistors in **series** share the exact same amount of current, so the voltage drop (∆V) increases

$$R_{\text{eq}} = R_1 + R_2 + R_3 + \cdots$$

Resistors in **parallel** share the same Voltage, so the currents add
$$\frac{1}{R_{\text{eq}}} = \frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3} + \cdots$$
* For 2 resistors in paralel a useful shortcut is: $$R_{\text{eq}} = \frac{R_1 R_2}{R_1 + R_2}$$
#### **Pro Tip:** Always try to simplify circuits into series and parallel groups and then work outwards 

## <u>Kirchhoff’s Laws</u>

#### **Junction rule (KCL):**
- At any node, the amount of current entering must equal the amount of current exiting $$\sum I_{\text{in}} = \sum I_{\text{out}}$$ * This is due to the conservation of charge

#### **Loop Rule (KVL):**
- Around any closed loop, the sum of potential differences is zero: $$\sum \Delta V = 0$$ * This is due to the conservation of energy

	**When traversing a Loop:**
	- Crossing a resistor in the direction of current: $\Delta V = -IR$
	- Crossing a resistor against the current: $\Delta V = +IR$
	- Crossing an EMF source from − to +: $\Delta V = +\varepsilon$
	- Crossing an EMF source from + to −: $\Delta V = -\varepsilon$

![[Pasted image 20261112114857.png]]

## <u>Capacitors in circuits</u>

Capacitors in **Parallel** share the same voltage, so capacitance doubles $$C_{\text{eq}} = C_1 + C_2 + C_3 + \cdots$$
Capacitors in **Series** share the same current so the reciprocals add $$\frac{1}{C_{\text{eq}}} = \frac{1}{C_1} + \frac{1}{C_2} + \frac{1}{C_3} + \cdots$$
![[Pasted image 20261112115111.png]]


## <u>Power in Circuits</u> 

* The Electrical power (in watts, W) delivered to circuit or circuit element is: $$P = IV$$ * (For a resistor you can substitute Ohm's Law and get; $P = IV = I^2 R = \frac{V^2}{R}​$)

- Choose the form that matches the quantities you know;
	- Power is measured in watts ($\text{W}$). The total power supplied by a battery is $P = I\varepsilon$, while the power dissipated internally is $P_{\text{internal}} = I^2 r$

## Ammeters, Voltmeters, and Circuit Measurement

- An **ammeter** measures current and must be connected in series. It has very low internal resistance so it does not significantly reduce the current being measured.
	- cannot be connected in parallel without risking damage to it
- A **voltmeter** measures potential difference and must be connected in parallel across the component of interest. It has very high internal resistance so it draws negligible current.
	- cannot be connected in series without making any readings negligible


RC circuits https://www.youtube.com/watch?v=PLQrPqYlPmI
RL circuits https://www.youtube.com/watch?v=RR0sQeDAxgk
Capacitors https://www.youtube.com/watch?v=BimpNou0orc

---
# **IV; Magnetism and Electromagnetism** *
# **V; Geometric Optics** *
# **VI; Waves, Sound, and Physical Optics** *
# **VII; Modern Physics** *