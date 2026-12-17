---
layout: single
title: "Hum: the outside noise a high-impedance preamp picks up"
permalink: /external-noise-for-high-impedance-transducers/
author_profile: true
---
In my [last post](/CV/low-noise-preamp-for-high-impedance-transducers/) I looked at the noise that comes from *inside* the circuit: resistors and amplifier chips. That noise is random, it has a density in nV/√Hz, and you can reduce it by choosing a quiet amplifier and averaging for longer.

This post is about the noise that comes from *outside*. It is a different animal. A pellet of 36 pF with hundreds of megaohms around it is a perfect antenna, and the mains hum it picks up is not random at all. It is a clean sine wave. It has an *amplitude*, not a density, and averaging longer does not make it smaller.

Everything here is simulated in LTspice, and the amplifier side is not built or measured yet. The post goes in this order: what the different kinds of noise are and which one dominates, how I modelled them, what LTspice says, and at the end a small tool where you can play with the numbers.

## First, a quick note on decibels

I kept being confused by dB, so here is the short version. A decibel compares two numbers by their ratio, on a log scale.

- For **voltages**: dB = 20 · log10(V2 / V1)
- For **power**: dB = 10 · log10(P2 / P1)

The 20 and the 10 are the same rule, because power goes as voltage squared. So 20 dB is always 10 times in voltage and 100 times in power.

| dB | Voltage ratio | Power ratio |
| --- | --- | --- |
| 0 | 1 | 1 |
| 3 | 1.41 | 2 |
| 6 | 2 | 4 |
| 20 | 10 | 100 |
| −20 | 0.1 | 0.01 |
| −60 | 0.001 | 0.000001 |

Positive means "bigger than", negative means "smaller than". I will use dB when the ratio is big.

## What do we want to measure?

I need an example signal so that I can compare everything with it. The pellet sits inside a coil that drives it, and the pellet answers at the drive frequency. For the simulation I picked an invented example: **2 µV peak at 137 Hz**. I chose 137 Hz on purpose, because it is not a multiple of 50 Hz, so mains hum cannot hide on top of it. These numbers are my assumption, not a measurement.

## What kinds of noise are there?

Two families. They look different in time and in frequency, and they are measured differently.

![Top: random noise as a jagged trace and hum as a clean sine. Bottom: random noise as a flat band in the spectrum, hum as a single line at 50 Hz](/CV/images/ext-noise-kinds.png)

*Random noise is described by a density, in nV/√Hz. For a bandwidth B, the noise is density × √B. Independent sources add as power. Hum has an amplitude, in volts.*

### Four random sources in my circuit

![Schematic of one preamp input: the pellet loss in purple, the bias resistor to mid-rail in blue, amplifier voltage noise in green in series with the input, and amplifier current noise in orange from the input to ground, each with its share of the output noise power](/CV/images/ext-noise-sources.png)

*The percentages are the share of the output noise power for the INA121 with 470 MΩ (LTspice `.noise`, near 137 Hz).*

## Which random noise dominates, and why?

![Horizontal bars with the share of random noise power at the output: INA121 with 470 MΩ is 77 % bias resistors and 18 % pellet loss; with 4.7 GΩ it is 25 % bias resistors and 60 % pellet loss; AD620 is 100 % amplifier current noise in both cases](/CV/images/ext-noise-share.png)

*Share of the random noise power at the output, from the LTspice `.noise` export near 137 Hz. The total density is written at the end of each bar.*

- **INA121, 470 MΩ: the bias resistors.** Their small noise current flows through the high input impedance of a 36 pF pellet.
- **INA121, 4.7 GΩ: the pellet itself.** A bigger resistor makes less current noise, so what remains is the floor set by the pellet's loss.
- **AD620: its own current noise, 100 %.** 100 fA/√Hz is far above everything else. That is why the INA121 is the right chip here.
- **Voltage noise hardly matters (2 to 7 %).** A high-impedance source is limited by current noise.

**And the hum?** In 1 Hz, the INA121 (470 MΩ) has about 1.4 µV rms of random noise at the output, and the signal is 11.7 µV rms, so the signal is about 8 times the noise. The hum is 0.374 V peak, about 190,000 times the noise. Averaging does not remove it; only its frequency (50 Hz against 137 Hz) does.

## Two ways the hum gets in

Mains wiring puts out two things, and my sensor catches both:

