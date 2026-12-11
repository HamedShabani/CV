---
layout: archive
title: "Recent Projects"
permalink: /recent-projects/
author_profile: true
---

## Current Work

### Measurement system for magnetoelectric nanoparticles

I work on the electronics of a measurement system that characterizes the magnetoelectric response of nanoparticles. A Helmholtz coil creates a magnetic field around the sample, a pickup coil collects the signal from the particles, and a lock-in amplifier picks it out of the noise. The signal is read out live on a computer.

![Measurement system schematic](/CV/images/lockin_measurement_setup.svg)

*Signal path of the measurement system: (1) USB connection to the PC, (2) reference signal to the amplifier, (3) drive current through the Helmholtz coils, (4) pickup coil signal to the preamp, (5) amplified signal to the lock-in.*

![Helmholtz coil simulation](/CV/images/helmholtz_simulation.png)

*COMSOL simulation of the Helmholtz coil pair: magnetic flux density in a 2D axisymmetric cross-section. The field is fairly uniform between the two coils, where the sample is placed.*

### Coil design for wireless nanoparticle stimulation

I design electromagnetic coils for stimulating nanoparticles, from micrometer-scale to centimeter-scale coils, for low and high frequencies, with a focus on keeping tissue heating within safe limits. Using COMSOL, I iterate on different coil geometries to understand how they influence both the magnetic field strength and the temperature distribution. The micrometer-scale coil array is currently at the design and simulation stage.

**Low frequency: optimizing the coil size**

At low frequencies, I use the simulation to optimize the size of the coil, so that it gives the magnetic field strength I need over the region where the particles are.

![Low-frequency coil simulation](/CV/images/coil_low_frequency_combined.png)

*COMSOL simulation for optimizing the coil size at low frequencies: magnetic flux density in a 2D cross-section (a) and in a 3D cross-section (b).*

**High frequency, with a magnetic core**

![High-frequency coil simulation](/CV/images/coil_high_frequency_combined.png)

*COMSOL simulation of a coil with a magnetic core at high frequency: (a) magnetic flux density in 3D, (b) electric field, (c) temperature after 30 s.*

**Custom-made coil for the microscope setup**

For the microscope setup we make our own coils. The photo shows a coil being wound with enamelled copper wire on a hand winding machine with a turn counter.

![Custom coil for the microscope setup](/CV/images/coil_microscope_winding.png)

*A custom coil for the microscope setup, wound with enamelled copper wire on a hand winding machine.*

### Simulation of core–shell magnetoelectric nanoparticles

CoFe₂O₄–BaTiO₃ core–shell nanoparticles turn a magnetic field into an electric potential. The magnetic core deforms in the field, and the strain makes the piezoelectric shell produce a voltage. I simulate this in COMSOL in a static field of 220 mT to see how the shell thickness changes the potential and the mechanical stress. In my simulations, a thinner shell gives the highest potential, about 0.53 mV at a shell radius of 10 nm compared with 0.36 mV at 20 nm.

![Nanoparticle simulation](/CV/images/np_simulation_combined.png)

*COMSOL simulation of a CoFe₂O₄–BaTiO₃ core–shell nanoparticle in a static (DC) magnetic field of 220 mT, for shell radii of 10, 15 and 20 nm. Top: electric potential. Bottom: von Mises stress. Each panel uses its own color scale. Material system as in Duran Toro et al., ACS Applied Nano Materials 8(43), 20676–20684, 2025.*

### Lab automation software

I built a software tool, the TTL Sync Controller, that synchronizes the stimulator with the microscope camera and checks the timing between them. It controls a Keysight 33210A function generator over VISA and logs the stimulus and camera TTL signals with an AD3 logger. The recording can be armed to wait for the camera's start signal, and the stimulus then starts after a set baseline and runs for the chosen number of trials. At the end, the tool produces a timing report.

![TTL Sync Controller](/CV/images/ttl_sync_controller.png)

*The TTL Sync Controller: stimulus settings and session settings at the top, and the live TTL signals of the stimulus and the camera below.*

### Workshop on coil design and magnetic field measurement

In October 2026 I organized and taught a one-day workshop for students of FAU. The morning covered magnetic fields, coil design and magnetic nanoparticles. In the afternoon, the participants modelled a coil in COMSOL, measured its field with a probe, a pick-up coil and an oscilloscope, and compared the measurement with their simulation.

<!--
Add slide images here once the PNG files are in /CV/images/, then remove the comment marks.

![Workshop agenda](/CV/images/workshop_agenda.png)

*The six modules of the workshop, from electromagnetism and coil design to the practical demonstration.*

![Workshop coil model](/CV/images/workshop_coil_model.png)

*Slide from the workshop: modelling a coil in COMSOL and comparing the centre field with a probe measurement.*
-->
