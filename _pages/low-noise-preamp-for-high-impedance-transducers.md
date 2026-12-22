---
layout: single
title: "A low-noise preamp for high-impedance transducers"
permalink: /low-noise-preamp-for-high-impedance-transducers/
author_profile: true
---
Today I want to share my experience with the transducers we develop in the biointerfaces lab, where I work as a researcher. They are meant to convert magnetic flux into an electrical signal. The challenge is to build a device that can measure the response of these transducers at different frequencies, so that we can characterize the materials we synthesize.

It may look trivial at first: connect the transducer to a differential amplifier, then read its voltage with a lock-in amplifier. It is harder than it looks. A differential amplifier removes common noise such as power-line pickup, but it cannot fix the real problem: the transducer is capacitive and has a high impedance. My frequency range of interest is below 1000 Hz, and down there the impedance is huge and the pellet delivers only a tiny current.

So we need a preamplifier that can read the signal without disturbing it. An amplifier that draws current from the source turns that current into noise across the high impedance, and the signal ends up looking noisy. Before building anything I want to learn what the limit is and which components give the least distortion.

In this post I will go through my simulations and share what I learned about getting a clean output when the signal is only a few microvolts. First, a quick look at what "high impedance" really means.

## What is a high-impedance transducer?

A capacitor has an impedance of 1/(2πfC). That number gets big fast when the capacitance is small and the frequency is low:

| Capacitance | Impedance at 10 Hz | Impedance at 1 kHz |
| --- | --- | --- |
| 1 nF (a larger film) | 16 MΩ | 160 kΩ |
| 100 pF | 160 MΩ | 1.6 MΩ |
| 36 pF (my pellet) | 440 MΩ | 4.4 MΩ |

So the source cannot drive any current, and everything you connect to it matters. Five things usually bite:

- **The amplifier input** must be much higher than the source, and it needs a path for its small bias current.
- **That bias path** (a big resistor to ground) makes noise, and it forms a high-pass filter with the sensor.
- **The amplifier's current noise** flows through the huge source impedance and becomes voltage noise.
- **Cables** add capacitance in parallel and quietly divide the signal.
- **Leakage, humidity, dirt and 50 Hz pickup** all act on a node that cannot fight back.

## Meet the two amplifiers: INA121 and AD620

To read the transducer I need a preamp, and I want to compare two candidates. Both are *instrumentation amplifiers*: a small chip that amplifies the difference between two inputs and ignores what is common to both, like power-line hum. That is exactly the differential front end I want before the lock-in.

- **AD620** is the classic. It is cheap, found everywhere, and has very low voltage noise, about 9 nV/√Hz. Its inputs are bipolar transistors, so it draws a small current from the source, and that current is noisy: about 100 fA/√Hz.
- **INA121** is built for sources like mine. Its inputs are FETs, so the input current is only picoamps and its current noise is about 1 fA/√Hz, 100 times lower. In exchange its voltage noise is higher, about 20 nV/√Hz. It also runs on a low supply, which suits the 5 V USB supply of my lock-in.

**Why test them against each other?** They stand for two ideas: a low-voltage-noise chip against a low-current-noise chip. With a low-impedance source the AD620 would win easily. With a source of hundreds of megaohms the current noise gets multiplied by that huge impedance, so my guess is that the INA121 wins. I want to see how big the difference is, and whether it is big enough to matter. Everything in this post is simulated in LTspice, none of it is measured yet.

## From noise density to what you actually read

Here is the part that confused me for a long time. Every noise number in this post is a *density*, in nV/√Hz. But a meter never shows you a density. It shows you a voltage. What connects the two is the bandwidth you measure in, and it is simpler than it sounds.

Think of the density as rain on a roof: so much water per square metre. The bandwidth is the size of your roof, and a wider roof catches more. There is one twist. Noise at different frequencies is independent, so it adds up as *power*, not as voltage. Power goes as density² × bandwidth, so the voltage you read goes as **density × √bandwidth**. Open the band 100 times wider and you get 10 times more noise voltage, not 100.

![A 20 Hz sine of 1.5 microvolt peak read with 100 nV per root hertz noise in bandwidths of 50, 200 and 1000 Hz, with the distribution of a single reading beside each trace](/CV/images/noise-density-to-reading.png)

