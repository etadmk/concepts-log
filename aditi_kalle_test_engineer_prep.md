# Thermal Hardware Test Engineer
### Interview prep + sensor / testing deep dive · A. Kalle · v1

---

# Part 1 — The role and the interview

## 1.1 What "thermal hardware test engineer" actually means

This is a hands-on lab role, not an analyst role. The analytical thermal engineer builds the model; **you build the rig that proves whether the model is right.** Day to day, that means:

- **Designing test rigs** — heating, cooling, instrumentation, flow loops, vacuum chambers, fixtures
- **Selecting and installing sensors** — and getting them right, which is harder than it sounds
- **Running tests** — qualification, characterization, debug, acceptance
- **Reducing data and quantifying uncertainty** — the result is only as good as your error bars
- **Writing test reports** that the rest of the org actually trusts to make hardware decisions
- **Debugging when results don't match the model** — and the answer is *almost always* an instrumentation problem, not a physics problem

The interview signal for this role is different from analytical thermal. The interviewer wants evidence that you've **built things, instrumented them, broken them, and figured out why** — not just that you understand the equations. Stories where something went wrong and you debugged it are worth more than stories where everything worked.

## 1.2 Your bridge — read this part out loud

You have a *strong* profile for this role. Most candidates either have lab experience without rigor, or rigor without lab experience. You have both.

- **Falling-film test rig at UIUC (ASME paper).** This is your single best asset. You instrumented a multi-tube horizontal-tube evaporator with thermocouples (Type T probably, but verify), flowmeters (Omega FL50002A panel mount, ±5% — this is a real spec, mention it by name), pressure measurement, and ran a high-speed camera (Phantom VEO 410L at 500 fps) for film visualization. You characterized HTC against a baseline. **That's a complete test engineering loop in miniature.**
- **Crystallization fouling characterization.** Long-duration testing (8–16 hour runs), repeatability across multiple tubes, post-test SEM characterization. This is exactly the kind of multi-day campaign that big test labs run, just at smaller scale.
- **UCSD pool boiling rig.** Even as exposure rather than ownership, you've seen what a CHF test rig looks like — high-power heaters, low-temperature boiling fluids, fast data acquisition, and the constant risk of burning out a sample. Mention you know the rig.
- **MarineSitu — real hardware in real environments.** Marine deployments are about getting hardware to survive vibration, water, temperature swings, fouling. Same vocabulary as qualification testing.

> **Reusable line:** *"My research has been hands-on experimental work — building, instrumenting, and running thermal-fluid test rigs from first power-on through publication-quality data. The instrumentation chain is where most projects either succeed or quietly fail, and I've spent the last [N] years learning what makes that chain trustworthy."*

## 1.3 Behavioral stories — what to rehearse

For this role specifically, prepare four stories. **Practice them out loud, not in your head.**

1. **"A test result that didn't match the model."** Walk through your debug process. Did you suspect the sensor first, or the model first? What did you change to converge them? The interviewer wants to hear "I checked the instrumentation chain before I assumed the physics was wrong."
2. **"A measurement you didn't trust."** Maybe a thermocouple reading 5 °C off. What did you do? How did you confirm it was the sensor and not the sample? This shows you have measurement skepticism, which is the single most important trait in a test engineer.
3. **"A test you designed from scratch."** Even if it's small — picking sensors, sizing the heater, calibrating the rig. Walk through the choices you made and why. **Include the part where you got something wrong on the first build** and iterated.
4. **"A test where safety was the limiting factor."** Hot surfaces, high-pressure systems, electrical hazards. If you've worked around any of these (and you have, in pool boiling rigs at 300 °C+), be ready to articulate the safety framework you operated under.

## 1.4 Likely interview questions specific to this role

### Sensor-shaped (Part 2 is the deep-dive answer key)

