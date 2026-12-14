---
layout: archive
title: "Recent Projects"
permalink: /recent-projects/
author_profile: true
---

Notes from my work at the Biointerfaces Laboratory, where we make magnetoelectric materials and build the electronics to measure them. The newest note comes first.

## The measurement system, and a new preamp for pellets


I work on the electronics of a system that measures the magnetoelectric response of our materials. A Helmholtz coil creates a magnetic field around the sample, a sensor collects the signal, and a lock-in amplifier picks it out of the noise. The signal is read out live on a computer.

![Measurement system schematic for pellets](/CV/images/lockin_measurement_setup_pellet.svg)

*The signal path for pellets. (1) USB connection to the PC, (2) reference signal to the amplifier, (3) drive current through the Helmholtz coils, (4) pellet signal to the preamp, (5) amplified signal to the lock-in. For nanoparticle samples a pickup coil takes the place of the pellet.*

![Helmholtz coil simulation](/CV/images/helmholtz_simulation.png)

*A COMSOL simulation of the Helmholtz pair, showing the magnetic flux density in a 2D axisymmetric cross-section. The field is fairly uniform between the coils, where the sample sits.*

### Block 4, the preamp

For nanoparticles the sensor is a pickup coil. For the solid transducers our lab makes, such as bismuth ferrite pellets, the sensor is the pellet itself, a capacitive source of about 8.8 MΩ at 500 Hz. The AD620 I used with the coil distorted the signal here, so I designed a new preamp around the INA121 with a FET input and compared the two in LTspice.

![Block diagram of the preamp](/CV/images/preamp_block_diagram.png)

*The signal chain for a pellet. A drive coil sweeps a field up to 500 Hz and the preamp feeds the lock-in amplifier.*

![LTspice model of the preamp](/CV/images/preamp_schematic.png)

*The LTspice model with the pellet, the bias network, the instrumentation amplifier and the supplies.*

![Simulated input noise](/CV/images/preamp_noise_spectrum.png)

*Simulated input noise with the transducer loss included. The dotted line is the noise of the transducer itself.*

![Transient runs for the INA121 and the AD620](/CV/images/preamp_time_domain_panels.png)

*Transient runs in LTspice for three inputs, 500 µV at 10 Hz (left), 100 µV at 100 Hz (middle) and 500 µV at 100 Hz (right). Rows show the input and output of the INA121 (a to f) and of the AD620 (g to l), each with a 470 MΩ and a 4.7 GΩ bias resistor. Noise was added at the amplifier inputs.*

![The original LTspice plot window](/CV/images/preamp_time_domain.png)

*The original LTspice plot window for the 500 µV, 100 Hz runs, with the output at the top, the input in the middle and both at the bottom.*

- At 500 Hz the INA121 reaches about 85 nV/√Hz, close to the 72 nV/√Hz of the transducer itself. The AD620 is about 7 times noisier, and 17 times at 10 Hz.
- A 4.7 GΩ bias resistor cuts the INA121 noise at 10 Hz by about 2.8 times. It does not help the AD620, because its input current noise flows through the larger resistor.
- With a 500 µV, 100 Hz input the INA121 output noise is about 0.11 mV rms and the AD620 output noise is 1.8 to 5.7 mV rms.

Everything here is simulated. The real loss of a pellet rises toward low frequency, so the real noise below 500 Hz will be somewhat higher. Next I will measure the output noise of an INA121 board with a 36 pF capacitor in place of the transducer.

## A workshop on coils and magnetic fields

*October 2026*

I organized and taught a one-day workshop for FAU students. The morning covered magnetic fields, coil design and magnetic nanoparticles. In the afternoon the participants modelled a coil in COMSOL, measured its field with a probe, a pick-up coil and an oscilloscope, and compared the measurement with their simulation.

<!--
Add slide images here once the PNG files are in /CV/images/, then remove the comment marks.

![Workshop agenda](/CV/images/workshop_agenda.png)

*The six modules of the workshop, from electromagnetism and coil design to the practical demonstration.*

![Workshop coil model](/CV/images/workshop_coil_model.png)

*A slide from the workshop on modelling a coil in COMSOL and comparing the centre field with a probe measurement.*
-->

## Ongoing work

### Coils for wireless nanoparticle stimulation

I design coils for stimulating nanoparticles, from micrometer to centimeter scale and for low and high frequencies, always with tissue heating in mind. In COMSOL I try different geometries to see how they change the field strength and the temperature. The micrometer coil array is still at the design and simulation stage.

**Low frequency, optimizing the coil size.** At low frequencies I use the simulation to find the coil size that gives the field I need over the region where the particles are.

![Low-frequency coil simulation](/CV/images/coil_low_frequency_combined.png)

*Magnetic flux density in a 2D cross-section (a) and a 3D cross-section (b).*

**High frequency, with a magnetic core.**

![High-frequency coil simulation](/CV/images/coil_high_frequency_combined.png)

*A coil with a magnetic core at high frequency. (a) Magnetic flux density in 3D, (b) electric field, (c) temperature after 30 s.*

**A custom coil for the microscope setup.** For the microscope setup we make our own coils. The photo shows one being wound with enamelled copper wire on a hand winding machine with a turn counter.

![Custom coil for the microscope setup](/CV/images/coil_microscope_winding.png)

*Winding a custom coil with enamelled copper wire.*

### Core–shell magnetoelectric nanoparticles in simulation

CoFe₂O₄–BaTiO₃ core–shell nanoparticles turn a magnetic field into an electric potential. The magnetic core deforms in the field, and the strain makes the piezoelectric shell produce a voltage. I simulate this in COMSOL in a static field of 220 mT to see how the shell thickness changes the potential and the stress. A thinner shell gives the highest potential, about 0.53 mV at a shell radius of 10 nm against 0.36 mV at 20 nm.

![Nanoparticle simulation](/CV/images/np_simulation_combined.png)

*A CoFe₂O₄–BaTiO₃ nanoparticle in a static 220 mT field, for shell radii of 10, 15 and 20 nm. Top row shows the electric potential and bottom row the von Mises stress, each with its own color scale. The material system follows Duran Toro et al., ACS Applied Nano Materials 8(43), 20676–20684, 2025.*

### A tool to keep the stimulator and the microscope in sync

I built the TTL Sync Controller, which synchronizes the stimulator with the microscope camera and checks the timing between them. It controls a Keysight 33210A function generator over VISA and logs the stimulus and camera TTL signals with an AD3 logger. The recording can wait for the camera's start signal, the stimulus then starts after a set baseline and runs for the chosen number of trials, and at the end the tool writes a timing report.

![TTL Sync Controller](/CV/images/ttl_sync_controller.png)

*Stimulus and session settings at the top and the live TTL signals of the stimulus and the camera below.*