- **An electric field (capacitive pickup).** The 230 V wire and my input are two conductors with air between them, which is a capacitor, even if it is a very small one. A small current flows through it into the input. I assumed a stray capacitance of 0.01 pF. The current is I = 2πf · C · V = 2π · 50 · 0.01 pF · 325 V ≈ 1 nA. That is tiny, but the input impedance is tens of megaohms, so it becomes a voltage. Referred back to the sensor, it acts like **45 mV** in series with the pellet.
- **A magnetic field (inductive pickup).** The leads and the pellet form a loop. A changing field through the loop induces a voltage, exactly like a one-turn coil: V = 2πf · B · A. With 0.5 µT (a plausible stray field near mains wiring, my assumption) and a loop of 100 cm², that is 2π · 50 · 0.5 µT · 100 cm² = **1.6 µV**.

![Three panels with different vertical scales: the 137 Hz pellet signal at 2 microvolt, the magnetic hum at 1.6 microvolt and the electric hum at 45 millivolt](/CV/images/ext-three-sources-at-sensor.png)

*The three signals at the sensor, each with its own vertical scale. Look at the units: µV, µV and mV. The electric hum is about 20,000 times the signal before the amplifier has done anything.*

The values 0.01 pF, 0.5 µT and 100 cm² are examples to get the size right. A real lab will be different, and the tool at the end lets you change them.

The pellet sits inside my drive coil, so there are really four possible pickups: {power line, drive coil} × {electric, magnetic}. The two from the drive coil are at the *same frequency* as the signal, so no filter can separate them by frequency. I have not simulated them yet. Here I only use the power line.

## How I modelled it in LTspice

I added three things to the schematic from the last post. Here is a simplified drawing of the idea:

![Simplified drawing: pellet signal and magnetic hum sources in series with the pellet, a mains wire connected through stray capacitors to the two inputs, and the in-amp with five probe points](/CV/images/ext-hum-circuit.png)

1. **Signal source, `Vsig`.** A sine of 2 µV at 137 Hz in series with the pellet.
2. **Magnetic hum, `Vind`.** A second voltage source in series with the pellet: a sine at 50 Hz with amplitude `2·pi·f·B·A`. A magnetic field through a loop is exactly a voltage source in the loop, so this is the correct model.
3. **Electric hum, `Vmain` + `Cstray`.** A 230 V mains source (325 V peak) connected to the input through a 0.01 pF capacitor.

And one more capacitor, which turned out to be the most interesting part:

4. **`Cstray2 = kb × Cstray`** from the same mains source to the *other* input. The number **kb** says how much of the hum reaches the second input compared with the first. With kb = 0 the hum goes to one input only. With kb = 1 it goes to both inputs equally.

The important lines in the file are these:

```
.param Vm=325 Cstr=0.01p fmains=50
.param Bpk=0.5u Aloop=100e-4 Vemf={2*pi*fmains*Bpk*Aloop}
.param Vs=2u fsig=137
.param acs={run==1} acm={run==2} aci={run==3}
.step param run list 1 2 3
.step param kb list 0 0.5 0.9 0.99 1
.ac dec 100 5 2k
```

The sweep uses `.ac`. Each source is set to 1 V in its own run (`run` = 1 signal, 2 electric hum, 3 magnetic hum), so the voltage at any node is directly the *gain* from that source. I multiply by the real amplitude afterwards: 325 V for the mains, 1.57 µV for the magnetic hum and 2 µV for the signal. Together with the amplifier and the bias resistor, that makes 60 runs, and LTspice finishes them in less than a minute. For the time plots below I used `.tran 0 0.5 0 20u` instead; the file has both lines and I switch between them.

I also drew the pellet branch as real symbols: the loss noise source `Bnp`, then `Vind`, then `Vsig`, in series. Before that I had them hidden in text lines, and I could not see what was connected to what.

Two LTspice lessons from this:

- **`.noise` ignores the hum.** The noise analysis only knows about random noise. The 50 Hz sources are invisible to it. So the noise plots from my last post do not contain hum, and nothing in them changes when I change kb. For hum I need `.ac` or `.tran`. The reverse is also true: `.ac` has no random noise, which is why the noise shares above come from `.noise` and the hum results below come from `.ac`.
- **The time step matters.** I first ran `.tran` without a maximum step, and the random noise sources (made for 50,000 samples per second) were wrong. The last number in `.tran 0 0.5 0 20u` is the maximum step, 20 µs, and it fixed that.

## What it looks like

Here is the plot window from LTspice for the transient run: the output on top, the input below, for all the steps. The big sine on the output is the hum.

![LTspice plot window: V(out) above and V(inp) below, with large 50 Hz sines of the hum for all stepped cases](/CV/images/ext-ltspice-plot.png)

You will not find the signal in this plot, and that is the point. The hum is several hundred millivolts and the signal is microvolts.

In numbers, at the output (peak values; the signal is quoted at 50 Hz, and at 137 Hz it is within 1 %):