- *"Walk me through how you'd instrument a heat exchanger for a characterization test."*
- *"How do you decide between a thermocouple and an RTD?"*
- *"What's the difference between a 3-wire and 4-wire RTD measurement?"* (Most candidates blank here. Section 2.3.)
- *"How do you do cold junction compensation, and why does it matter?"*
- *"What's an ungrounded vs grounded vs exposed-junction thermocouple, and when do you use each?"*
- *"You're measuring the temperature of a moving fluid and getting noisy data. What do you check?"*
- *"How would you measure heat flux directly?"*
- *"You see a 0.5 °C step in your thermocouple data every time the room HVAC cycles. What's happening?"* (Ground loop, EMI on lead wires, or convective coupling — Section 2.10.)

### Test-rig-shaped

- *"Design a test rig to characterize the performance of a heat pipe. What do you measure, and how?"* (Use the four-limit framework — capillary, sonic, entrainment, boiling. Section 1.5 in the other prep doc.)
- *"How would you build a thermal vacuum chamber test for a small satellite radiator?"*
- *"How do you do a heat balance / energy balance on a closed loop, and what are the typical sources of imbalance?"*
- *"What's the difference between a steady-state and transient test, and when do you choose one over the other?"*
- *"How do you handle parasitic heat losses in a calorimetry experiment?"*

### Data-shaped

- *"How do you quantify uncertainty in a measured HTC?"* (Section 2.8.)
- *"You have 1000 data points and want to compute an HTC. Walk me through the steps."* (Steady-state filtering, statistical averaging, propagation of uncertainty.)
- *"What's the difference between accuracy and precision?"* (Most candidates conflate these. Section 2.8.)
- *"What's a coverage factor, and what does k=2 mean?"*

### Lab-judgment-shaped

- *"What's the first thing you do when you walk into a lab to take over an existing test rig?"*  Calibrate sensors against a known reference. Check that the previous engineer's documentation matches what's actually wired. Don't trust anything until you've verified it. **This is the answer.**
- *"What's the worst that can happen if you mix thermocouple types in a chain?"* You get an extra, uncalibrated thermoelectric junction at every transition. Readings will be off by an amount that depends on the temperatures at the transitions, which you usually don't know.

## 1.5 Standards and certifications to drop into conversation

You don't need to be an expert in these, but knowing the names signals seriousness:

- **ASTM E230** — standard for thermocouples (limits of error, color coding)
- **MIL-STD-810** — environmental testing, including thermal
- **NASA-STD-7009** — model validation and verification
- **ANSI/ASHRAE Standard 41** — refrigeration cycle test methods
- **NIST traceability** — every calibrated sensor should have a paper trail to a NIST primary standard
- **GUM** (JCGM 100) — the Guide to Uncertainty in Measurement, the international reference

## 1.6 Companies that hire specifically for this role

In addition to the general thermal-engineer hirers, these orgs have dedicated test engineer / test facility roles:

- **NASA Glenn (PBS, Plum Brook)** — runs the largest TVAC chamber in the world
- **Aerospace Corporation** — qualification testing for DoD/NASA payloads
- **Honeybee Robotics** — small spacecraft, lots of hands-on hardware
- **Vast, Sierra Space, Astranis, Varda** — all small enough that test engineering is a defined role you can grow in
- **NVIDIA, AMD, Intel, Apple** — large thermal characterization labs for chip cooling validation. Pays the best.
- **JetCool, Iceotope, Asetek, CoolIT** — liquid cooling vendors; test engineering is core to the product
- **Commonwealth Fusion, Type One** — high heat flux test rigs are central infrastructure
- **National labs (Sandia, ORNL, LLNL, PPPL)** — operate large test facilities that need experienced rig engineers
- **Boeing Test & Evaluation, Lockheed Test Operations** — large dedicated test orgs at primes

---

# Part 2 — Sensors and testing, deep dive

This is the section to study. Each subsection covers what the sensor *is*, the *physics* behind it, what *trips you up in the lab*, and how it shows up in an interview.

## 2.1 The framework: measurement isn't truth

Before any specific sensor, internalize this:

**Every measurement has an uncertainty. Every reading you write down is an estimate with an error bar around it.** The job of a test engineer is to make that error bar small enough that the answer is meaningful — and honest enough that the people making decisions downstream can trust it.

There are two kinds of error:

- **Random error** (precision) — scatter around the true value. Driven by noise, drift, environmental variation. Reduced by **averaging** multiple measurements.
- **Systematic error** (bias) — a consistent offset from the true value. Driven by calibration drift, mounting effects, conduction along lead wires. *Cannot* be reduced by averaging — it has to be characterized and corrected.

**Accuracy** is how close your measurement is to truth (small bias). **Precision** is how close repeated measurements are to each other (small random scatter). A sniper rifle that always hits 2 inches left of where you aim is *precise but inaccurate*. A shotgun that hits all around the bullseye is *accurate on average but imprecise*. You want both.

## 2.2 Thermocouples (TCs) — the workhorse

A thermocouple is two wires of dissimilar metals joined at one end. **The junction generates a voltage proportional to the temperature difference between the junction and a reference point.** This is the **Seebeck effect**, and the proportionality constant is the **Seebeck coefficient** of the metal pair.

### Why this is non-obvious

The voltage is not generated *at* the junction in the way most people first imagine. It's generated *along the length of the wire*, in any region where there's a temperature gradient. The junction just defines the geometry. This is why **the entire wire chain matters**, not just the bead at the end.

### What this means in practice

- The DAQ measures the **voltage between the two free ends of the wires**. That voltage corresponds to the temperature *difference* between the hot junction and the free ends.
- The free ends are at the DAQ terminal, which is itself at some temperature. **You can't get an absolute temperature without knowing the DAQ terminal temperature.** This is the **cold junction** or **reference junction**.
- Modern DAQs measure their own terminal temperature with an onboard RTD or thermistor and add it back in. This is **cold junction compensation (CJC)**, and it's the dominant systematic error source in TC measurements.

### TC types — know these

| Type | Metals | Range (°C) | Sensitivity (µV/°C) | Typical use |
|------|--------|------------|---------------------|-------------|
| K | Chromel / Alumel | -200 to 1260 | ~41 | General purpose, by far the most common |
| T | Copper / Constantan | -200 to 350 | ~43 | Cryogenic, food, low-T research |
| J | Iron / Constantan | -40 to 750 | ~52 | Older labs, hydrogen atmospheres |
| E | Chromel / Constantan | -200 to 900 | ~68 | Highest sensitivity, cryogenic |
| N | Nicrosil / Nisil | -200 to 1300 | ~39 | Better high-T stability than K |
| R/S | Pt/Rh / Pt | 0 to 1600 | ~10 | High temperature, low sensitivity |
| B | Pt-30%Rh / Pt-6%Rh | 250 to 1700 | ~10 | Very high temperature |

For most aerospace and fusion test work, **Type K** is default. **Type T** for cryogenics. **Type R/S** for high-T metallurgical or plasma-facing work.

### Sources of error (memorize these)

1. **Conduction along the lead wires** — heat flows along the TC wires out of (or into) the measurement zone. This is the dominant error in measuring small parts or thin films. **Mitigation:** small-diameter wires, thermal anchoring (route along an isotherm before exiting).
2. **Bad junction-to-sample contact** — air gap or thermal grease quality. The TC reads its own temperature, not the sample's. **Mitigation:** weld or solder the junction directly to the sample if possible; otherwise use thermal grease and apply pressure.
3. **Radiation error in hot environments** — the TC bead sees cold walls and reads low (or sees hot walls and reads high) by radiation. **Mitigation:** radiation shields, smaller beads (faster equilibration).
4. **Lead wire mixing** — connecting Type K extension wire to a Type J transition creates an uncalibrated thermoelectric junction at the swap. **Always use the same type of wire (or matched extension grade) all the way to the DAQ.**
5. **Cold junction compensation error** — the DAQ's own RTD has its own error, typically ±0.5 °C. This is *the* dominant source of systematic error in most TC measurements.
6. **Sheath grounding** — a grounded-junction TC can pick up ground loops. Use ungrounded for noisy electrical environments, grounded for fast response.

### Junction types

