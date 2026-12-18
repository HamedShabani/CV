---
layout: archive
title: "Recent Projects"
permalink: /recent-projects/
author_profile: true
---

I work at the Biointerfaces Laboratory, where we make magnetoelectric materials. These are materials that turn a magnetic field into an electric signal, and they could one day be used to stimulate cells without wires. My job is mostly the engineering around them, the measurement electronics, the coils and the software that tie the experiments together. This page collects what I am working on.

**Start here**

- [A low-noise preamp for high-impedance transducers](/CV//low-noise-preamp-for-high-impedance-transducers/): how I chose and simulated a preamp for a ceramic pellet, a very high-impedance source.
- [Noise in low-frequency preamps for high-impedance sensors](/CV/noise-explorer/): an interactive guide to where noise comes from and how to pick an amplifier for your sensor.
- [Hum: the outside noise a high-impedance preamp picks up](/CV/external-noise-for-high-impedance-transducers/): how mains hum gets into a pellet sensor, how I modelled it in LTspice, and an interactive tool to see it at every pin of the amplifier.

The sections below cover the measurement setup, coils, nanoparticle simulations and the microscope sync tool.

## Measuring how well a material responds

Whenever the lab makes a new material, we want to know how much voltage it gives for a given magnetic field. For that I look after a lock-in measurement setup. A computer and the lock-in board generate a reference signal, an amplifier drives it through a pair of Helmholtz coils, and the sample sits in the field between them. Its tiny response goes through a preamp back into the lock-in, which pulls it out of the noise and sends it to the computer.

![Measurement system schematic for pellets](/CV/images/lockin_measurement_setup_pellet.svg)

*The signal path for a pellet sample. (1) USB connection to the PC, (2) reference signal to the amplifier, (3) drive current through the Helmholtz coils, (4) pellet signal to the preamp, (5) amplified signal to the lock-in. For nanoparticle samples a pickup coil takes the place of the pellet.*

### A new preamp for pellets

The weak link was the preamp. Nanoparticles are read with a pickup coil, but a pressed pellet, bismuth ferrite for example, is a very different source. I measured mine with an Analog Discovery 3 impedance analyzer. At high frequency it is a small capacitor of about 25 pF, but in my working band of 1 Hz to 1 kHz it is a lossy, high-impedance source: roughly 26 MΩ at 10 Hz and 3 to 4 MΩ at 500 Hz to 1 kHz. Whatever reads it must take next to no current from it. The AD620 I used with the coil could not do that and the signal came out visibly bent. I built a new preamp around the INA121, which has a FET input, and compared the two in LTspice before touching the bench.

![Block diagram of the preamp](/CV/images/preamp_block_diagram.png)

*Where the preamp sits between the sample and the lock-in amplifier.*

At the top of the band the INA121 is limited by the pellet itself, which is as good as it gets. At lower frequencies the bias resistors start to matter, and that is where the AD620 falls apart.

![LTspice model, noise and transient runs](/CV/images/preamp_figure_results.png)

*A, the LTspice model. B, simulated input noise, with the noise of a clean 36 pF source as the dotted line. C, transient runs for the INA121 (a to f) and the AD620 (g to l), each with both bias resistors. D, the raw LTspice plot window.*

In simulation the INA121 reaches about 85 nV/√Hz at 500 Hz, close to the 72 nV/√Hz of a clean 36 pF source with a small loss, while the AD620 is roughly seven times noisier. My impedance measurements then showed that the real pellet is lossier than that model and makes more noise of its own, roughly 200 nV/√Hz at 500 Hz by my estimate, so the pellet rather than the amplifier will set the noise floor. Next I will build the board and measure it with a 36 pF capacitor in place of the pellet.

[Read the full write-up: how I simulated the two preamps and what I learned about high-impedance transducers.](/CV//low-noise-preamp-for-high-impedance-transducers/)

### From simulation to a board

The next step was a real board, so I designed the preamp as a PCB in KiCad. It is small, 44 × 34 mm, and runs from the 5 V of the lock-in board. A little buffer makes a 2.5 V middle level, which lets the INA121 work from that single supply. A 5.6 kΩ resistor sets the gain to about 10.

![The preamp PCB in 3D](/CV/images/preamp_pcb_3d.png)

*The board in KiCad's 3D view. The sample connects on the left, power and output on the right.*

The part I like most is the guard. The two input traces and their bias resistors sit inside a copper region held at the same 2.5 V as the inputs. Stray leakage currents on the board have nowhere to go, so they stay away from the very high-impedance pellet node.

![PCB layout and schematic](/CV/images/preamp_pcb_layout.png)

*Layout, with the guard region on the left around the input pins.*

![Schematic of the preamp board](/CV/images/preamp_pcb_schematic.png)

*The schematic: INA121 with its gain resistor, the 2.5 V buffer and the supply filtering.*

The board is designed but not built or measured yet. The bias resistors start at 100 MΩ and are the first thing I will tune once I can test it with the 36 pF capacitor.

### The field between the coils

The other half of the setup is the field. I simulated the Helmholtz pair in COMSOL to check that the field is fairly uniform where the sample sits.

![Helmholtz coil simulation](/CV/images/helmholtz_simulation.png)

*A COMSOL simulation of the Helmholtz pair, showing the magnetic flux density in a 2D axisymmetric cross-section.*

## Coils for wireless nanoparticle stimulation

A lot of my time goes into coils. I design them for stimulating nanoparticles, from micrometer to centimeter scale and for low and high frequencies, always keeping an eye on tissue heating. In COMSOL I try different geometries and see how they change the field and the temperature. The micrometer coil array is still at the design stage.

**Low frequency.** Here the simulation helps me find the coil size that gives the field I need over the region where the particles are.

![Low-frequency coil simulation](/CV/images/coil_low_frequency_combined.png)

*Magnetic flux density in a 2D cross-section (a) and a 3D cross-section (b).*

**High frequency, with a magnetic core.** Adding a core concentrates the field, but at high frequency it also changes the heating, so I look at both together.

![High-frequency coil simulation](/CV/images/coil_high_frequency_combined.png)

*A coil with a magnetic core at high frequency. (a) Magnetic flux density in 3D, (b) electric field, (c) temperature after 30 s.*

**A custom coil for the microscope setup.** The microscope setup needs coils that fit around it, so we make our own. The photo shows one being wound with enamelled copper wire on a hand winding machine with a turn counter.

![Custom coil for the microscope setup](/CV/images/coil_microscope_winding.png)

*Winding a custom coil with enamelled copper wire.*

## Core–shell nanoparticles in simulation

The nanoparticles we care about most have a magnetic core and a piezoelectric shell. In a field the core deforms, and the strain makes the shell produce a voltage. I simulate this for CoFe₂O₄–BaTiO₃ in COMSOL, in a static field of 220 mT, to see how the shell thickness changes the potential and the stress. A thinner shell gives the highest potential, about 0.53 mV at a shell radius of 10 nm against 0.36 mV at 20 nm.

![Nanoparticle simulation](/CV/images/np_simulation_combined.png)

*A CoFe₂O₄–BaTiO₃ nanoparticle in a static 220 mT field, for shell radii of 10, 15 and 20 nm. Top row shows the electric potential and bottom row the von Mises stress, each with its own color scale. The material system follows Duran Toro et al., ACS Applied Nano Materials 8(43), 20676–20684, 2025.*

## Keeping the stimulator and the microscope in sync

When we image cells under the microscope while stimulating them, the stimulus and the camera have to agree on time. I built the TTL Sync Controller for this. It synchronizes the stimulator with the microscope camera and checks the timing between them. It controls a Keysight 33210A function generator over VISA and logs the stimulus and camera TTL signals with an AD3 logger. The recording can wait for the camera's start signal, the stimulus then starts after a set baseline and runs for the chosen number of trials, and at the end the tool writes a timing report.

![TTL Sync Controller](/CV/images/ttl_sync_controller.png)

*Stimulus and session settings at the top and the live TTL signals of the stimulus and the camera below.*

## A workshop on coils and magnetic fields

I organized and taught a one-day workshop for FAU students. In the morning we went through magnetic fields, coil design and magnetic nanoparticles. In the afternoon the participants modelled a coil in COMSOL, measured its field with a probe, a pickup coil and an oscilloscope, and compared the measurement with their simulation.

<!--
Add slide images here once the PNG files are in /CV/images/, then remove the comment marks.

![Workshop agenda](/CV/images/workshop_agenda.png)

*The six modules of the workshop, from electromagnetism and coil design to the practical demonstration.*

![Workshop coil model](/CV/images/workshop_coil_model.png)

*A slide from the workshop on modelling a coil in COMSOL and comparing the centre field with a probe measurement.*
-->
