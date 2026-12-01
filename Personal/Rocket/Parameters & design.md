---
tags: [rocket, design, parameters]
---

# Parameters & design

100 lbf pressure-fed liquid motor: **N2O (liquid feed) / ethanol**, pintle injector, ablative-lined chamber, film cooling planned. Everything below is first-pass hand calculation and should be validated in RPA or CEA and by cold flow before committing to hardware.

> [!warning] Corrected numbers
> The first pass used an ideal thrust coefficient of 1.4. Recomputing from the isentropic formula at Pc/Pa = 8.5 and γ = 1.2 gives **1.23**. The delivered Cf drops to 1.17 and Isp to about 155 s, so the throat, flow rates, orifice areas and annulus gap all grew by roughly 10-15% versus the earlier numbers. This document uses the corrected values.

## 1. Design point and assumptions

| Item                 | Value               | Notes                                          |
| -------------------- | ------------------- | ---------------------------------------------- |
| Thrust F             | 444.8 N (100 lbf)   | requirement                                    |
| Chamber pressure Pc  | 0.862 MPa (125 psi) | requirement                                    |
| Ambient Pa           | 14.7 psi            | sea-level optimized                            |
| O/F                  | 3.3                 | fuel-rich of max-Isp (~4-5) for thermal margin |
| Burn time            | 6 s                 |                                                |
| γ                    | ~1.2                | assumed                                        |
| C* theoretical       | ~1500 m/s           | estimate, not a CEA run                        |
| C* efficiency        | 0.87                | first hand-built injector                      |
| Nozzle efficiency    | 0.95                |                                                |
| Cd, drilled holes    | 0.7                 |                                                |
| Cd, machined annulus | 0.8                 | uncertain, range 0.6-0.85                      |

## 2. Performance and mass flow

$$C^* = 0.87 \times 1500 = 1305\ \text{m/s}$$

$$C_{f,ideal} = \sqrt{\frac{2\gamma^2}{\gamma-1}\left(\frac{2}{\gamma+1}\right)^{\frac{\gamma+1}{\gamma-1}}\left[1-\left(\frac{P_e}{P_c}\right)^{\frac{\gamma-1}{\gamma}}\right]}$$

$$I_{sp} = \frac{C^* C_f}{g_0}, \qquad \dot m = \frac{F}{I_{sp}\, g_0}$$

$$\dot m_{ox} = \dot m \frac{O/F}{1+O/F}, \qquad \dot m_{fuel} = \frac{\dot m}{1+O/F}$$

| Quantity | Value |
|---|---|
| Ideal Cf | 1.23 |
| Delivered Cf (x0.95) | 1.17 |
| Delivered Isp | ~155 s |
| Total mdot | 0.292 kg/s |
| N2O mdot | 0.224 kg/s |
| Ethanol mdot | 0.068 kg/s |

## 3. Nozzle and chamber

$$A_t = \frac{F}{C_f P_c}, \qquad d_t = 2\sqrt{\frac{A_t}{\pi}}$$

$$\frac{P_e}{P_c} = \left(1+\frac{\gamma-1}{2}M^2\right)^{-\frac{\gamma}{\gamma-1}}$$

$$\varepsilon = \frac{1}{M}\left[\frac{2}{\gamma+1}\left(1+\frac{\gamma-1}{2}M^2\right)\right]^{\frac{\gamma+1}{2(\gamma-1)}}$$

$$V_c = L^* A_t, \qquad CR = \frac{A_c}{A_t}, \qquad L_{cyl} = \frac{V_c}{A_c}$$

| Quantity | Value |
|---|---|
| Throat area | 4.41 cm² |
| Throat diameter | 23.7 mm |
| Exit Mach | 2.07 |
| Expansion ratio | ~2.04 |
| Exit diameter | 33.9 mm |
| Nozzle type | short conical or minimum-length bell (keep eps under ~3-4 at this Pc to avoid separation) |

**Chamber options** (cylinder lengths ignore the convergent section volume, so real cylinder is slightly shorter):

| Bore | Ac | CR | L* = 0.75 m (Vc 331 cm³) | L* = 1.0 m (Vc 441 cm³) |
|---|---|---|---|---|
| 50 mm | 19.6 cm² | 4.45 | 169 mm | 225 mm |
| 60 mm | 28.3 cm² | 6.4 | 117 mm | 156 mm |