- **Exposed junction** — fastest response (~ms), no protection, no electrical isolation. Use only if the environment allows.
- **Grounded junction** — bead welded to the sheath. Fast response, electrically connected to sheath. Vulnerable to ground loops.
- **Ungrounded junction** — bead inside the sheath but isolated. Slower response, immune to ground loops. **Default choice for noisy environments.**

## 2.3 RTDs (Resistance Temperature Detectors)

A platinum resistor whose resistance changes with temperature in a nearly linear way. **The standard is PT100** (100 Ω at 0 °C), with PT1000 (1000 Ω) used in some applications.

### Why use an RTD instead of a TC

- **Higher accuracy** — typical ±0.1 °C, vs ±1 °C for TCs
- **Better stability** — drifts less over time
- **Higher repeatability** between sensors

### Why not always use an RTD

- **Limited range** — typically -200 to 850 °C, vs >1000 °C for high-T TCs
- **Slower response** — larger thermal mass than a small TC bead
- **More expensive** — both the sensor and the DAQ channel
- **Self-heating** — you have to pass current through it to measure resistance, and the current heats the sensor itself

### The wire count question — important

You measure an RTD by passing a known current through it and measuring the resulting voltage drop. The lead wires also have resistance. If you measure across the wires + RTD as a single 2-wire system, you've added lead wire resistance to your measurement.

- **2-wire:** simplest, but lead resistance is in your reading. Only acceptable for very short leads or very high-resistance RTDs (PT1000+).
- **3-wire:** subtracts most of the lead resistance by assuming the two return wires have identical resistance. Acceptable for most lab work. **The standard for industrial RTDs.**
- **4-wire (Kelvin):** measures current and voltage on completely separate pairs. Lead resistance cancels exactly. **The gold standard for precision work.**

If an interviewer asks about RTDs and you can articulate the 4-wire / 3-wire / 2-wire distinction with the reason behind it, you've shown more than most candidates.

### Callendar-Van Dusen equation

The actual temperature-resistance curve for a platinum RTD:

`R(T) = R₀[1 + AT + BT² + C(T - 100)T³]`

(The C term only matters below 0 °C.) You don't need to memorize the constants, but knowing this equation by name is signal.

## 2.4 Thermistors

Semiconductor resistors with **very high sensitivity** but **highly nonlinear** behavior and **limited range** (typically -100 to 300 °C).

- **NTC** (negative temperature coefficient) — resistance decreases with temperature. Most common.
- **PTC** — resistance increases with temperature. Used as resettable fuses and in motor protection.

**Steinhart-Hart equation** is the standard fit: `1/T = a + b·ln(R) + c·ln(R)³`

Use thermistors when you need high resolution in a narrow temperature range — medical, HVAC, electronics. Not common in aerospace or fusion thermal because the range is too narrow.

## 2.5 IR thermometry — the seductive but dangerous tool

An IR camera or spot pyrometer measures the radiated thermal energy from a surface and infers temperature via Stefan-Boltzmann. **The dominant error source is emissivity uncertainty.**

- Most polished metals have emissivity of 0.05–0.2 and *strongly wavelength-dependent*. A bare aluminum surface that you think is at 100 °C might read at 30 °C on an IR camera, because most of the signal you're picking up is reflected room-temperature radiation, not emitted radiation from the part.
- Painted, oxidized, or graphite-coated surfaces have emissivity 0.85–0.95, near-blackbody, and are reliable.

**Lab trick:** if you have to measure a shiny metal surface with IR, paint a small black spot on it (high-temperature flat-black paint or graphite spray) and aim there. Or stick a small piece of high-emissivity tape (3M makes some specifically for IR pyrometry, ε ≈ 0.95).

**Atmospheric absorption** matters at longer distances — water vapor and CO₂ absorb in specific bands. Most IR cameras work in the 3–5 µm or 8–14 µm "atmospheric windows" specifically to dodge this.

IR is invaluable for **2D field measurements** and **moving targets** where you can't attach contact sensors. For absolute temperature accuracy, contact sensors win.

## 2.6 Heat flux sensors

You can compute heat flux indirectly (energy balance) or measure it directly. Direct sensors are useful but tricky.

