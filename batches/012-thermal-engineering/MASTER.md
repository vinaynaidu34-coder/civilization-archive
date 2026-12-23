# Batch 012 — Thermal Engineering, Heat Transfer and Industrial Process Systems

**Batch ID:** ICA-BATCH-012  
**Chapters:** 156–159  
**Authorship/provenance:** RECONSTRUCTED — NEW-AUTHORED MATERIAL (2026-12-23). This batch is not recovered historical text and is not part of Recovery Edition 1.2.1.  
**Status:** TEXT MASTER COMMITTED; technical/editorial review pending; standalone and cumulative PDFs not generated or verified.

## Scope and learning outcomes

This batch develops an engineering framework for industrial thermal systems: energy balances, heat-transfer mechanisms, heat exchangers, steam and combustion systems, waste-heat recovery, thermal storage, electrification and process integration. It assumes basic algebra, units, introductory thermodynamics and familiarity with mass and energy conservation.

The governing design discipline is to define the process boundary, establish a measured baseline, close mass and energy balances, identify constraints and hazards, compare alternatives on a common basis, and verify performance after implementation. A nominal efficiency improvement is not sufficient if it degrades product quality, reliability, emissions, water use or worker safety.

---

# Chapter 156 — Industrial Thermal-System Analysis and Heat-Transfer Design

## 156.1 System boundary and energy accounting

A thermal system may include fuel or electricity supply, burners or heaters, heat-transfer surfaces, process vessels, fluid loops, insulation, controls, exhaust, cooling and heat rejection. Define the boundary before calculating performance. Record operating mode, throughput, product specification, ambient conditions, start-up/shutdown behavior and whether the system is steady or transient.

For a steady-flow control volume, a useful engineering form of the first-law balance is:

\[
\dot Q-\dot W_s+\sum_{in}\dot m(h+V^2/2+gz)-\sum_{out}\dot m(h+V^2/2+gz)=0
\]

where heat and shaft work are positive into and out of the control volume according to the chosen sign convention. State that convention explicitly. For many low-velocity process streams, kinetic and potential energy changes are negligible, but this is an assumption to test rather than silently impose.

For a material heated without phase change:

\[
Q=m c_p (T_2-T_1)
\]

For an idealized phase change at approximately constant pressure:

\[
Q=m h_{fg}
\]

Actual duties may also include sensible heating of equipment, moisture evaporation, chemical reaction enthalpy, heat losses and variable heat capacity. Use temperature-dependent properties or enthalpy tables when the constant-property approximation is inadequate.

## 156.2 Modes of heat transfer

**Conduction** through a plane layer, under one-dimensional steady conditions and constant conductivity:

\[
\dot Q=kA\frac{T_1-T_2}{L}
\]

**Convection** at a surface:

\[
\dot Q=hA(T_s-T_\infty)
\]

The convection coefficient is not a universal material constant; it depends on geometry, flow regime, fluid properties and boundary conditions.

**Thermal radiation** between an idealized gray surface and a large surrounding enclosure:

\[
\dot Q=\epsilon\sigma A(T_s^4-T_{sur}^4)
\]

Temperatures in the radiation equation must be absolute (kelvin). Real enclosures may require view factors, participating-gas models and surface-to-surface exchange.

Thermal resistances in series can be added only when the geometry and heat-flow path justify the network approximation. For a plane wall, a simplified overall resistance can include convection films and wall conduction:

\[
R_{tot}=\frac{1}{h_i A}+\frac{L}{kA}+\frac{1}{h_o A}
\qquad
\dot Q=\frac{\Delta T}{R_{tot}}
\]

Cylindrical insulation requires the logarithmic radial conduction resistance, not the plane-wall expression.

## 156.3 Practical assessment procedure

1. Define the process boundary and functional output (for example, tonnes of product meeting specification).
2. Inventory heat sources, sinks, streams, equipment, controls and operating modes.
3. Collect calibrated measurements: mass/volume flow, inlet/outlet temperatures, pressure, fuel/electricity, humidity where relevant, exhaust composition and production rate.
4. Record instrument range, accuracy, calibration status, sampling interval and data gaps.
5. Close mass and energy balances. Report residuals and uncertainty rather than forcing closure by arbitrary adjustment.
6. Identify avoidable losses and process constraints before selecting equipment.
7. Compare options using useful heat delivered, total energy input, emissions, water, capital, operating cost, uptime and product quality.
8. Establish commissioning tests and a measurement-and-verification plan.