Leaning toward a 60 mm bore for injector-face room and a shorter chamber. L* = 0.75 m is the working value, since film cooling and a new pintle both argue against going lower on a first build. L* is a volume-over-area parameter, not the physical chamber length.

## 4. Propellant quantities (6 s)

| | Mass | Liquid volume | Tank |
|---|---|---|---|
| N2O | 1.34 kg | ~1.7 L | 2.5-3 L (30-40% ullage) |
| Ethanol | 0.41 kg | ~0.52 L | 0.8-1 L |

Densities used: N2O liquid 786 kg/m³, ethanol 789 kg/m³. GN2 pressurant bottle 0.5-1 L water volume, 3000+ psi rated.

## 5. Pressure budget

| Item | Value |
|---|---|
| Ox ΔP at burn start | ~40 psi (276 kPa), ~32% of Pc, front-loaded for blowdown sag |
| Fuel ΔP | ~28 psi (193 kPa), ~22% of Pc |
| Ox feed at injector | at least 165 psi |
| Fuel feed at injector | ~153 psi |
| Ethanol regulator setpoint | ~155 psi |

Feed pressure = Pc + injector ΔP + line losses. The N2O side is pure blowdown at roughly 750 psi tank pressure at 20 C, and vapor pressure rises sharply with temperature (about 970 psi at 30 C). Keep the N2O liquid up to the injector face.

## 6. Injector (pintle)

Architecture: **N2O central through the pintle (radial holes), ethanol annular (axial sheet)**, so the fuel sheet wets the wall for film cooling.

$$A = \frac{\dot m}{C_d\sqrt{2\rho\,\Delta P}}$$

| Quantity | Value |
|---|---|
| N2O total orifice area (Cd 0.7) | ~15.4 mm² |
| N2O radial holes | 12 x 1.28 mm |
| Fuel annulus area | 4.86 mm² (Cd 0.8) or 5.55 mm² (Cd 0.7) |
| Annular gap at dp = 12 mm | 0.129 mm (Cd 0.8) / 0.147 mm (Cd 0.7) |
| Sleeve ID | 12 mm + 2 x gap, about 12.26 mm (Cd 0.8) |
| Skirt length | 10-20 x gap, about 1.3-2.6 mm; start at 2 mm |
| Ox jet velocity | ~26.5 m/s |
| Fuel jet velocity | ~22.1 m/s |
| Momentum flux ox / fuel | ~5.9 N / ~1.5 N, ratio ~4 |

$$t_{gap} = \frac{A_{annulus}}{\pi\, d_p}, \qquad v = \sqrt{\frac{2\Delta P}{\rho}}$$

Notes:
- The ox/fuel momentum ratio of about 4 is above the usual pintle target (roughly 1-3). The radial spray may be wide and could reach the wall, so this needs a closer look.
- Real N2O flow through the holes is two-phase and likely higher than the incompressible equation predicts (Dyer/Waxman). Drill slightly small and open up from cold-flow data.
- Hold the **gap** as the functional dimension on the drawing (post OD against sleeve ID), not two independent diameters.
- Skirt length is the main cold-flow tuning variable. The pintle is removable so different lengths can be swapped in.

**Pintle body geometry**

| Feature | Value |
|---|---|
| Post OD | 12.00 mm |
| Internal ox bore | 7 mm ID (2.5 mm wall) |
| OD at the rear port | 15.875 mm |
| Shoulder | 32 mm diameter, hard stop against the backplate |
| Mounting | threads through the backplate, clamped against the shoulder |
| Rear N2O port | 1/8" NPT, 8 mm deep |

## 7. Chamber structure and liner

$$t = \frac{P\, r}{\sigma_{allow}}$$

| Quantity | Value |
|---|---|
| Wall material | 304 stainless (yield ~215 MPa) for the first build |
| Burst design pressure | 4.5 x Pc, about 3.9 MPa |
| Allowable stress | 1/2 yield |
| Minimum wall from stress | 0.94 mm |
| Practical wall | 3-4 mm (set by thermal margin and buildability) |
| Liner | paper- or canvas-phenolic, 3-6 mm, thicker at the injector end |
| Liner char rate | ~0.1-0.3 mm/s (rough) |
| Cooling | ablative plus fuel film cooling (not yet sized) |