- **Gardon gauge** — a thin foil disc with a thermocouple at the center and a water-cooled rim. The radial temperature difference is proportional to heat flux. Very common for high-flux measurements (rocket engines, plasma-facing surfaces). Vulnerable to soot fouling.
- **Schmidt-Boelter** — a thermopile across a thin thermal resistance layer. Lower flux range than Gardon, faster response, more rugged.
- **Thin-film heat flux gauges** — sputtered thermopiles, ms-scale response time. Used in transient testing (shock tunnels, ELMs).
- **Inverse heat conduction (IHC)** — you measure temperatures at several depths in a solid and *infer* the surface heat flux from the time-dependent temperature distribution. Mathematically ill-posed, requires regularization, but the only option for some geometries.

## 2.7 Pressure transducers

Mostly two principles:

- **Piezoresistive** — strain gauge on a diaphragm. Cheap, high range, temperature-sensitive (drift with T).
- **Capacitive** — diaphragm movement changes a capacitance. More stable, more expensive.

Categories you should distinguish:

- **Absolute** — measures against vacuum reference. Used for vacuum chambers, altitude.
- **Gauge** — measures against atmospheric. Used for most plant operation.
- **Differential** — measures across two points. Used for flow measurement (orifice plates), filter health monitoring.

Common gotchas: **temperature drift** (ALL pressure transducers drift with temperature, account for it), **lead-line lag** (long tube to the transducer adds time constant), **diaphragm overpressure damage** (one event past the burst pressure ruins it forever, even if you back off).

## 2.8 Flow meters

The right flow meter depends on the fluid, flow regime, accuracy needed, and how dirty the fluid is.

| Type | Principle | Accuracy | Notes |
|------|-----------|----------|-------|
| **Coriolis** | Vibration phase shift | ±0.1–0.5% | Measures *mass flow* directly. Expensive but the standard for precision liquid measurement. |
| **Thermal mass** | Heat transfer to flowing gas | ±1–2% | Gases only. Used in MFC (mass flow controllers). |
| **Turbine** | Rotor speed | ±0.5–1% | Liquids, clean. Cheap and accurate over a defined range. Mechanical wear. |
| **Ultrasonic (transit time)** | Sound travel time upstream vs downstream | ±0.5–1% | No moving parts. Needs full pipe, clean fluid. |
| **Ultrasonic (Doppler)** | Reflected sound frequency | ±2–5% | Works on slurries and dirty fluids. Less accurate. |
| **Vortex** | Karman vortex shedding frequency | ±0.5–1% | Steam, gases, water. Robust. |
| **Differential pressure (orifice/venturi/nozzle)** | Bernoulli | ±2–5% | Cheap, ubiquitous, well-understood, lots of installation effects. |
| **Rotameter (variable area)** | Float position in tapered tube | ±2–5% | Visual readout, simple, low-cost. |
| **Magnetic (mag-meter)** | Faraday's law on conductive fluid | ±0.5% | Conductive liquids only. No obstruction in pipe. |

**Installation matters more than the spec sheet.** Most flow meters need 10+ pipe diameters of straight run upstream and 5+ downstream to give their rated accuracy. Reality is often less, and the error grows quietly.

## 2.9 Signal conditioning and DAQ

Between the sensor and the number on your screen is a chain that can ruin good data. Understand the chain.

### The chain

1. **Sensor** generates a small electrical signal (mV for TCs, mΩ change for RTDs, mA for 4–20 mA loops).
2. **Lead wires** carry the signal. Pick up EMI, voltage drops, ground noise.
3. **Signal conditioner** — amplifies (gain), filters (low-pass to reduce noise), and isolates (galvanic isolation if needed). For TCs, also does cold junction compensation.
4. **ADC** — analog-to-digital converter samples at some rate with some bit depth.
5. **DAQ software** — timestamps, logs, sometimes filters again.

### Key concepts