| Case | Signal | Magnetic hum | Electric hum, kb = 0 |
| --- | --- | --- | --- |
| INA121, 470 MΩ | 16.6 µV | 13.0 µV | 0.374 V |
| INA121, 4.7 GΩ | 16.6 µV | 13.1 µV | 0.375 V |
| AD620, 470 MΩ | 18.3 µV | 14.3 µV | 0.412 V |
| AD620, 4.7 GΩ | 18.3 µV | 14.4 µV | 0.413 V |

Three things stand out.

- **The amplifier does not matter for hum.** All four cases are within about 10 % of each other. The hum arrives at the *input*, before any amplifier choice can help. The INA121 beat the AD620 by a factor of 7 to 50 for random noise, and here it makes no difference.
- **The electric hum is about 22,000 times the signal** (87 dB), at the output.
- **The magnetic hum is about as big as the signal.** It is small, but it is not negligible: with a larger loop or a stronger field it can be bigger than the signal.

## The hum should cancel. Why does it not?

An instrumentation amplifier subtracts its two inputs, so what is the same on both inputs disappears. That is called *common-mode rejection*. My hum can only cancel if it arrives on both inputs equally, and that is what kb tests.

| kb | Electric hum at the output | Compared with the signal |
| --- | --- | --- |
| 0 (one input only) | 374 mV | 22,000× bigger |
| 0.5 | 187 mV | 11,000× |
| 0.9 | 37 mV | 2,200× (67 dB) |
| 0.99 | 3.7 mV | 220× (47 dB) |
| 1 (identical) | about 0 | — |

The hum at the output is simply (1 − kb) × 374 mV. Even a 99 % match leaves a hum 220 times the signal. To get the hum *below* the signal, the two inputs must match to better than 0.005 %, and a real build never does.

![Electric hum at the output against the mismatch between the two inputs, for an ideal amplifier and for one with 100 dB common-mode rejection, with the signal and noise levels as lines](/CV/images/ext-kb-matching.png)

*The orange line is my LTspice model: the hum falls in step with the mismatch, with no floor. A real amplifier has a floor. The dashed line shows one with 100 dB of common-mode rejection, an example number, not a datasheet value for either chip.*

To see how it gets there, I ran the sweep with five values of kb. The two panels show the hum at the two input pins and at the output, for the INA121 with 470 MΩ:

![Left: 50 Hz hum at the inp and inn pins against kb. Right: hum at the output against 1 minus kb on log axes, for INA121 and AD620, with the pellet signal and the magnetic hum as horizontal lines](/CV/images/ext-kb-sweep.png)

*LTspice AC results, 470 MΩ bias resistors. The output hum is a straight line on log axes: ten times better matching gives ten times less hum.*

| kb | Hum at inp | Hum at inn | Hum at the output |
| --- | --- | --- | --- |
| 0 | 135 mV | 101 mV | 373.8 mV |
| 0.5 | 185 mV | 168 mV | 186.9 mV |
| 0.9 | 226 mV | 222 mV | 37.4 mV |
| 0.99 | 235 mV | 234 mV | 3.74 mV |
| 1 | 236 mV | 236 mV | 2 nV |

Notice what happens at the input pins. When kb goes up, the hum on the *second* input grows, so *both* inputs carry about 235 mV, and the amplifier is happy because only the difference counts. The hum is still there at the inputs; it is just no longer in the output. The AD620 curve lies on top of the INA121 curve (412 mV at kb = 0, 4.1 mV at kb = 0.99). The bias resistor changes the pin voltages, for example the AD620 with 4.7 GΩ has 0.79 V on `inp` at kb = 0, but the output hum is nearly the same (413 mV).

Two honest remarks:

- **kb = 1 giving zero is a model artifact.** LTspice uses ideal op-amps and my two input networks are identical, so the cancellation is perfect (the 2 nV in the table is numerical rounding). A real amplifier is not perfect. With 100 dB of rejection, even a perfect match still leaves about 23 µV of hum (9.93 × 0.24 V ÷ 100,000), more than my signal.
- **kb = 0 is probably closer to reality for a floating pellet.** The pellet is connected to one input through a very high impedance, and the second input sees a different environment. My guess is that the truth lies between kb = 0 and kb = 1, closer to 0. I can only find out by measuring.

## The same story in time and in frequency

In the time domain, with kb = 0 the output is a huge 50 Hz sine. With kb = 1 it is flat, and the 137 Hz signal shows up inside the random noise. The blue line is the 137 Hz part that I fitted to the data. It has an amplitude of 16.7 µV, and the expected value is 16.6 µV. So the signal is really in the data, but it is buried in about 75 µV rms of noise, and you can only read it with a lock-in or by averaging.

