# Interview Prep — Thermal Engineer
### Aerospace and fusion roles · A. Kalle · prep doc v1

---

## 1. The lay of the land, in 60 seconds

**Aerospace thermal** is a mature discipline with a stable lexicon. The hard problem is **heat rejection in vacuum** — no convection, only radiation and phase change. The hire is usually a thermal control systems engineer who designs the whole thermal architecture of a satellite, lander, or vehicle: radiators, multi-layer insulation, heat pipes, loop heat pipes, heaters, paints and coatings, plus the analysis loop (Thermal Desktop, TSS, SINDA/FLUINT) to prove it survives every hot and cold case the mission throws at it. Companies: NASA centers (JPL, GSFC, JSC, Glenn), SpaceX, Blue Origin, Sierra Space, Lockheed, Northrop, Maxar, Astranis, Anduril, Varda. Smaller new-space companies hire generalists; larger primes hire specialists.

**Fusion thermal** is a young discipline with no settled playbook. The hard problem is **moving GW/m² off plasma-facing surfaces** while neutrons embrittle every material you'd want to use. The hire is usually called something like Thermal-Hydraulics Engineer, Plasma-Facing Components Engineer, or Cooling Systems Engineer. They work on divertors, blankets, first-wall cooling, and cryogenic magnet thermal management. Companies: Commonwealth Fusion Systems (CFS), Helion, TAE, Type One, Tokamak Energy, Pacific Fusion, Realta, Zap, Xcimer, and the national labs that support them (PPPL, ORNL, LLNL).

**The overlap:** two-phase cooling, critical heat flux, surface engineering, CFD/FEA, thermal-structural coupling, experimental test rig design. **The divergence:** aerospace cares about radiation and mass; fusion cares about neutron damage and the unmodeled physics of plasma-wall interactions.

---

## 2. Your bridge — how your background maps

You're not starting from zero in either field. The trick in interviews is to make the bridges explicit before the interviewer has to do it for you.

### From UIUC falling-film work (ASME paper) →

- **Aerospace:** loop heat pipes (LHPs) and capillary pumped loops (CPLs) use thin-film evaporation in a wick. The physics you characterized — film thickness, contact angle, wettability gradients regulating film flow — is the same physics that determines whether an LHP starts up reliably on orbit.
- **Fusion:** divertor cooling concepts (e.g., hypervapotron, swirl tube, monoblock) all rely on subcooled flow boiling. Your understanding of how surface texture and wettability change boiling behavior is directly relevant to plasma-facing component design.

### From UCSD CHF work (600 W/cm² regime) →

- **Fusion:** ITER's divertor target sees ~10–20 MW/m² steady-state. That's 1–2 kW/cm². Your exposure to surfaces handling 600 W/cm² puts you within an order of magnitude of the actual problem. **Lead with this number.** Most candidates haven't touched a >100 W/cm² test rig.
- **Aerospace:** less direct, but high-power electronics on satellites (RF amplifiers, GaN PAs) are pushing past 100 W/cm² locally. Same physics, smaller scale.

### From crystallization fouling work →

- **Fusion:** blanket coolant chemistry is a real problem — water-cooled designs deal with corrosion products, molten-salt designs with redox chemistry. You understand how surface chemistry and flow regime together set deposition rates.
- **Aerospace:** less direct, but propellant systems and life-support loops have analogous deposition concerns.

### From FTCS solver →

- Both: shows you can build numerical tools rather than just running commercial codes. Mention you understand the von Neumann stability constraint (α·Δt/Δx² ≤ ½) before they ask.

### From MarineSitu marine power work →

- **Aerospace:** power-budget reasoning for spacecraft is the same shape of problem — variable input, variable load, energy storage, deterministic constraints.
- Both: signals you can ship hardware in a real environment with messy data, not just clean lab experiments.

> **Key framing line you can reuse:** *"My research has been in two-phase heat transfer at moderate-to-high heat fluxes — falling-film evaporation, pool boiling, and CHF characterization. That's the core physics behind LHPs in spacecraft and divertor cooling in fusion."*