- **Sample rate / Nyquist.** Sample at least 2× the highest frequency you care about. In practice, 5–10× is much safer. If you sample too slowly, high-frequency content **aliases** into your signal and looks like real data — but isn't.
- **Anti-alias filter.** A low-pass filter *before* the ADC that removes content above the Nyquist frequency. Most modern DAQs have this built in. If you're using something old, check.
- **ADC bit depth.** 16-bit ADC over a ±10 V range gives ~0.3 mV resolution. For a TC with 40 µV/°C, that's about 0.008 °C resolution — fine. For a strain gauge bridge with µV/V output, 16 bits isn't enough; you want 24-bit.
- **Common-mode rejection.** A good differential amplifier rejects signals that appear equally on both leads (which is mostly EMI). High CMRR = clean signal.
- **Ground loops.** When two pieces of equipment are grounded at different points and connected by signal cables, current can flow through the cable's ground reference. This injects 60 Hz noise into everything. **Isolation amplifiers fix this.**
- **Shielding.** Twisted-pair shielded cable, shield grounded *at one end only* (the DAQ end), tied to the DAQ chassis. Don't ground at both ends — that's a ground loop.

### Filtering

- **Low-pass** — removes high-frequency noise. Don't set the cutoff too low or you smooth out real signal.
- **High-pass** — removes drift. Useful for vibration measurements, dangerous for thermal measurements (you might want the slow signal).
- **Band-pass** — narrow window around the frequency of interest. Used for AC-driven sensors (LVDTs, some pressure sensors).
- **Notch** — kills a specific frequency, usually 60 Hz mains.

## 2.10 Uncertainty analysis — the actual math

You'll be asked about this. Practice the workflow.

### The two types of uncertainty (GUM framework)

- **Type A** — evaluated by statistics on repeated measurements. Standard deviation of N samples gives you σ; the uncertainty in the mean is σ/√N.
- **Type B** — evaluated from any other source: instrument spec, calibration certificate, prior knowledge. Treated as if it were a standard deviation.

### Combined standard uncertainty

For a measurement that depends on multiple inputs, propagate uncertainties using partial derivatives:

`u_y² = Σᵢ (∂y/∂xᵢ)² · u_xᵢ²`

(This is RSS — root sum of squares — applied to the *sensitivities*, not the raw uncertainties.)

For independent random errors, you can RSS the inputs directly. For systematic biases that are correlated, sum them linearly (worst case).

### Expanded uncertainty

Multiply the combined standard uncertainty by a coverage factor *k*:

- *k* = 1 → ~68% confidence
- *k* = 2 → ~95% confidence (the convention in most reports)
- *k* = 3 → ~99.7%

So when you report "5 °C ± 0.4 °C (k=2)", you mean: there's roughly a 95% chance the true value is within ±0.4 °C of 5 °C.

### Example — HTC measurement

You compute HTC from `h = (ṁ·cp·ΔT_in-out) / (A·ΔT_log)`. The combined uncertainty in *h* depends on the uncertainty in ṁ (flowmeter spec), cp (small, but real), ΔT_in-out (twice the TC uncertainty for the difference), A (machining tolerance), ΔT_log (more TC uncertainty).

Walking through this propagation for one of your own experiments is **excellent prep**. Bring a worked example.

## 2.11 Calibration

Every measurement has to be traceable to a reference standard, which is itself traceable to a national or international standard. This is the **calibration chain**, and **NIST** (in the US) is the apex for most measurements.

### What you actually do in the lab

- **Pre-test calibration:** verify every sensor against a known reference (e.g., a calibrated thermocouple in an ice bath, a boiling water bath, a calibration furnace at known points). Record the offsets.
- **In-test verification:** if you can, build in redundant measurements (two TCs reading the same point) and check that they agree throughout the test.
- **Post-test calibration:** re-check. If a sensor drifted during the test, your data is suspect — characterize the drift and decide whether the test is salvageable.

### What "calibrated" means

A sensor with a current calibration certificate has been compared against a known reference and the offset characterized. The certificate has an **expiration** — calibration drifts with time. Standard interval is 12 months, more often for critical or harsh-environment sensors.

### Reference baths and points

