---
layout: single
permalink: /preamp-pcb-board/
author_profile: true
title: "From simulation to a real preamp board"
excerpt: "One 5 V supply, a 2.5 V reference, a 36 pF pellet. What I drew, what I simulated, and what I still have to measure."
---

*This is the follow-up to [A low-noise preamp for high-impedance transducers](/CV/low-noise-preamp-for-high-impedance-transducers/), where I compared the INA121 and the AD620 in simulation. Here I turn the INA121 into a board.*

I want to read a tiny signal from a ceramic pellet. The pellet is about **36 pF**, so it is a very weak, very high-impedance source. An ordinary input would load it down.

So I made a small preamp board around the **INA121**, an instrumentation amplifier with femtoamp-level input currents.

> **Honest note:** nothing here is built or measured yet. Everything below is a drawing or an LTspice simulation.

## Why one 5 V supply, and why a "virtual ground"

I power the main OLIA lock-in from a **USB cable**. To avoid extra electronics, I decided to power the preamp from the same USB 5 V.

That creates a small problem. USB gives only **0 V and +5 V**. Our signal is an AC wave that swings **above and below zero**. If I put zero volts at the bottom rail (0 V), the negative half of the wave would have nowhere to go. It would be cut off.

The fix is a **virtual ground**: a reference sitting in the middle of the supply, at **2.5 V**. The signal swings around 2.5 V, up to about 5 V and down to about 0 V, and the amplifier sees a normal two-sided signal. The INA121 has a pin made for this, called **REF**. I give it the 2.5 V.

Everything on the board that would normally go to "ground" for the signal goes to this 2.5 V instead.

## The obvious way: two resistors

The first idea is two equal resistors between 5 V and ground. The middle point is 2.5 V. Simple.

```
5 V ──[ 10k ]──┬── 2.5 V
               │
0 V ──[ 10k ]──┘
```

It works on paper, but it is not a smart choice here:

- **It is a weak source.** Two 10 kΩ resistors give an output impedance of about 5 kΩ. Anything that pulls a little current moves the voltage. In my model the REF pin pulls about 30 µA, which already shifts the middle by roughly 0.15 V.
- **It copies the supply noise.** The middle point is just half of whatever the USB 5 V does, ripple included.
- **It adds resistor noise** right at the reference pin.
- **Fixes make it slow.** A big capacitor helps the noise but makes the point slow and hard to keep stable.

I tried a better version with an op-amp (MCP6001) buffering the divider. It works, but it needs about seven extra parts just to stay stable.

## A chip that does exactly this job

The **TLE2426** is a "rail splitter". Give it 5 V and it outputs half of that, **2.5 V**, and it can supply or take current. One chip, a couple of capacitors, done. Its output level is specified by the manufacturer (2.48 to 2.52 V at 5 V).

I made two boards: **rev A** with the MCP6001 buffer and **rev B** with the TLE2426.

## The idea in four lines

1. **Power:** only the lock-in's **5 V**. No second supply.
2. **Reference:** the INA121 needs a "zero" to sit on. I make it **2.5 V**, half of 5 V. Signals swing up and down around it.
3. **Gain:** one resistor, 5.6 kΩ, gives **G = 1 + 50 kΩ / 5.6 kΩ ≈ 9.9**.
4. **Bias:** both inputs are tied to the 2.5 V reference through **470 MΩ**. Large enough not to load the pellet. The input bias current (4 pA typical) only makes about 1.9 mV across it.

## The board

44 × 34 mm, two layers, two M2.5 holes.

![PCB layout in KiCad, rev B](/CV/images/ina121_pcb_layout_revB.png)

![3D view of the board, rev B](/CV/images/ina121_pcb_3d_revB.png)

Things I did on purpose:

- **Inputs are short and isolated.** The pellet side sits on the left, away from the supply parts.
- **A guard ring.** The copper around the input traces is tied to the 2.5 V reference. If dirt or humidity leaks, it leaks to a voltage that is almost the same as the input, so very little current flows.
- **Power is cleaned first.** A ferrite bead and a few capacitors sit between the 5 V in and the chip.
- **Edge clearance.** I moved a capacitor that was too close to the board edge.