---

## 3. Core technical concepts to know cold

### Fundamentals (both paths)

- **Three modes:** conduction (Fourier's law, *q″ = -k∇T*), convection (Newton's law of cooling, *q″ = h·ΔT*), radiation (Stefan-Boltzmann, *q″ = εσ(T₁⁴ - T₂⁴)*). Be ready to draw the resistance network for a multi-layer wall.
- **Non-dimensional groups:**
  - **Reynolds (Re)** — inertial vs viscous
  - **Prandtl (Pr)** — momentum vs thermal diffusion
  - **Nusselt (Nu)** — actual vs pure-conduction heat transfer; *h = Nu·k/L*
  - **Biot (Bi)** — internal vs external thermal resistance (< 0.1 means lumped capacitance valid)
  - **Fourier (Fo)** — dimensionless time for transient conduction
  - **Grashof (Gr), Rayleigh (Ra)** — natural convection
- **Phase change:** latent heat, saturation curves, two-phase regimes (bubbly, slug, annular, mist), boiling curve (natural conv → nucleate → CHF → film boiling).
- **Heat exchangers:** LMTD vs ε-NTU, parallel vs counter-flow, fouling resistance.
- **Transient conduction:** semi-infinite solid solution, lumped capacitance, characteristic timescales.

### Aerospace-specific

- **Radiation dominates.** Practice view-factor reasoning. Know that a flat plate radiator's heat rejection scales as εσAT⁴ and that T is brutally limited (T⁴!).
- **MLI (multi-layer insulation)** — knockdown factor between theoretical and effective emittance, edge effects matter, seams leak heat.
- **Heat pipes:** working principle (evaporator → vapor flow → condenser → wick return). Know the four limits: capillary, sonic, entrainment, boiling. Working fluids vs temperature range (ammonia ~200–350 K, water ~280–500 K, methanol, propylene).
- **LHPs vs CPLs:** LHPs have a passive startup with a primary wick + secondary wick + compensation chamber. CPLs need a starter heater. LHPs are dominant in modern spacecraft.
- **Thermal control architecture:** passive (MLI, paint, coatings, radiators) before active (heaters, louvers, deployable radiators, fluid loops). Know why.
- **Hot case vs cold case:** survival vs operating temperatures, beta angle effects, eclipse durations.
- **Environments:** solar flux 1367 W/m² at 1 AU, Earth IR ~237 W/m², albedo ~0.3, deep space ~3 K background.
- **Spacecraft thermal codes:** Thermal Desktop, TSS, SINDA/FLUINT, NX Space Systems Thermal. Know the *names* even if you haven't used them.

### Fusion-specific

- **Heat flux scale:** divertor steady-state 5–20 MW/m², transient (ELMs, disruptions) 0.1–10 GW/m² for milliseconds.
- **Plasma-facing materials:** tungsten (ITER), beryllium (ITER FW, being reconsidered), CFC (legacy), lithium (some concepts). Know melting points, thermal conductivity, neutron damage thresholds.
- **Cooling concepts for divertors:** ITER-style water-cooled tungsten monoblock, hypervapotron, He-cooled DEMO concepts, liquid metal divertor (lithium, tin) concepts.
- **Blanket concepts:** Water-Cooled Lithium-Lead (WCLL), Helium-Cooled Pebble Bed (HCPB), Dual-Coolant Lead-Lithium (DCLL), molten salt (FLiBe).
- **Cryogenic systems:** HTS magnets at 20 K (REBCO, what CFS uses), LTS at 4 K (NbTi, Nb₃Sn). He gas cooling vs liquid He. Quench protection thermal aspects.
- **Materials degradation:** dpa (displacements per atom) as the unit of neutron damage. ~20 dpa per FPY (full-power year) at the first wall. Tritium retention is a separate problem from heat.
- **Diagnostics:** IR thermography of PFCs, calorimetry on cooled tiles, thermocouple arrays.
- **Key papers / concepts to know by name:** ITER divertor design, Lyman-α plasma physics (not your job, just know it exists), the "tungsten fuzz" surface morphology problem.