- **Ice bath:** distilled water + crushed ice + good stirring. **0.00 °C** to within a few hundredths.
- **Boiling water:** **100.0 °C** at sea level. Correct for altitude.
- **Triple point of water:** **0.01 °C** exactly. The reference standard.
- **Salol melting:** 42 °C. Used for thermocouple checks in older labs.
- **Tin point:** 231.928 °C. ITS-90 fixed point.
- **Calibration baths** (Fluke, Hart Scientific) — programmable, can hold any T to ±0.01 °C.

## 2.12 Test methods — specific to thermal engineering

### Steady-state vs transient testing

- **Steady-state:** wait until temperatures stop changing (typically <0.1 °C/min drift), then take data. Good signal-to-noise, established theory. Slow — minutes to hours per data point.
- **Transient:** sweep through a range of conditions while logging continuously, then fit a model. Fast (one run gives a whole curve), but model errors and time-lag errors compound. Use when steady-state is impractical (high heat flux, sensitive equipment).

### Calorimetry — closing the energy balance

The hardest part of any thermal test. You measure heat in (electrical power, hot fluid in) and heat out (cold fluid out, radiation, conduction). They should match. They never do, exactly. The mismatch is your **energy balance error**, and it tells you about your parasitic losses.

- Insulate the rig with low-conductivity material (aerogel, mineral wool)
- Guard heaters around the test section to drive parasitic flux to zero
- Measure all inlet and outlet temperatures multiple times
- Run for a long time at steady state and check repeatability

### Boiling curve characterization

The classic test. Heated surface in a fluid bath, increase power in steps, measure ΔT_sat at each step. **The danger** is approaching CHF — when you cross it, the surface temperature jumps suddenly by hundreds of degrees and may destroy the test article. **The control strategy** is to use temperature control (set surface T, measure heat flux) on the way up, switching to power control on the safe side, never the reverse.

### Heat pipe characterization

The four-limit framework:

- **Capillary limit** — wick can't return liquid fast enough. Fluid dries out at evaporator. The most common limit at moderate temperatures.
- **Boiling limit** — nucleate boiling in the wick disrupts capillary return.
- **Sonic limit** — vapor flow goes choked. Only relevant at very low fill (early startup) or very high power.
- **Entrainment limit** — counterflowing vapor and liquid interact at the wick surface, vapor strips liquid droplets back to the evaporator. Rare in normal operation.

You characterize by ramping power slowly and watching for dryout (evaporator T spikes, condenser T plateaus).

### Thermal vacuum (TVAC)

Aerospace qualification standard. The test article goes inside a chamber pumped to <10⁻⁵ Torr (eliminates convection), with shrouds at controlled temperatures (LN2 shrouds for cold case, electric heaters for hot). Thermal cycling between hot and cold extremes per the mission qualification spec. Lots of TCs, lots of patience — full TVAC campaigns can run weeks.

### Energy balance checklist for ANY thermal test

1. Account for **all** heat inputs: electrical power, work done by pumps, hot fluid enthalpy in.
2. Account for **all** heat outputs: cold fluid enthalpy out, radiation, conduction through supports, conduction through instrumentation leads.
3. Account for **storage**: if the rig isn't at steady-state, dT/dt of the thermal mass matters.
4. The mismatch is your **balance closure**. Below 5%, you're doing well. Above 10%, find the missing path before you publish.

---

# Part 3 — Last-week reminders for the test-engineer interview

In the seven days before, do these:

1. **Re-read your own paper through the test-rig lens.** What were your sensor types? What was your uncertainty in the reported HTC? If you don't know, work it out before the interview.
2. **Practice drawing a test rig from memory.** Heat exchanger, pool boiling rig, heat pipe characterization — pick one and draw the instrumentation chain from sensor to data point.
3. **Memorize the TC type table** in Section 2.2. At minimum K, T, J, and R/S.
4. **Be able to articulate 3-wire vs 4-wire RTD** in two sentences.
5. **Have one worked uncertainty analysis** at the ready. Your own data, your own sensors.
6. **One real failure story** — a sensor that lied, a test that didn't close, a rig you had to redesign.
7. **Standards and certs vocabulary** from Section 1.5 — know the names.

---

*Living document. Add what you learn from each interview, especially the questions you didn't expect.*