*A 20 Hz sine of 1.5 µV peak, read through three bandwidths with the same 100 nV/√Hz of noise. The curve on the right shows how much a single reading can wander. Its width is the rms noise. The noise is simulated white noise, cut at the stated bandwidth.*

So the bandwidth is the knob you control. Same noise density in all three plots, yet in a narrow band the little sine rides on a calm background, and in a wide band the same noise swallows it. That is exactly why a lock-in is so useful: it throws away all the bandwidth you do not need.

## Where the noise sneaks in

Here is the input of my amplifier, drawn the way noise sees it. I refer everything back to the pellet voltage, which is the input, so every noise below is in "pellet volts". The four numbered sources are the ones I simulate in LTspice.

![Equivalent circuit: pellet with loss resistor, bias resistor to ground and amplifier input, with four numbered noise sources and the values used in the LTspice model](/CV/images/noise-sources-circuit.png)

*The four noise sources between the pellet and the amplifier. All four are simulated in LTspice.*

Sources 1 and 3 are voltages. Sources 2 and 4 are currents, and a current has to flow through something before you can see it. It flows through the source impedance Z, so it shows up as i·|Z|. That is exactly where a high-impedance source hurts.

Three things make a high-impedance source tricky:

- **Currents turn into voltages.** Sources 2 and 4 are tiny currents, a few femtoamperes, which is only thousands of electrons per second. Through a 1 kΩ source that is nothing. Through a source of hundreds of megaohms the very same current becomes microvolts. Same current, a source a million times bigger.
- **The source makes its own noise.** Source 1 is part of the sensor, so no amplifier can take it away. It is the floor. If it is the loudest source, a better amplifier changes nothing.
- **The signal is divided before it is amplified.** The pellet capacitance and the amplifier's input capacitance form a little divider, so some signal is lost. At low frequency the pellet and the bias resistor form a high-pass filter, and below its corner (a few hertz in my case) the signal simply disappears.

A bigger bias resistor means less noise current and a lower corner, which is great. The catch is that the amplifier's own bias current flows through it and makes a DC offset, so the resistor cannot grow forever.

## Who is the loudest?

This is my estimate for the INA121 with 470 MΩ bias resistors, from the formulas and not from LTspice. Each colored line is one source and the thick black line is their total. The loudest line wins.

![Noise at the pellet against frequency for each of the four sources and their total, for the PVDF film and the BFO pellet with the INA121 and 470 MΩ bias resistors](/CV/images/noise-by-source.png)

*Estimated noise at the pellet by source. PVDF film: 37 pF and a constant loss tangent of 0.035, so its pellet-loss line is probably too low at 10 Hz. BFO pellet: series resistance and impedance read from the analyzer at 10 Hz, 100 Hz and 1 kHz, joined with straight lines on the log plot.*

What I read from it: for the PVDF film at low frequency the bias resistor (purple) is the loudest, so a bigger resistor would help there. For the BFO pellet the pellet's own loss (red) is the loudest everywhere in my band, so neither a bigger resistor nor a better amplifier will lower the noise. The amplifier's own noise (green and amber) is small in both cases. Now let me introduce the two samples.

## Meet my two sources

I have two high-impedance samples on my bench, a PVDF film and a bismuth ferrite pellet. I measured both with an Analog Discovery 3 impedance analyzer (1 V, 1 MΩ reference resistor). All numbers below are read off these plots, so they are rounded.

![My bismuth ferrite pellet on a slide, connected by a twisted pair of wires to the Analog Discovery 3 impedance analyzer adapter](/CV/images/pellet-ad3-setup.jpg)

*My bismuth ferrite pellet on its slide, wired with a twisted pair to the Analog Discovery 3 impedance analyzer, which is how I measured the impedance below.*

**The PVDF film is the well-behaved one.** Its impedance falls as a perfectly straight 1/f line over almost six decades, which is exactly what a capacitor does, and its phase stays close to −90°. A textbook capacitor.

![Analog Discovery 3, PVDF film, 500 Hz to 5 MHz: capacitance (top) and phase (bottom)](/CV/images/pvdf-capacitance.png)

![Analog Discovery 3, PVDF film, 10 Hz to 5.6 MHz: impedance (top) and phase (bottom)](/CV/images/pvdf-impedance.png)