### Shared / overlap

- **CFD:** ANSYS Fluent, STAR-CCM+, OpenFOAM. Two-phase models (VOF, mixture, Eulerian-Eulerian). Mesh quality, y+, turbulence models (k-ε, k-ω SST, RANS vs LES).
- **FEA / thermal-structural:** ANSYS Mechanical, Abaqus, COMSOL. Thermal stresses, thermal fatigue, ratcheting.
- **Experimental:** thermocouples (Type K, T, J), RTDs (PT100), IR cameras (FLIR), high-speed video (Phantom — you've used these), flow meters (Coriolis vs turbine vs ultrasonic), pressure transducers.
- **Programming:** Python (NumPy, SciPy, Matplotlib, pandas), MATLAB still common in legacy aerospace, some C++ for embedded.

---

## 4. Interview questions — by category

### Conceptual / verbal physics

These are warm-ups but they decide whether the interviewer thinks you understand or just memorize.

1. *"Explain how a heat pipe works to a non-engineer."* — Lead with the analogy (water cycle in a sealed tube), then the four mechanisms (evap, vapor flow, condensation, capillary return). End with the failure modes (dry-out, capillary limit).
2. *"What's the difference between an LHP and a heat pipe?"* — Capillary pump is in the evaporator, not the whole length; works against gravity; passive startup with the compensation chamber.
3. *"Why does CHF happen?"* — Vapor blanket forms, prevents liquid rewetting, conduction through vapor is much worse than convection through liquid.
4. *"Draw the boiling curve."* — q″ vs ΔT_sat. Free convection → ONB → nucleate (steep slope) → CHF (peak) → transition (negative slope) → Leidenfrost → film boiling. Know the regime numbers for water at 1 atm: CHF ~1 MW/m², ΔT_sat at CHF ~30 K.
5. *"How would you cool a 1 kW chip in vacuum?"* — Conduct to a cold plate, two-phase loop to a radiator, size the radiator from εσAT⁴. Practice this back-of-envelope.
6. *"What's the difference between film and dropwise condensation?"* — Dropwise has 5–10× higher HTC but is hard to sustain. Surface chemistry matters.
7. *"What is the Nusselt number, intuitively?"* — Ratio of actual heat transfer to pure conduction. Nu = 1 means you've just got conduction; Nu = 100 means convection enhances by 100×.
8. *"Why do we use multi-layer insulation in space but not on Earth?"* — Radiation dominates in vacuum; MLI breaks up the radiation chain with low-emittance reflectors. Convection would short-circuit it in air.
9. *"What's tritium retention and why do you care?"* — (Fusion only.) Tritium burrows into the wall, creates regulatory and safety burden, also changes surface thermal properties. You're not the tritium person but acknowledge the coupling.
10. *"How does emissivity differ from absorptivity?"* — They're equal at the same wavelength (Kirchhoff), but spacecraft surfaces are designed to have low α/ε ratios at solar wavelengths and high at IR — white paint is the classic example.

### Estimation / Fermi

Estimation questions test whether you can reason from first principles when you don't have a calculator.

1. *"How big does a radiator need to be to reject 5 kW at 300 K?"* — q = εσAT⁴, plug in ε ~0.85, σ = 5.67e-8, T = 300, get A ~ 14 m². Mention you'd want to operate hotter to shrink it but materials/electronics constrain you.
2. *"What's the heat flux on a satellite facing the Sun?"* — 1367 W/m² × absorptivity. Mention beta angle.
3. *"How much power can a 10 mm diameter heat pipe move?"* — Order of magnitude 100 W at room temperature. Capillary limit. Know the scaling: roughly proportional to cross-section × working fluid figure of merit.
4. *"How much heat does the ITER divertor need to reject in total?"* — ~150 MW. Mostly through water cooling. Know it's the same order as a small power plant.
5. *"Estimate the time for a 1 cm thick aluminum plate to come to thermal equilibrium with a step change in surface temp."* — Fo = αt/L². For aluminum α ~ 10⁻⁴ m²/s, L = 1 cm = 10⁻², Fo ~ 1 at t ≈ 1 s.

### Design walkthrough

Practice these out loud. Interviewers want to see your *process*, not the answer.

1. *"Design a thermal control system for a 500 kg LEO satellite carrying a 200 W payload that runs continuously."* — Walk through: orbit (define environment), hot/cold cases, passive baseline (MLI, radiator area, paint selection), active (heater margin for cold case, sizing). Get to a block diagram.
2. *"Design a divertor cooling channel for a tokamak."* — Steady-state heat flux 10 MW/m², subcooled water at 4 MPa, target wall temp <500 °C for tungsten. Discuss CHF margin, flow velocity, swirl inserts, hypervapotron geometry.
3. *"How would you instrument a test rig for a new wick design?"* — Thermocouples on the evaporator and condenser, pressure transducers at key points, mass flowmeter, IR camera if optical access, careful about thermal anchoring of TCs to avoid lead-wire errors. Mention error analysis explicitly.

### Coding / numerical

1. *"Write a finite-difference solver for 1D transient heat conduction."* — You've literally done this. Walk through the FTCS scheme, the stability constraint, boundary conditions (Dirichlet, Neumann, convective/Robin).
2. *"Why might FTCS give garbage results?"* — Stability (α·Δt/Δx² > ½), boundary condition implementation errors, insufficient resolution near steep gradients.
3. *"When would you use implicit vs explicit?"* — Explicit is simple, conditionally stable; implicit (Crank-Nicolson, fully implicit) is unconditionally stable but requires solving a linear system each step. Choose based on stiffness.
4. *"How would you validate a CFD model of two-phase flow?"* — Grid independence study, compare to analytical or empirical correlations (e.g., Chen correlation for flow boiling HTC), compare to experimental data if available, sensitivity analysis on inlet conditions.

### Behavioral — common questions

Use **STAR** (Situation, Task, Action, Result). Have three stories rehearsed: one technical win, one technical failure, one teamwork moment.

- *"Tell me about a time you disagreed with a senior colleague on a technical point."*
- *"Describe a project where you had to learn a new technique quickly."* — SEM characterization for the ASME paper is a clean example.
- *"Walk me through your most challenging experiment."* — Use your falling-film test rig. The interviewer wants to hear what went wrong and how you debugged it.
- *"What was the most important thing you learned from your advisor?"* — Have a real answer, not flattery.
- *"Why this industry?"* — Be specific. *"I want to work on problems where the physics decides whether the system works at all"* is a much better answer than *"I love thermal engineering."*

---

## 5. Questions to ask the interviewer

The questions you ask signal as much as the answers you give. Three kinds, ranked by what they reveal:

**Technical depth (always ask at least one):**
- *"What's the hardest unsolved thermal problem on the current vehicle/machine, in your opinion?"*
- *"What's the failure mode that keeps you up at night?"*
- *"How does the thermal team interface with structures and avionics — where do the hand-off documents live?"* *(or for fusion: …with plasma physics and neutronics)*

**How the work actually happens:**
- *"What does a typical week look like for someone in this role — what's the split between analysis, design review, test, and reporting?"*
- *"What's the seniority of the thermal team? Who would I be learning from?"*
- *"How does code/model validation work here — are there reference test cases, or is each project starting from scratch?"*

**Growth and culture (signal you'll stay):**
- *"What does someone in this role look like two years in if they're doing great?"*
- *"What's the biggest mistake new hires make in their first six months?"*
- *"Is there a path from this role into [systems engineering / experimental lead / R&D] if I find I want that?"*

**One question to avoid early:** *"What's the work-life balance like?"* Not because the answer doesn't matter, but because the framing reads as risk-averse. Ask it of recruiters or in offer-stage conversations, not in technical screens.

---

## 6. Companies — direction by direction

### Aerospace, large

- **NASA centers:** JPL (planetary, deep space), Goddard (Earth science, astrophysics), Johnson (human spaceflight), Marshall (propulsion), Glenn (power, propulsion). Each has a thermal branch with named experts — look up "thermal" in their staff directories.
- **SpaceX:** Starship vehicle thermal, Starlink satellite thermal. High pace, willing to hire MS-level.
- **Blue Origin:** New Glenn, lunar lander. More traditional aerospace culture than SpaceX.
- **Lockheed Martin (Skunk Works, Space):** legacy primes, deep bench, slower pace.
- **Northrop Grumman:** Habitats, payloads, defense.

### Aerospace, new-space

- **Sierra Space** (Dream Chaser, LIFE habitat)
- **Astranis** (small GEO comms sats — actively hiring thermal)
- **Anduril** (defense, hardware)
- **Maxar** (Earth observation)
- **Varda** (in-space manufacturing — interesting and small)
- **Axiom** (commercial space stations)
- **Vast** (Haven-1 station — currently hiring thermal aggressively)
- **K2 Space** (very large satellites — high-power thermal challenges)

### Fusion

- **Commonwealth Fusion Systems (CFS):** SPARC, ARC. Cambridge, MA. The biggest, best-funded private fusion company. Hiring thermal-hydraulics, PFC engineers, cryo engineers.
- **Helion:** Everett, WA. Pulsed FRC approach. Different thermal problem profile (more on capacitor banks and direct conversion).
- **TAE Technologies:** Foothill Ranch, CA. FRC.
- **Type One Energy:** Madison, WI. Stellarator. Hiring aggressively.
- **Tokamak Energy:** UK. Spherical tokamak.
- **Pacific Fusion:** inertial confinement (pulsed power).
- **Realta Fusion:** Madison, WI. Tandem mirror.
- **Zap Energy:** Seattle. Z-pinch.
- **Xcimer Energy:** ICF with KrF lasers.
- **Marvel Fusion, Focused Energy:** smaller, ICF.

### National labs (hire MS-level into thermal-adjacent work)

- **PPPL** (Princeton) — tokamaks, stellarators
- **ORNL** (Oak Ridge) — fusion materials, blanket testing, also general thermal
- **LLNL** — ICF (NIF), HEDP
- **Sandia** — Z-machine, pulsed power
- **NREL** — concentrated solar thermal (adjacent if not direct)
- **Argonne, Berkeley, Idaho National Lab** — various

> **Tactical note:** for fusion in particular, the recruiting funnel runs through senior engineers and grad students more than through HR portals. The Tianshi Feng email is a real example of this — one warm intro is worth ten cold applications.

---

## 7. Final-week checklist

The week before any interview, do these in order:

1. **Re-read your own paper.** All of it. Be ready to defend any figure or claim. Most candidates blank on questions about their own work.
2. **Pick three project stories.** One win, one failure-into-learning, one cross-functional collaboration. Rehearse out loud, not in your head.
3. **Practice the boiling curve** on paper from memory. Same for a heat pipe schematic and a spacecraft thermal block diagram.
4. **Look up the interviewer.** Read their two most recent papers if they have any. *Don't* bring them up unprompted — but if they cite their own work, you'll catch it.
5. **One Fermi problem per day** for the week. Watt rejection per square meter at 300 K. Heat capacity of a 1 kg block. Time constant of a thermocouple in air.
6. **Prepare three questions for them** from Section 5. Write them on a notecard.
7. **Sleep.** Heat transfer is forgiving — you can't memorize your way to brilliance, but you can ruin a strong base with bad sleep.

---

## 8. Closing framing

The interviewer's actual job is to decide whether you'll make their team better or harder to manage. Everything you say should land somewhere on that scale. Be precise about what you know, *and* be precise about what you don't — engineers respect honesty about gaps far more than confident bluffing, because confident bluffing in this field gets hardware destroyed.

The version of you that wins these interviews already exists. You wrote a journal paper, characterized scale formation at the SEM level, and built a numerical solver from scratch. Walk in knowing that.

---
*Living document. Update after each interview with the questions you actually got and the ones you wish you'd been ready for.*