Aluminum injector plates and a 3D-printed AlSi10Mg nozzle body are in the current CAD. Cold-flow parts can be stainless, but the flow features (annulus, radial holes) should be CNC-machined, not printed.

## 8. Plates, joint loads and fasteners

| Quantity | Equation | Value |
|---|---|---|
| Joint separating force | Pc x A_seal | ~2.9 kN at a ~65 mm seal; x4.5 gives about 13 kN |
| Flat-plate bending (clamped) | 3PR²/(4t²) | 108 MPa at burst, ~23 MPa nominal (R = 30 mm, t = 5 mm) |
| Plate thickness | | 5 mm baseline, 6-8 mm preferred around grooves and bosses |
| Pintle post wall hoop stress | P·r/t | ~1.6 MPa |

**Fasteners**
- Main clamp screws: M8, grade 12.9 socket head (DIN 912), clearance holes 9 mm in the clamped plates, tapped (6.8 mm drill) only in the last part, or studs and nuts.
- Earlier M6 8.8 check: stress area 20.1 mm² x 660 MPa x 50% is about 6.6 kN per bolt.
- Dowel pins: 3-4 mm, two per joint, placed asymmetrically outside the bolt circle. Press fit in the fixed part, slip fit in the removable part. Hardened steel or 316 stainless.

## 9. O-ring seals (Marco chart, AS568)

| Seal | Dash | Notes |
|---|---|---|
| Outer chamber face seal | -230 (0.139" section, ring ID 2.484" / 63.09 mm) | groove ID 65.022 mm, about 3.1% stretch |
| Inner ox/fuel isolation face seal | -227 (0.139" section, ring ID 2.109" / 53.57 mm) | groove ID 54.158 mm, about 1.1% stretch |
| Pintle head OD seal | -111 (0.103" section, ring ID 0.424") | gland D 0.463" (11.76 mm), bore E 0.625" (15.875 mm) |

- Material: Viton (FKM), not silicone (poor with ethanol and N2O).
- Estimated face-seal groove for 0.139" ring: width about 4.6-4.9 mm, depth about 2.6-2.8 mm. **These are estimates and still need checking against a static face-seal gland chart.**
- Surface finish Ra 32 or better for liquids.

## 10. Feed lines and ports

| Item | Value |
|---|---|
| N2O line | 3/8" tube (AN6), real ID ~7.7-8.1 mm, ~6 m/s |
| Ethanol line | 1/4" tube (AN4), real ID ~4.6 mm, ~5 m/s (estimate) |
| Pintle bore / 1/8" NPT port | ~7-8 m/s |
| Port threads | female NPT tapped into the body, male NPT x male AN adapters |
| NPT depth | 1/8" NPT full engagement ~6.7 mm, use 8 mm; 1/4" NPT ~9.4 mm |

$$v = \frac{\dot m}{\rho A}$$

Each small restriction costs roughly 3-4 psi of the 40 psi ox ΔP. Going to ~4 m/s would need roughly a 1/2" (AN8) line. Check the through-bore of whichever NPT-to-AN adapter is purchased.

## 11. Materials and procurement

- Plates and bodies: aluminum (lighter than titanium) for a first build; stainless chamber shell.
- Titanium is not recommended: not lighter than aluminum in these parts, ignition risk near an oxidizer, galling, cost. If used at all, keep it out of anything N2O touches.
- Declare imported 3D prints honestly (material, process, real value). Buy fasteners, O-rings, dowels and fittings domestically.

## 12. Open items

- Validate C*, Isp and ε in RPA or CEA.
- Film cooling sizing (flow fraction, hole pattern).
- Pintle momentum ratio and spray cone check against the 60 mm bore.
- Static face-seal gland dimensions for -227 and -230.
- Ethanol-side port size and adapter bore.
- Nozzle attachment method, ignition system, test stand and instrumentation, safety and site review.
- Cold flow to measure real Cd and flow split before any hot fire.

## 13. Change log

- Recomputed Cf (1.4 to 1.23 ideal), which shifted Isp, mdot, At, orifice areas and gap.
- Corrected the -227 and -230 O-ring IDs against the Marco chart.
- Corrected line and port bores (3/8" tube and 1/8" NPT are smaller than first assumed).