It is about 37 pF at 500 Hz, and at 10 Hz it sits near 430 MΩ. Two things to watch. Below about 150 Hz the analyzer flags "Resistor too low", because the film is far above its 1 MΩ reference, so down there I trust the capacitance more than the phase. And the spike in the phase near 50 Hz is most likely the mains. When your source is hundreds of megaohms, it picks up the whole room.

**The bismuth ferrite pellet is the interesting one: it is not a clean capacitor.** At high frequency it behaves: about 25 pF, flat from 50 kHz to 25 MHz (that includes leads and clips unless the analyzer was compensated).

![Analog Discovery 3, bismuth ferrite pellet, 50 kHz to 25 MHz: capacitance (top) and phase (bottom)](/CV/images/bfo-capacitance-50k-25M.png)

But my band is 1 Hz to 1 kHz, and there it behaves very differently:

![Analog Discovery 3, bismuth ferrite pellet, 1 Hz to 1 kHz: impedance and series resistance (top) and phase (bottom)](/CV/images/bfo-impedance-1Hz-1kHz.png)

The impedance does not fall as 1/f. Over three decades it only drops by a factor of about 12, and the phase is −20° to −62°, nowhere near −90°. So in my band the pellet is a leaky, lossy source, with much of its impedance plain resistance. The analyzer flags "Resistor too low" below about 8 Hz, so I trust the part above that more. Here is what I read off the plot (rounded):

| Frequency | Impedance | Phase | Series resistance | Thermal noise of that resistance |
| --- | --- | --- | --- | --- |
| 10 Hz | about 26 MΩ | −20° | about 24 MΩ | about 630 nV/√Hz |
| 100 Hz | about 15 MΩ | −38° | about 11 MΩ | about 430 nV/√Hz |
| 1 kHz | about 3.7 MΩ | −62° | about 1.7 MΩ | about 170 nV/√Hz |

The last column is my own arithmetic, sqrt(4kT·Rs) at 300 K. The big surprise is the impedance at 10 Hz: about 26 MΩ, not the 440 MΩ a clean 36 pF capacitor would give. That changes the story:

- **The pellet makes a lot of noise by itself,** several hundred nV/√Hz at low frequency, far more than the 72 nV/√Hz my simulation used.
- **The amplifier's current noise matters less than I feared,** because it flows through tens of megaohms and not hundreds. In fact the bias resistors add more current noise than the chip does. With the INA121 the pellet is the limit. With the AD620 its 100 fA current noise still sits about four times above the pellet at 10 Hz.

**What this means for my simulation.** My LTspice runs use a clean 36 pF capacitor with a small loss. That fits the PVDF film but not the pellet. The pellet needs its own source model, and I have not built it yet. The pellet numbers here come from reading plots, not from a simulation.

**How I estimate thermal noise.** Every resistor hisses. Its charge carriers jiggle with temperature and make a tiny random voltage, sqrt(4kT·R) per root hertz, with 4kT = 1.66×10⁻²⁰ at 300 K. A rule of thumb I use all the time: 1 MΩ gives about 129 nV/√Hz, and the noise grows with the square root of R.

A lossy capacitor is a capacitor with a small resistor Rs in series, so it hisses too. How big is Rs? The loss tangent D tells you: D = Rs / Xc, with Xc = 1/(2πfC). And you can get D from the analyzer's phase: D = tan(90° − |phase|).

Worked example, PVDF film at 500 Hz, phase −88°, C = 37 pF:

1. D = tan(2°) = 0.035
2. Xc = 1 / (2π · 500 Hz · 37 pF) = 8.6 MΩ
3. Rs = D · Xc = 0.035 · 8.6 MΩ = 300 kΩ
4. Noise = sqrt(1.66×10⁻²⁰ · 3.0×10⁵) = 7.1×10⁻⁸ V/√Hz, which is about 70 nV/√Hz

In a 100 Hz bandwidth that is 70 nV × √100 = 0.7 µV rms. For the pellet I skip steps 1 to 3 and read Rs straight from the analyzer's Rs trace.

**Where the 72 nV/√Hz in my model comes from.** I took a loss tangent of 0.035 and 36 pF at 500 Hz, which gives a series resistance of 309 kΩ and 72 nV/√Hz. Here is the same calculation with my measurements, rounded and read off the plots:

| Sample | Frequency | Series resistance Rs | Thermal noise of Rs |
| --- | --- | --- | --- |
| PVDF film | 10 Hz | about 43 MΩ (weak: D is only about 0.1 there) | about 850 nV/√Hz |
| PVDF film | 100 Hz | about 1.7 MΩ (D about 0.04, C 37 pF) | about 170 nV/√Hz |
| PVDF film | 500 Hz | about 300 kΩ (D about 0.035, C 37 pF) | about 70 nV/√Hz |
| PVDF film | 1 kHz | about 155 kΩ (D about 0.035, C 36 pF) | about 50 nV/√Hz |
| BFO pellet | 10 Hz | about 24 MΩ (read from the analyzer) | about 630 nV/√Hz |
| BFO pellet | 100 Hz | about 11 MΩ (read from the analyzer) | about 430 nV/√Hz |
| BFO pellet | 500 Hz | about 3 MΩ (interpolated) | about 220 nV/√Hz |
| BFO pellet | 1 kHz | about 1.7 MΩ (read from the analyzer) | about 170 nV/√Hz |

For the PVDF film I computed Rs from the phase and the capacitance. For the pellet I read Rs straight from the analyzer. Treat all of it as a good estimate (20 to 30% uncertainty), and the PVDF numbers below 150 Hz as the weakest, because of that "Resistor too low" flag.

Three things stand out. First, 72 nV/√Hz is right for the PVDF film near 500 Hz, and only there. Second, the film's own noise rises quickly towards low frequency, as 1/√f. Third, the pellet is the noisier source everywhere in my band, about three times at 500 Hz. Next to it the INA121's own noise is small, so the pellet sets the floor.

## My example: a bismuth ferrite pellet

A bismuth ferrite (BiFeO₃) pellet is a tiny capacitor, a few tens of picofarads, that gives a tiny voltage when you drive it. It cannot push any current, so the amplifier that listens to it must barely touch it, and every bit of noise in that amplifier lands in your measurement. Before I solder anything, I simulated two amplifiers in LTspice, the INA121 and the AD620. This post shows what I did, what I found, and what I still do not know.

## The short version

- **The INA121 is much quieter.** At 10 Hz it has 17 to 47 times less noise than the AD620, depending on the bias resistor.
- **A bigger bias resistor helps only the INA121.** Going from 470 MΩ to 4.7 GΩ lowers its noise at 10 Hz by about 2.8 times. The AD620 gains nothing, because its own current noise is the problem.
- **Near 500 Hz the INA121 almost reaches the noise of the source itself.** The pellet model gives 72 nV/√Hz; the INA121 is 84 to 94, the AD620 about 710.
- **In the time domain** the INA121 gives a clean sine, while the AD620's sine sits in about 1.3 mV rms of noise.
- **Plot twist:** when I measured my real pellet, it was lossier than the clean capacitor I simulated. That makes the pellet itself the loudest thing in my band.
- **Everything on the amplifier side is simulated.** Nothing is measured yet, and my time simulation is off below 80 Hz.

## Why a pellet is hard to measure

Picture a 36 pF capacitor at 10 Hz: about 440 MΩ. That is an enormous source impedance. The amplifier input has to be much higher still, and the two bias resistors that keep the input at the right DC level (470 MΩ or 4.7 GΩ) are in the same league. Their noise current flows through this big impedance and becomes voltage noise. So a quiet amplifier is not enough: its current noise matters as much as its voltage noise.

The pellet also wastes a little energy every cycle. I model that with a small loss resistor (a loss tangent of 0.035 at 500 Hz) and, yes, that resistor makes noise too.

I am not the first to worry about this. The INA121 datasheet shows this exact case in its Figure 3: a crystal or ceramic transducer, with a resistor from each input to ground so the input bias current has a path. My circuit does the same, but with 470 MΩ or 4.7 GΩ instead of the 1 MΩ in the picture, because 1 MΩ would short-circuit a 36 pF pellet at low frequency.

![Datasheet Figure 3, top circuit: a crystal or ceramic transducer on an INA121 with a bias resistor from each input to ground](/CV/images/datasheet-fig3-ceramic-transducer.png)

*From the Burr-Brown / TI INA121 datasheet (SBOS078), Figure 3. © Texas Instruments, shown for reference.*

## The circuit