This is **rev B**: the 2.5 V reference comes from a TLE2426 (the big DIP-8 chip at the bottom). The first version (rev A) used a small op-amp instead.

## The simulation

Here is the LTspice circuit for rev B: 5 V supply, ferrite bead and capacitors, the TLE2426, and the INA121 with the pellet (36 pF) and 470 MΩ bias resistors.

![LTspice schematic with the TLE2426 reference](/CV/images/ina121_ltspice_tle2426.png)

I simulated the full circuit for both boards. Same amplifier, same gain, only the reference changes.

| | Rev A (MCP6001 buffer) | Rev B (TLE2426) |
|---|---|---|
| Gain, bandwidth | 9.92, 4.7 Hz – 297 kHz | 9.92, 4.5 Hz – 299 kHz |
| REF voltage | 2.500 V | 2.502 V |
| REF impedance at 50 Hz | 3.3 Ω | 0.002 Ω |
| Highest REF impedance | 47 Ω | 1.1 Ω |
| **REF dip from a 1 mA load step** | **36 mV** | **1 mV** |
| Supply ripple reaching REF (100 Hz) | 0.016 | 0.007 |
| Supply current | 0.80 mA | 0.63 mA |

What this says in plain words:

- **The amplifier itself does not change.** Gain and bandwidth are the same on both boards.
- **The reference is much stiffer with the TLE2426.** When I suddenly pull 1 mA from REF, it dips **1 mV instead of 36 mV**.
- **Less supply ripple gets through**, and the board draws a bit less current.

Here is the load-step test on rev A. The plot shows the current in the reference load (about 31 µA, which is 2.5 V / 80 kΩ). The two curves are a 100 µA and a 1 mA step.

![Reference load current after a load step, rev A](/CV/images/ina121_ref_load_step_mcp6001.png)

The REF pin reaches the output with gain 1, while the signal is amplified by about 10, so a dip on REF matters less than one at the input. Still, less is better.

*The models are not the real chips, so I treat these as a sanity check, not a promise.*

## Component list

**Shared by both versions**

| Ref | Value | Package | What it does |
|---|---|---|---|
| U1 | INA121U | SOIC-8 | The amplifier |
| R1, R2 | 470 MΩ | 1206 | Bias inputs to the 2.5 V reference |
| R3 | 5.6 kΩ | 0805 | Sets gain to 9.9 |
| R4 | not fitted | 0805 | Spare across the gain resistor |
| R5 | 100 Ω | 0805 | Protects the output from cable capacitance |
| FB1 | ferrite bead, 120 Ω at 100 MHz | 0805 | Blocks supply noise |
| C1 | 10 µF | 0805 | Supply reservoir |
| C2, C3 | 100 nF | 0805 | Supply decoupling |
| J1 | 3-pin header | 2.54 mm | IN+, REF, IN− |
| J2 | 4-pin header | 2.54 mm | +5 V, GND, OUT, REF |
| H1, H2 | M2.5 hole | | Mounting |

**Reference: TLE2426 (rev B, the board shown above)**

| Ref | Value | Package | Role |
|---|---|---|---|
| U2 | TLE2426IP | DIP-8 | Rail splitter, 5 V in, 2.5 V out |
| C4 | 100 nF | 0805 | Input decoupling |
| C6 | 1 µF | 0805 | Noise reduction pin |
| R8 | 1 Ω | 0805 | Damping with C5 |
| C5 | 10 µF | 0805 | Output capacitor |

*Part numbers for the 470 MΩ resistors and the ferrite bead are still to be picked and checked against stock and datasheets.*

## What is still open

- **Build it and measure the noise.** The simulation does not tell me the real noise.
- **Check the level at the lock-in input.** The output rests at 2.5 V, so I may need AC coupling or a divider for the 3.3 V ADC.
- **Finish the TLE2426 board layout** and run the design checks again.
- **Keep the board clean.** 470 MΩ only works if the board stays clean and dry.

If you spot a mistake, I would like to hear it.