![Left: preamp output over 40 ms with kb = 0, a large 50 Hz sine, and kb = 1, flat. Right: with kb = 1 the output is noise with the small 137 Hz signal inside it](/CV/images/ext-time-hum-vs-signal.png)

In the frequency domain the hum is one spike, and everything else is the noise floor:

![Amplitude spectrum of the output: with kb = 0 a tall spike at 50 Hz, with kb = 1 a much lower one, and the noise floor and the 137 Hz line below](/CV/images/ext-hum-spectrum.png)

*The spike looks wide because of the analysis window (0.4 s). The real hum is a single line.* With kb = 0 the 50 Hz line is 0.374 V, and the noise floor between 300 Hz and 1 kHz is 2.4 µV: a ratio of about 160,000.

## What this means for the measurement

- **Frequency separates the hum from the signal.** A lock-in at 137 Hz with a 1 Hz bandwidth hardly sees a 50 Hz tone. In the tool below, with a fourth-order lock-in filter (my assumption), the electric hum ends up about 68 dB *below* the signal. That is the good news.
- **But hum still costs range.** The hum at the output, before the lock-in, is 0.37 V. The output of my amplifier can swing ±2.5 V on the 5 V supply, and the converter after it has a limited range. The 0.37 V of hum here takes 15 % of that swing. If the hum is larger it fills the range, and the signal is lost in the quantisation.
- **Pickup at the drive frequency is a different problem.** Hum from my own coil is at the signal frequency. Filtering does nothing. Only geometry helps: a small, twisted or gradiometric loop, a shield, a guard around the input, and subtracting a measurement without the pellet.
- **A shield or distance wins directly.** The electric hum is proportional to the stray capacitance. Ten times less capacitance is ten times less hum, for every amplifier.

## Try it yourself

This tool recomputes the same circuit live, with the same numbers as the LTspice results above. It has four parts: the circuit with five probe points, the sliders with one big trace window that shows every pin, a large drawing of the in-amp with a small scope at each pin, and what reaches the lock-in. You can change kb, the stray capacitance, the field, the loop area, the signal frequency, the lock-in bandwidth and a finite CMRR.

<div markdown="0">
<iframe id="hum-frame" src="/CV/tools/external-noise-explorer.html" title="Hum Explorer" style="width:100%;height:3300px;border:0;display:block" loading="lazy"></iframe>
<script>window.addEventListener('message',function(e){if(e.origin===location.origin&&e.data&&e.data.humExplorerHeight){document.getElementById('hum-frame').style.height=(e.data.humExplorerHeight+10)+'px';}});</script>
</div>

You can also [open the tool on its own page](/CV/tools/external-noise-explorer.html). Its numbers match my LTspice results: for the INA121 with 470 MΩ, signal gain 8.284 and 0.3738 V of electric hum with kb = 0 (and 3.7 mV with kb = 0.99, as in the sweep).

Here are the pin waveforms from the tool, with kb = 0, on the full scale and then zoomed in on the signal so that the hum runs off the scale:

![The five pins of the instrumentation amplifier over 40 ms on a full scale: all show the 50 Hz hum](/CV/images/ext-pins-full.png)

![The same five pins zoomed in on the signal and the noise, with the hum off the scale](/CV/images/ext-pins-zoom.png)

## What I do not know yet

- **None of this is measured.** The 0.01 pF, the 0.5 µT, the 100 cm² and the 2 µV are examples. The real stray capacitance and field in my lab are unknown. A first measurement is easy: connect the input to a capacitor and a loss resistor instead of the pellet and look at the 50 Hz line.
- **The coil pickup is missing.** I still need the drive frequency and the field at the pellet to simulate the coil's own electric and magnetic pickup.
- **Real kb and real common-mode rejection.** My model has ideal op-amps and an adjustable kb. The truth comes from a measurement.
- **Not simulated yet: random noise of the hum path.** The `.noise` shares above ignore the mains, and the `.ac` hum ignores random noise. I combine them only in the time plots and the tool.
- **One odd case.** The time simulation of the AD620 with 4.7 GΩ shows much more slow noise than the AC analysis predicts, about 0.3 V rms at the output. I have not found the reason, so I do not trust that one case.
- **Not yet covered:** ground loops, cable and leakage effects, and radio-frequency pickup.

## What is next

1. A bench measurement of the hum with the input connected to a 36 pF capacitor, with and without a shield.
2. The drive coil's own pickup, at the drive frequency.
3. A lock-in demonstration: the signal at 137 Hz and at 200 Hz, with and without the hum.
4. Ground loops and cables, which are the next big source of trouble for a node that cannot fight back.