![LTspice schematic with four blocks: pellet, input network, three op-amp instrumentation amplifier with load, and supplies](/CV/images/ltspice-schematic.png)

This is my LTspice schematic. It has four blocks:

1. **Pellet:** a voltage source in series with the 36 pF capacitor and the loss resistor.
2. **Input network:** two bias resistors to the mid-rail, and the input capacitances of the amplifier.
3. **Amplifier:** three op-amps, a classic instrumentation amplifier, gain 1 + 50 kΩ / 5.6 kΩ = 9.93, on a single 5 V supply with a 2.5 V mid-rail.
4. **Supplies.**

I run the same circuit with both amplifiers by changing one parameter, so the only differences are the amplifier values below. The five noise sources for the time simulation are not drawn: they are text lines in the file, connected through small breaks in the wires.

| Value | INA121 | AD620 |
| --- | --- | --- |
| Input current noise | 1 fA/√Hz | 100 fA/√Hz |
| Input voltage noise (differential, per amplifier pair) | 21 nV/√Hz | 9 nV/√Hz |
| Common-mode input capacitance (each input) | 12 pF | 2 pF |
| Differential input capacitance | 1 pF | 2 pF |

The AD620 has less voltage noise, but 100 times more current noise. With a pellet, that is the number that hurts.

## Step 1: run it in LTspice

LTspice can look at the circuit in two ways:

- **Noise analysis (`.noise`):** the noise at every frequency from 1 Hz to 1 kHz, referred back to the pellet voltage. LTspice adds the thermal noise of every resistor and the amplifier noise numbers by itself.
- **Transient run (`.tran`):** the signal over time, like an oscilloscope. Here LTspice adds no noise at all.

So for the time simulation I added five noise sources by hand:

- bias resistor noise plus amplifier current noise, one source at each input;
- amplifier voltage noise, one series source at each input;
- the pellet loss noise, 72 nV/√Hz at a loss tangent of 0.035.

The run lasts 6 s and the noise is generated at 50,000 values per second, so it reaches 1 kHz. The test signal is a 500 µV sine at 20 Hz or at 200 Hz. Here is the LTspice plot window of the 200 Hz run:

![LTspice plot window of the 200 Hz run, 3.76 to 4.00 s: V(out) above and V(inp) below for the stepped cases, with the SINE source settings 0 V offset, 500 uV amplitude, 200 Hz](/CV/images/ltspice-plot-window-200hz.png)

There is a sine on noise, and some cases wander slowly. To look at this properly I export the waveforms and the `.noise` table as text files and analyse them in Python. The rest of this post is that analysis.

## Step 2: what the noise analysis says

The INA121 is far quieter than the AD620: 17 times at 10 Hz with 470 MΩ, and 47 times with 4.7 GΩ. By 1 kHz the gap shrinks to about 4 times. This is the noise referred back to the pellet voltage, pellet loss included:

| Frequency | INA121, 470 MΩ (nV/√Hz) | INA121, 4.7 GΩ (nV/√Hz) | AD620, 470 MΩ (nV/√Hz) | AD620, 4.7 GΩ (nV/√Hz) |
| --- | --- | --- | --- | --- |
| 1 Hz | 18,800 | 6,650 | 313,000 | 313,000 |
| 10 Hz | 1,880 | 669 | 31,300 | 31,300 |
| 100 Hz | 203 | 101 | 3,130 | 3,130 |
| 1 kHz | 78 | 76 | 322 | 322 |

![Noise referred to the pellet voltage against frequency, INA121 and AD620](/CV/images/noise-vs-frequency.png)

The noise falls roughly as 1/f up to a few hundred hertz, because the bias resistor noise is divided by the tiny pellet capacitance: the lower the frequency, the bigger the impedance. Near 1 kHz the INA121 flattens at a floor of about 76 nV/√Hz that does not care about the bias resistor. The AD620 gets nothing from the bigger resistor, because its 100 fA current noise is the real problem.

The datasheet agrees about the chip itself. Its noise curve is flat near 20 nV/√Hz above 100 Hz at gain 100 and rises towards low frequencies. That is the voltage noise of the chip alone. The large numbers in my table at 1 to 10 Hz therefore come mostly from the current noise and the bias resistors working on the pellet impedance, not from the chip's voltage noise.