## 156.4 Dependencies and assumptions

Required inputs include reliable process data, fluid/material property data, equipment drawings, utility tariffs, emissions factors, operating schedules and product-quality limits. Energy balances are only as good as the boundary definition and measurements. Heat capacity, emissivity, fouling resistance and heat-transfer coefficients can vary with temperature, composition, age and operating state.

## 156.5 Failure modes and safeguards

Common analytical failures include mixing HHV and LHV fuel bases, confusing thermal efficiency with exergy efficiency, omitting standby losses, double-counting recovered heat, ignoring phase change, using gauge pressure as absolute pressure in property calculations, and extrapolating a short test to annual operation. Instrument drift, stratification, bypass leakage and poor sensor placement can invalidate a seemingly precise balance.

Safety review must address hot surfaces, fire, explosion, pressure, steam release, thermal expansion, combustion products, oxygen deficiency and stored thermal energy. Equipment-specific hazard analysis and approved operating procedures are mandatory. Maintenance isolation must follow the employer's energy-control program and applicable regulations; this chapter is not an operating or lockout procedure.

## 156.6 Uncertainty and limitations

Report measurement uncertainty, model-form uncertainty, property-data uncertainty and operating variability separately where possible. A balance residual is a diagnostic, not proof that omitted losses are zero. For preliminary screening, use ranges and sensitivity analysis; do not present a single deterministic payback as guaranteed.

---

# Chapter 157 — Heat Exchangers, Thermal-Fluid Loops, Fouling and Control

## 157.1 Heat-exchanger duty

For a two-stream exchanger, neglecting external heat loss and kinetic/potential effects:

\[
\dot Q_h=\dot m_h c_{p,h}(T_{h,in}-T_{h,out})
\]
\[
\dot Q_c=\dot m_c c_{p,c}(T_{c,out}-T_{c,in})
\]

The two duties should agree within measurement and model uncertainty. A material discrepancy may indicate heat loss, unmeasured bypass, phase change, sensor bias or an incorrect boundary.

For a conventional exchanger rating approximation:

\[
\dot Q=UA F\Delta T_{lm}
\]
\[
\Delta T_{lm}=\frac{\Delta T_1-\Delta T_2}{\ln(\Delta T_1/\Delta T_2)}
\]

The terminal temperature differences must match the exchanger flow arrangement. The correction factor F is geometry- and pass-arrangement-dependent; it is not automatically unity. LMTD sizing assumes an appropriate steady-state model and adequate property treatment. For strongly variable properties, phase change, complex networks or transient operation, use a validated rating method or simulation.

## 157.2 Illustrative calculation

Hot water flows at 2.0 kg/s and cools from 90°C to 60°C. With constant cp = 4.18 kJ/(kg·K):

\[
\dot Q_h=2.0\times4.18\times30=250.8\;kW
\]

Cold water flows at 1.5 kg/s and warms from 10°C to 50°C:

\[
\dot Q_c=1.5\times4.18\times40=250.8\;kW
\]

For counterflow, terminal differences are 40 K and 50 K; the LMTD is approximately 44.8 K. If F=1 solely for this illustrative counterflow case:

\[
UA\approx250.8/44.8=5.60\;kW/K
\]

This is a teaching example, not a mechanical design. It omits pressure drop, fouling allowance, wall resistance detail, corrosion, vibration, nozzle loads, materials, code requirements and design margins.

## 157.3 Thermal-fluid loops and control

A loop typically comprises a heat source, pump, piping, expansion accommodation, heat user, instrumentation, control valves, relief and protective devices. Hydraulic design must consider flow distribution, pressure drop, pump operating point, fluid viscosity, thermal expansion and minimum/maximum allowable temperatures.

Control objectives should be explicit: maintain outlet temperature, limit ramp rate, protect product quality, avoid thermal shock and keep equipment within pressure/temperature limits. Control-valve authority, sensor location, transport delay and actuator fail position affect stability. Interlocks and trips should be designed through a documented hazard and functional-safety process appropriate to the risk.

## 157.4 Fouling, degradation and diagnosis

Fouling adds thermal resistance and may increase pressure drop. Mechanisms include scaling, particulate deposition, corrosion products, biological growth and chemical reaction. A rising approach temperature, falling duty at comparable conditions, rising pressure drop or increased cleaning frequency can indicate degradation. Normalize comparisons for flow, inlet temperatures, load and fluid properties before concluding that performance has worsened.

