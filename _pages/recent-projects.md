---
layout: archive
title: "Recent Projects"
permalink: /recent-projects/
author_profile: true
---

This is where I write down what I am working on at the Biointerfaces Laboratory. We make magnetoelectric materials, and a big part of my job is building the electronics and setups that tell us whether they actually work. The newest story comes first.

## Teaching our measurement setup to read pellets

Most of our samples are nanoparticles, and for those the measurement is quite simple in principle. A pair of Helmholtz coils puts a magnetic field around the sample, a pickup coil collects what the sample gives back, and a lock-in amplifier pulls that tiny signal out of the noise. Everything is read live on a computer. The diagram shows the signal path as it looks today, with a pellet as the sample.

![Measurement system schematic for pellets](/CV/images/lockin_measurement_setup_pellet.svg)

*The signal path for pellets. (1) USB connection to the PC, (2) reference signal to the amplifier, (3) drive current through the Helmholtz coils, (4) pellet signal to the preamp, (5) amplified signal to the lock-in. For nanoparticle samples a pickup coil takes the place of the pellet.*

![Helmholtz coil simulation](/CV/images/helmholtz_simulation.png)

*A COMSOL simulation of the Helmholtz pair, showing the magnetic flux density in a 2D axisymmetric cross-section. The field is fairly uniform between the coils, where the sample sits.*

### The problem with pellets

Then the lab started pressing solid pellets, bismuth ferrite for example, and the setup had to learn something new. A pellet has no coil. It is a small capacitor of a few tens of picofarads, and at 500 Hz it looks like a source of almost 9 MΩ. That is a very weak, very high impedance source, so whatever reads it must take next to no current from it.

The amplifier I had been using for the coil was an AD620, and with the pellets it simply did not behave. The signal came out visibly bent. So I went back to the drawing board and built a new preamp around the INA121, which has a FET input made for exactly this kind of source. Before soldering anything I modelled it in LTspice and compared it with the AD620.

![Block diagram of the preamp](/CV/images/preamp_block_diagram.png)

*Where the preamp sits between the sample and the lock-in amplifier.*

The comparison was mostly about noise. At the top of the band the INA121 is limited by the pellet itself, which is as good as it gets. At lower frequencies the bias resistors start to matter, and that is where the AD620 falls apart. A bigger bias resistor, 4.7 GΩ instead of 470 MΩ, helps the INA121 a lot and does nothing for the AD620.

![LTspice model, noise and transient runs](/CV/images/preamp_figure_results.png)

*A, the LTspice model. B, simulated input noise, with the pellet's own noise as the dotted line. C, transient runs for the INA121 (a to f) and the AD620 (g to l), each with both bias resistors. D, the raw LTspice plot window.*

In simulation the INA121 reaches about 85 nV/√Hz at 500 Hz, close to the 72 nV/√Hz of the pellet itself, while the AD620 is roughly seven times noisier. Next I will build the board and measure it with a 36 pF capacitor in place of the pellet.

## A day of coils and magnetic fields

I organized and taught a one-day workshop for FAU students. In the morning we went through magnetic fields, coil design and magnetic nanoparticles. In the afternoon the participants modelled a coil in COMSOL, measured its field with a probe, a pickup coil and an oscilloscope, and compared the measurement with their simulation.

<!--
Add slide images here once the PNG files are in /CV/images/, then remove the comment marks.

![Workshop agenda](/CV/images/workshop_agenda.png)

*The six modules of the workshop, from electromagnetism and coil design to the practical demonstration.*

![Workshop coil model](/CV/images/workshop_coil_model.png)

*A slide from the workshop on modelling a coil in COMSOL and comparing the centre field with a probe measurement.*
-->

## Ongoing work

### Coils for wireless nanoparticle stimulation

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

### Core–shell magnetoelectric nanoparticles in simulation

The nanoparticles we care about most have a magnetic core and a piezoelectric shell. In a field the core deforms, and the strain makes the shell produce a voltage. I simulate this for CoFe₂O₄–BaTiO₃ in COMSOL, in a static field of 220 mT, to see how the shell thickness changes the potential and the stress. A thinner shell gives the highest potential, about 0.53 mV at a shell radius of 10 nm against 0.36 mV at 20 nm.

![Nanoparticle simulation](/CV/images/np_simulation_combined.png)

*A CoFe₂O₄–BaTiO₃ nanoparticle in a static 220 mT field, for shell radii of 10, 15 and 20 nm. Top row shows the electric potential and bottom row the von Mises stress, each with its own color scale. The material system follows Duran Toro et al., ACS Applied Nano Materials 8(43), 20676–20684, 2025.*

### A tool to keep the stimulator and the microscope in sync

When we image cells under the microscope while stimulating them, the stimulus and the camera have to agree on time. I built the TTL Sync Controller for this. It synchronizes the stimulator with the microscope camera and checks the timing between them. It controls a Keysight 33210A function generator over VISA and logs the stimulus and camera TTL signals with an AD3 logger. The recording can wait for the camera's start signal, the stimulus then starts after a set baseline and runs for the chosen number of trials, and at the end the tool writes a timing report.

![TTL Sync Controller](/CV/images/ttl_sync_controller.png)

*Stimulus and session settings at the top and the live TTL signals of the stimulus and the camera below.*