![Datasheet noise curve: input-referred voltage noise against frequency for gains 1, 10, 100 and 1000](/CV/images/datasheet-noise-curve.png)

*From the Burr-Brown / TI INA121 datasheet (SBOS078), typical performance curves. © Texas Instruments, shown for reference.*

## How small a signal can I see?

With the INA121 and 4.7 GΩ, a 10 Hz pellet signal of about 1 µV peak (0.95 to be exact) equals the noise in a 1 Hz band. The AD620 needs 44 µV. The table shows the peak signal that equals the noise in the stated bandwidth, from the 10 Hz values above. A narrower band means a longer measurement.

| Case | Equal to noise in 1 Hz (µV peak) | Equal to noise in 0.1 Hz (µV peak) |
| --- | --- | --- |
| INA121, 470 MΩ | 2.7 | 0.84 |
| INA121, 4.7 GΩ | 0.95 | 0.30 |
| AD620, 470 MΩ | 44 | 14 |
| AD620, 4.7 GΩ | 44 | 14 |

A signal about 3 times larger than these values is clearly visible in a spectrum or after a lock-in.

## Step 3: does the time simulation agree?

This was the check I cared about most. If the noise I added by hand is right, the time simulation must give the same noise as LTspice's own noise analysis. Lines are the noise analysis, dots are the time simulation:

![Noise at the pellet against frequency: noise analysis (lines) and time-domain simulation (dots) for AD620 with 470 MΩ, INA121 with 470 MΩ and INA121 with 4.7 GΩ, with the pellet loss noise line and a marker at 500 Hz](/CV/images/noise-analysis-vs-time-simulation.png)

At 500 Hz the picture I wanted to see appears: the INA121 comes down onto the pellet's own noise, and the AD620 stays about 10 times above it.

| Case (450 to 550 Hz, pellet with loss) | Simulation (nV/√Hz) | Noise analysis (nV/√Hz) |
| --- | --- | --- |
| INA121, 470 MΩ | 94 | 85 |
| INA121, 4.7 GΩ | 84 | 77 |
| AD620, 470 MΩ | 714 | 635 |
| AD620, 4.7 GΩ | 713 | 634 |

**Where it agrees.** Between 400 and 600 Hz the simulation is within 3 to 4% of the noise analysis in all four cases, and from 80 Hz to 1 kHz it is within about 15%.

**Where it does not.** Below 80 Hz the simulation is simply wrong: about 1.6 times too high at 10 to 20 Hz. I do not know why yet. An earlier long run with slower noise matched well from 10 to 50 Hz, so I probably need a different noise generator, or a second slow source.

## Watching the signal in time

With a 500 µV input the INA121 output is a clean sine in both runs. The AD620 output carries noise of about 1.3 mV rms, which is 30% of its 4.6 mV sine. Dark lines are 470 MΩ and light lines 4.7 GΩ; the two INA121 curves lie on top of each other.

![V(out) from the LTspice runs, five periods from t = 3 s, for INA121 and AD620 with 470 MΩ and 4.7 GΩ bias resistors, 20 Hz and 200 Hz runs](/CV/images/vout-time-traces.png)

| Case | Sine at V(out) (mV peak) | Noise at V(out), 10 to 1000 Hz, simulation (µV rms) | Noise analysis (µV rms) |
| --- | --- | --- | --- |
| INA121, 470 MΩ | 4.15 | 74 | 54 |
| INA121, 4.7 GΩ | 4.16 | 33 | 27 |
| AD620, 470 MΩ | 4.59 | 1,300 | 920 |
| AD620, 4.7 GΩ | 4.59 | 1,360 | 950 |

The sine is the fitted component between 2.5 and 6 s and agrees with the value I calculate from the circuit gain to within 1%. The noise is what is left after removing the sine, added up over 10 to 1000 Hz. It is 23 to 44% above the noise analysis because of the error below 80 Hz; from 80 Hz to 1 kHz the two agree within 15%.

The 4.7 GΩ resistor lowers the INA121 noise by 2.2 times (74 to 33 µV rms) and changes the AD620 noise by only 5% (1.30 to 1.36 mV rms).

## Can a lock-in find the signal?

A lock-in multiplies the signal by a sine and a cosine at the signal frequency and averages. I did exactly that on the simulated V(out), with windows that start at 2.5 s, and compared the amplitude with the one I calculate from the circuit gain. The numbers are the difference in percent.