Failure modes include tube leakage and cross-contamination, thermal fatigue, corrosion under deposits, erosion, gasket failure, water hammer, pump cavitation, freezing, boiling in unintended locations and control-loop instability. Mitigation depends on fluid chemistry, velocity, material compatibility, filtration, water treatment, inspection and maintainability.

## 157.5 Procedure and acceptance

Create a design basis; verify fluid compatibility; establish allowable pressure/temperature envelopes; calculate duty and pressure drop; select exchanger geometry/materials with qualified engineering review; assess fouling and cleanability; complete code and hazard reviews; define instrument ranges and protective functions; commission against a documented baseline. Acceptance should include leak integrity, stable control, duty, pressure drop, vibration/noise observations, water/chemical quality and safe access for inspection.

---

# Chapter 158 — Steam Generation, Boilers, Combustion and Process Furnaces

## 158.1 Steam-system architecture

An industrial steam system may include feedwater preparation, deaeration, boiler, combustion air and fuel train, steam header, pressure reduction, distribution, traps, process users, condensate return and blowdown. System efficiency depends on the entire network, not the boiler nameplate alone.

For a simplified boiler energy balance:

\[
\dot Q_{useful}=\dot m_s(h_s-h_{fw})
\]

where steam and feedwater enthalpies are evaluated at their actual pressure, temperature and quality. Fuel input must use a declared heating-value basis. Boiler efficiency is often expressed as useful steam energy divided by fuel energy input, but direct and indirect methods have different data needs and error sensitivities.

## 158.2 Combustion fundamentals

Ideal complete combustion requires sufficient oxygen and adequate mixing, temperature and residence time. Real burners operate with excess air to accommodate imperfect mixing and changing load. Too little air can increase carbon monoxide and unburned fuel; too much air can increase stack losses and reduce efficiency. Burner tuning is a specialist activity requiring approved procedures, combustion analysis, safeguards and applicable codes.

A furnace energy balance must account for heat absorbed by the load, exhaust sensible heat, wall losses, openings/infiltration, cooling circuits, unburned fuel and other process-specific terms. Product temperature uniformity and metallurgical/chemical quality may be more important than maximizing nominal thermal efficiency.

## 158.3 Steam-system improvement hierarchy

A disciplined audit examines:
- steam pressure and temperature requirements at each user;
- leaks, failed or incorrectly selected traps and bypasses;
- insulation condition and exposed hot surfaces;
- condensate recovery quality and return constraints;
- boiler blowdown and feedwater chemistry;
- economizer and combustion-air preheat opportunities;
- header pressure control and inappropriate pressure reduction;
- load diversity, cycling and standby operation.

Condensate return can recover both sensible heat and treated water, but only where contamination risk and system design permit. A contaminated return must not be routed into a clean feedwater system without appropriate controls and analysis.

## 158.4 Safety and failure modes

Boiler and furnace hazards include overpressure, low-water events, flame failure, fuel accumulation, explosion, furnace implosion/positive pressure, hot refractory, burns, chemical exposure, oxygen deficiency and carbon monoxide. Relief devices, flame safeguards, purge logic, water-level protection, combustion controls, inspection and operator competency are critical. Applicable jurisdictional boiler rules, pressure-vessel codes, combustion standards and site procedures govern.

Do not bypass trips, defeat interlocks, open pressurized systems, or conduct burner adjustments based on this text. Any servicing requires equipment-specific isolation and verification by authorized personnel. OSHA identifies thermal energy and steam release among hazardous-energy concerns and requires a documented energy-control program where the standard applies.

---

# Chapter 159 — Waste-Heat Recovery, Thermal Storage, Heat Pumps and Process Integration

## 159.1 Recovery hierarchy

First reduce demand through process optimization, insulation, heat-transfer maintenance and elimination of unnecessary heating/cooling. Then match available heat to a useful sink by temperature, timing, cleanliness, pressure and reliability. Only after direct integration should more complex recovery equipment be selected.

A heat source is not automatically recoverable: its temperature may be too low, intermittent, contaminated, remote, corrosive or unavailable when demand exists. Evaluate the source and sink together, including pinch constraints and minimum approach temperatures.

## 159.2 Heat pumps and temperature lift

A heat pump moves heat from a lower-temperature source to a higher-temperature sink using work. For heating mode:

\[
COP_H=\frac{Q_H}{W_{in}}
\]

For an ideal reversible device operating between reservoirs at absolute temperatures T_H and T_C:

\[
COP_{H,Carnot}=\frac{T_H}{T_H-T_C}
\]

Real systems achieve lower COP due to compressor, heat-exchanger, pressure-drop and auxiliary losses. COP depends strongly on temperature lift, part-load behavior, source stability, sink requirements and refrigerant/system design. Compare seasonal performance, not only a catalogue point.

DOE identifies industrial heat pumps, electrification, direct electromagnetic heating and other process transformations as part of a portfolio of process-heat decarbonization options; the appropriate choice depends on the process, economics and geography.

## 159.3 Thermal energy storage

Sensible storage uses a temperature change:

\[
Q=m c_p\Delta T
\]

Latent storage uses phase change:

\[
Q=m h_{latent}
\]

Thermochemical storage uses reversible chemical reactions and requires reaction-specific analysis. Storage evaluation must include usable temperature range, charge/discharge power, standing losses, cycling degradation, containment, freeze protection, controls, footprint, materials compatibility and fire/pressure hazards.

Storage can shift energy use in time, support variable renewable electricity or reduce peak demand, but it does not create energy. Round-trip efficiency, availability and the value of dispatch flexibility should be quantified.

## 159.4 Process integration and screening workflow

1. Build a stream table: supply/target temperatures, heat-capacity flow rates, phase changes, operating hours and constraints.
2. Validate stream data and identify contamination or pressure-separation requirements.
3. Construct heat-source/sink matches and identify direct-recovery opportunities.
4. Establish minimum approach temperature and practical exchanger constraints.
5. Evaluate heat pumps where a temperature lift is required and electricity economics/emissions are favorable.
6. Evaluate storage where source and sink timing do not coincide.
7. Compare alternatives on lifecycle cost, emissions, water, resilience, maintainability, space and operational risk.
8. Pilot or stage implementation; meter actual performance and revise the model.

## 159.5 Failure modes, safety and limitations

Risks include fouling, corrosion, cross-contamination, unstable source availability, refrigerant leakage, high discharge temperature, freeze damage, thermal expansion, storage-medium degradation and control interactions. Waste-heat recovery can reduce a host process's useful heat or compromise draft/combustion if poorly integrated. Heat pumps may shift emissions upstream depending on electricity mix and operating schedule.

Do not treat theoretical heat availability as economically recoverable heat. Include temperature quality (exergy), distance, simultaneity, load factor and the cost of integration. Conduct process hazard review and applicable pressure, electrical, fire, environmental and refrigerant-code review before implementation.

---

## Applied exercises

**Exercise A — Energy balance:** A process heats 4,000 kg/h of a liquid from 25°C to 85°C. Use cp = 3.6 kJ/(kg·K). Calculate ideal sensible duty in kW. Then list at least five real-plant effects that could make purchased energy exceed this duty.

**Exercise B — Exchanger performance:** Using Chapter 157's example, calculate the cold-side duty independently. Explain why agreement between hot and cold duty does not prove the exchanger is free of external losses or measurement bias.

**Exercise C — Boiler audit:** Develop a one-page data collection sheet for steam flow, pressure, temperature, feedwater, fuel, stack temperature, oxygen/CO, blowdown, condensate return and production load. Identify which measurements require specialist instrumentation or safe access.

**Exercise D — Heat-pump screen:** A waste stream is available at 45°C and a process sink requires 90°C. Explain why a heat pump may be feasible but its COP cannot be established from these two temperatures alone. Identify the additional inputs required.

**Exercise E — Integration decision:** Compare direct heat exchange, a heat pump and thermal storage for a batch process with intermittent heat demand. State the operating schedule, temperature, distance, cleanliness, electricity and storage assumptions that control the result.

## Batch-level acceptance checklist

- [ ] Each calculation has units, sign convention and stated assumptions.
- [ ] Property values and design methods are appropriate to the temperature/pressure range.
- [ ] Measurement uncertainty and balance residuals are reported.
- [ ] Process quality, uptime, emissions and water impacts are considered alongside energy.
- [ ] Hazard review, jurisdictional codes and authorized operating procedures are identified.
- [ ] Source claims are traceable to the source register.
- [ ] A qualified engineer reviews any real plant design, modification or operating procedure.

## Revision history

- 2026-12-23: Initial new-authored text master created for Batch 012, Chapters 156–159. No historical recovery claim is made. Engineering review, source-claim mapping, PDF production and cumulative integration remain pending.
