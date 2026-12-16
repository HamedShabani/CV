---
layout: single
title: "Noise Blog"
permalink: /noise-explorer/
author_profile: false
---

Noise decides what you can measure when the signal is tiny. This page is a short guide to where noise comes from in a low-frequency preamp for a high-impedance sensor, with small interactive tools. Move the sliders and watch what changes: noise density to a real reading, how noise sources add, why low frequency is hard, and which amplifier suits your sensor.

It goes with my write-up [A low-noise preamp for high-impedance transducers](/CV/low-noise-preamp-for-high-impedance-transducers/). You can also [open the tool on its own page](/CV/tools/noise-explorer.html).

<div markdown="0">
<iframe id="noise-frame" src="/CV/tools/noise-explorer.html" title="Noise Explorer" style="width:100%;height:3400px;border:0;display:block" loading="lazy"></iframe>
<script>window.addEventListener('message',function(e){if(e.origin===location.origin&&e.data&&e.data.noiseExplorerHeight){document.getElementById('noise-frame').style.height=(e.data.noiseExplorerHeight+10)+'px';}});</script>
</div>