| Case, run | 0.5 s | 1 s | 2 s | 3.5 s |
| --- | --- | --- | --- | --- |
| INA121, 470 MΩ, 20 Hz | 0.0 | 0.4 | 0.0 | 0.0 |
| INA121, 4.7 GΩ, 20 Hz | 0.2 | 0.3 | 0.1 | 0.0 |
| AD620, 470 MΩ, 20 Hz | -0.2 | 6.2 | -0.1 | 0.1 |
| AD620, 4.7 GΩ, 20 Hz | 5.8 | 11.4 | 1.8 | 0.6 |
| INA121, 470 MΩ, 200 Hz | 0.0 | 0.0 | 0.0 | 0.0 |
| INA121, 4.7 GΩ, 200 Hz | 0.0 | 0.0 | 0.0 | 0.0 |
| AD620, 470 MΩ, 200 Hz | 0.6 | 0.5 | 0.1 | 0.2 |
| AD620, 4.7 GΩ, 200 Hz | 1.2 | 1.0 | 0.3 | 0.2 |

The INA121 gets the amplitude to within 0.4% in every window. The AD620 is within 2% with windows of 2 s or longer, but off by up to 11% with a 1 s window at 20 Hz. Remember that each case is one noise draw, so the numbers do not fall smoothly with window length. My 500 µV signal is also big: the error scales roughly with noise divided by signal, so a signal 100 times smaller gives errors about 100 times larger. The larger AD620 errors at 20 Hz and 4.7 GΩ probably come from the start-up drift below, but I did not test that.

## Two things that surprised me

**1. A drift at the start of every run.** V(out) starts at −13 mV (INA121, 470 MΩ) to −2.16 V (AD620, 4.7 GΩ) and decays to zero, with a time constant of about 0.4 s at 4.7 GΩ and a few milliseconds at 470 MΩ.

![V(out) against time on a log axis, for INA121 and AD620 with 470 MΩ and 4.7 GΩ bias resistors](/CV/images/start-up-drift.png)

The cause is a trick of the simulation, not of the amplifier. LTspice starts from a DC operating point. At that moment time is zero and the random generator gives one value, which the solver treats as a constant current. Through the bias resistor that current makes a DC voltage at the input (11 mV for the AD620 at 470 MΩ and 111 mV at 4.7 GΩ, which is the same 24 pA in both). It then discharges through the resistor and the input capacitance. I leave out the first 2.5 s. A fix could be to multiply each noise source by `u(time-1u)`, so that it is zero at the operating point; I have not tested it.

**2. The "random" noise is the same in every run.** LTspice's `white()` is a fixed pseudo-random sequence. All eight cases and both test frequencies use the same numbers, so the 20 Hz and 200 Hz runs have noise power that agrees to 1.00 and lie on top of each other:

![Spectrum of the time-domain noise at V(out) for the 20 Hz and 200 Hz runs against the noise analysis, INA121 and AD620, 470 MΩ and 4.7 GΩ bias resistors](/CV/images/noise-spectrum-20-200hz.png)

Two different parts of one run also share the same fine structure in the spectrum (correlation 0.75 of the wiggles around the smooth curve, where independent noise would give about 0). So each run is a single draw, and a later part of the same run is not a second one.

## What I do not know yet

- **It is not measured.** The pellet capacitance, the loss and the amplifier values come from datasheets and estimates.
- **Below 80 Hz the time simulation is wrong,** and I have not found why.
- **One random draw.** Every case uses the same random numbers, so the cases are not independent.
- **The noise scale factor** was set between 3 and 40 Hz. Above 1 kHz the simulated noise is not checked.

## What is next

1. A bench measurement: the INA121 board with a 36 pF capacitor and a loss resistor in place of the pellet, to compare with the 72 nV/√Hz line.
2. A simulation with a 1 µV signal, the size I really care about.
3. A run with different noise offsets, to see whether the shared fine structure comes from `white()`.
4. The start-up fix, and a noise source that is right below 80 Hz.
5. Then the real pellet: its capacitance and loss tangent with an LCR meter, and the cable and shielding problems that every high-impedance setup has.

**Update:** I turned the INA121 into a board, powered from USB. The story is in the next post: [From simulation to a real preamp board](/CV/preamp-pcb-board/).
