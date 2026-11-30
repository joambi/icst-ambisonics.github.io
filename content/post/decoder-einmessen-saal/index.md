---
title: "Calibrating the ICST AmbiDecoder in a Hall – Step by Step"
description: "A practical walk-through for calibrating the ICST AmbiDecoder in a concert hall with a MacBook Pro and a MADI or Dante interface: measuring loudspeakers, entering the layout, checking channels, matching level and delay, and saving the preset."
date: 2026-11-30T09:00:00+01:00
year: 2026
month: 2026-11
weight: 34
tags: ["decoder", "calibration", "concert", "madi", "dante", "reaper", "setup", "tutorial"]
key_points:
  - "Calibration means position, channel number, level and timing of every loudspeaker match the decoder layout"
  - "Measure distance, azimuth and height from the listening centre, then enter XYZ or AED in the decoder"
  - "Use the pink-noise speaker test for channels and level, and check that delay is compensated in only one place"
difficulty: "intermediate"
post_kind: "tutorial"
tool: ["AmbiDecoder"]
---

Level: Intermediate | **Audience:** Technicians, composers, sound engineers who play a 7th-order piece in a hall.

This page shows how to calibrate the ICST AmbiDecoder in a hall when you bring a MacBook Pro (Apple Silicon) and play a 64-channel B-format file (7th order, ACN/SN3D) through a MADI or Dante interface.

> [!note]
> This article puts the three decoder steps into a practical hall workflow: **geometry** ([XYZ and AED](/post/xyz-vs-aed-koordinatensysteme/)), **timing** ([scaling and delay compensation](/post/decoder-skalierung-laufzeitkompensation/)) and **tuning** ([the Filter tab](/post/decoder-filter-praxisbeispiele/)). For the interface itself see [ICST Decoder](/icst-ambisonics-plugins/08_icst_decoder/).

**Goal:** every loudspeaker matches the decoder layout in **position**, **channel number**, **level** and **timing**. Then the piece sounds in the hall the way it was composed.

<figure style="margin:1.8rem 0">
<svg xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:480px;height:auto;display:block" viewBox="0 0 480 454" role="img" aria-label="The calibration in six steps: measure geometry, enter layout, check channels, match levels, check timing, listening test and save" font-family="system-ui, -apple-system, Segoe UI, sans-serif" fill="currentColor"><defs><marker id="s2a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs><g stroke="currentColor" stroke-width="1.5"><rect x="70" y="16" width="390" height="52" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="70" y="90" width="390" height="52" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="70" y="164" width="390" height="52" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="70" y="238" width="390" height="52" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="70" y="312" width="390" height="52" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="70" y="386" width="390" height="52" rx="8" fill="currentColor" fill-opacity="0.05"/><line x1="265" y1="68" x2="265" y2="88" marker-end="url(#s2a)"/><line x1="265" y1="142" x2="265" y2="162" marker-end="url(#s2a)"/><line x1="265" y1="216" x2="265" y2="236" marker-end="url(#s2a)"/><line x1="265" y1="290" x2="265" y2="310" marker-end="url(#s2a)"/><line x1="265" y1="364" x2="265" y2="384" marker-end="url(#s2a)"/></g><g fill="#4a8fe0"><circle cx="36" cy="42" r="15"/><circle cx="36" cy="116" r="15"/><circle cx="36" cy="190" r="15"/><circle cx="36" cy="264" r="15"/><circle cx="36" cy="338" r="15"/><circle cx="36" cy="412" r="15"/></g><g fill="#ffffff" font-size="14" font-weight="700" text-anchor="middle"><text x="36" y="47">1</text><text x="36" y="121">2</text><text x="36" y="195">3</text><text x="36" y="269">4</text><text x="36" y="343">5</text><text x="36" y="417">6</text></g><g font-size="14" font-weight="600"><text x="84" y="38">Measure geometry</text><text x="84" y="112">Enter layout in decoder</text><text x="84" y="186">Check channels</text><text x="84" y="260">Match levels</text><text x="84" y="334">Check timing</text><text x="84" y="408">Listening test and save</text></g><g font-size="11.5" fill-opacity="0.75"><text x="84" y="57">Center, front, d / θ / h per loudspeaker</text><text x="84" y="131">Channel index, name, coordinates, Max-rE</text><text x="84" y="205">Sequential test: position and number</text><text x="84" y="279">Pink noise, SPL at center, gain</text><text x="84" y="353">Delay compensation, impulse on all loudspeakers</text><text x="84" y="427">Test file, original file, save preset</text></g></svg>
<figcaption style="font-size:1.3rem;opacity:.8;margin-top:.6rem">The six steps at a glance. The sections below follow this order.</figcaption>
</figure>

---

## Preparation

**Bring:**

- Material: 64-channel WAV (7th order, ACN/SN3D) and a short test file. At 48 kHz / 24 bit the file exceeds 4 GB after roughly 7–8 minutes; save it as WAV64 or RF64 in that case.
- MacBook Pro with power adapter, REAPER (Apple Silicon version) and the ICST Ambisonics Plugins **installed and tested in advance**.
- Cables and adapters for the interface (MADI: USB interface and MADI cable; Dante: Ethernet adapter and, if needed, a Dante Virtual Soundcard licence).
- Measuring tools: laser distance meter, tape measure, tripod, SPL meter (C-weighting, slow). Optional: measurement microphone with analysis software.

**Clarify with the hall's technicians beforehand:**

- Number of loudspeakers and the **patch**: output channel → loudspeaker (list or plan).
- Loudspeaker coordinates or a CAD plan (this saves the measuring step). A list with azimuth, elevation and distance can be imported directly as CSV.
- Sample rate and clock master (MADI: 48 kHz for 64 channels).
- Where the hall already corrects delay, EQ or level (amplifier DSP, matrix). **Compensate delay in one place only**, either in the decoder or in the hall DSP.
- Subwoofers: agree on bass management and assignment.

---

## Signal path and interface

<figure style="margin:1.8rem 0">
<svg xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:480px;height:auto;display:block" viewBox="0 0 480 556" role="img" aria-label="Signal flow: a 64-channel WAV file runs through a REAPER track into the ICST AmbiDecoder, then via Core Audio and the MADI or Dante interface to the loudspeakers" font-family="system-ui, -apple-system, Segoe UI, sans-serif" fill="currentColor"><defs><marker id="s1a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs><g stroke="currentColor" stroke-width="1.5"><rect x="60" y="20" width="360" height="56" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="60" y="112" width="360" height="56" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="60" y="204" width="360" height="56" rx="8" fill="#4a8fe0" fill-opacity="0.16" stroke="#4a8fe0" stroke-width="2.5"/><rect x="60" y="296" width="360" height="56" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="60" y="388" width="360" height="56" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="60" y="480" width="360" height="56" rx="8" fill="currentColor" fill-opacity="0.05"/><line x1="240" y1="76" x2="240" y2="110" marker-end="url(#s1a)"/><line x1="240" y1="168" x2="240" y2="202" marker-end="url(#s1a)"/><line x1="240" y1="260" x2="240" y2="294" marker-end="url(#s1a)"/><line x1="240" y1="352" x2="240" y2="386" marker-end="url(#s1a)"/><line x1="240" y1="444" x2="240" y2="478" marker-end="url(#s1a)"/></g><g text-anchor="middle" font-size="14" font-weight="600"><text x="240" y="44">WAV file</text><text x="240" y="136">REAPER track (64 channels)</text><text x="240" y="228">ICST AmbiDecoder (7th order)</text><text x="240" y="320">Core Audio output 1 … N</text><text x="240" y="412">MADI or Dante interface</text><text x="240" y="504">Converters · amplifiers · loudspeakers</text></g><g text-anchor="middle" font-size="11.5" fill-opacity="0.75"><text x="240" y="63">7th order · 64 channels · ACN / SN3D</text><text x="240" y="155">Master send off · hardware out 1–64</text><text x="240" y="247">Max-rE · positions · delay · gain</text><text x="240" y="339">Output channel n → loudspeaker n</text><text x="240" y="431">MADI 64 channels @ 48 kHz · Dante via DVS</text><text x="240" y="523">Channel number = channel index in decoder</text></g><g font-size="11" fill-opacity="0.75"><text x="252" y="97">64 channels B-format</text><text x="252" y="189">64 channels B-format</text><text x="252" y="281">N loudspeaker channels</text><text x="252" y="373">N channels digital</text><text x="252" y="465">N channels digital</text></g></svg>
<figcaption style="font-size:1.3rem;opacity:.8;margin-top:.6rem">Signal path: one 64-channel track goes into the decoder, the decoder outputs one channel per loudspeaker, and the channel numbers go 1:1 to the interface.</figcaption>
</figure>

<figure style="margin:1.8rem 0">
<svg xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:480px;height:auto;display:block" viewBox="0 0 480 312" role="img" aria-label="Two paths from the MacBook Pro to the loudspeakers: A via a USB MADI interface, B via Dante Virtual Soundcard and the Dante network" font-family="system-ui, -apple-system, Segoe UI, sans-serif" fill="currentColor"><defs><marker id="s6a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs><text x="10" y="24" font-size="13" font-weight="700" fill="#4a8fe0">A · MADI</text><text x="10" y="150" font-size="13" font-weight="700" fill="#4a8fe0">B · Dante</text><g stroke="currentColor" stroke-width="1.5"><rect x="10" y="36" width="120" height="54" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="180" y="36" width="120" height="54" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="350" y="36" width="120" height="54" rx="8" fill="currentColor" fill-opacity="0.05"/><line x1="130" y1="63" x2="178" y2="63" marker-end="url(#s6a)"/><line x1="300" y1="63" x2="348" y2="63" marker-end="url(#s6a)"/><rect x="10" y="162" width="120" height="54" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="180" y="162" width="120" height="54" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="350" y="162" width="120" height="54" rx="8" fill="currentColor" fill-opacity="0.05"/><line x1="130" y1="189" x2="178" y2="189" marker-end="url(#s6a)"/><line x1="300" y1="189" x2="348" y2="189" marker-end="url(#s6a)"/></g><g text-anchor="middle" font-size="13" font-weight="600"><text x="70" y="59">MacBook Pro M2</text><text x="240" y="59">MADI interface</text><text x="410" y="59">Hall technology</text><text x="70" y="185">MacBook Pro M2</text><text x="240" y="185">Network switch</text><text x="410" y="185">Dante devices</text></g><g text-anchor="middle" font-size="11" fill-opacity="0.75"><text x="70" y="76">REAPER</text><text x="240" y="76">via USB / TB</text><text x="410" y="76">Converters · amps</text><text x="70" y="202">REAPER + DVS</text><text x="240" y="202">Gigabit Ethernet</text><text x="410" y="202">Converters · amps</text><text x="154" y="55">USB</text><text x="325" y="55">MADI</text><text x="154" y="181">Ethernet</text><text x="325" y="181">Dante</text></g><g font-size="11.5"><text x="10" y="112">48 kHz → 64 channels · 96 kHz → only 32 per MADI link</text><text x="10" y="238">Routing in Dante Controller: DVS transmit channels → outputs</text><text x="10" y="256">Clock: only one master on the network</text></g><text x="10" y="292" font-size="12" font-weight="600" fill="#4a8fe0">Sample rate and clock must match everywhere.</text></svg>
<figcaption style="font-size:1.3rem;opacity:.8;margin-top:.6rem">Two possible paths from the Mac to the hall: A via a USB MADI interface, B via Dante.</figcaption>
</figure>

The following interface notes are general guidance. Confirm the details with the hall's technicians. For the ICST Composition Studio setup with an RME MADI interface see [Pre-Installation](/blog/icst-kompositionsstudio-pre-installation/).

### A · MADI

1. Connect the interface via USB and the MADI cable (coaxial or optical) to the hall's system.
2. Set the interface clock source to **MADI** or word clock, matching the hall's master.
3. Choose a sample rate of **48 kHz**. At 88.2/96 kHz one MADI link carries only 32 channels, so 64 channels would need two links.
4. Check that macOS sees all outputs: *Applications → Utilities → Audio MIDI Setup*, select the interface and check the number of output channels (at least as many as loudspeakers).

### B · Dante

1. Connect the Mac to the Dante network via Gigabit Ethernet (adapter for USB-C).
2. Start **Dante Virtual Soundcard (DVS)**, set network interface and sample rate to match the hall network, agree on latency with the technicians, click *Start*.
3. In **Dante Controller**, subscribe the DVS transmit channels 1…N to the outputs of the hall devices. This order later corresponds to the decoder channels.
4. Clock: only one device on the network is master. DVS should not be master unless agreed.

---

## Set up REAPER

1. **Audio device:** *REAPER → Preferences → Audio → Device*. Audio system **Core Audio**, select the interface (or DVS), enter the sample rate, enable outputs **1 to 64** (or up to N). Buffer size 512 or higher: for a concert, safety beats latency.
2. **Create a track** and drag the WAV file onto it. First set *Track channels = 64* in the track's routing window, otherwise not all channels are played.
3. **Insert the decoder:** on this track load the **ICST AmbiDecoder** and set the Ambisonics **order** to 7.
4. **Track routing:** switch off the *Master/Parent send*. Then *Add new hardware output* → Multichannel → **outputs 1–64** (source channels 1–64 to outputs 1–64).
5. **Keep it clean:** no other effects on the master or the track (no limiter, no EQ) unless the sound engineer wants them.

For playing back a finished file one track with the decoder is enough. For sessions with several sources use the three-track structure described on the [decoder page](/icst-ambisonics-plugins/08_icst_decoder/).

> [!warning]
> **Apple Silicon:** REAPER and the plugins must have the same architecture (both arm64 or both Rosetta). If the plugin does not show up, run *Preferences → Plug-ins → VST → Re-scan* and check that REAPER is not running under Rosetta. If macOS blocks the installer, choose "Open Anyway" in *Privacy & Security*.

---

## Enter the layout in the decoder

The fastest route is a ready-made preset of the hall. Otherwise measure the loudspeakers one by one and enter them.

### Measure the geometry

<figure style="margin:1.8rem 0">
<svg xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:480px;height:auto;display:block" viewBox="0 0 480 440" role="img" aria-label="Decoder coordinate system: top view with azimuth clockwise from the front, side view with elevation above ear level" font-family="system-ui, -apple-system, Segoe UI, sans-serif" fill="currentColor"><defs><marker id="s3a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs><text x="20" y="22" font-size="13" font-weight="700">Top view</text><circle cx="240" cy="135" r="90" fill="none" stroke="currentColor" stroke-opacity="0.45" stroke-dasharray="4 4"/><g fill="currentColor" fill-opacity="0.4"><circle cx="240" cy="45" r="5"/><circle cx="328.6" cy="150.6" r="5"/><circle cx="291.6" cy="208.7" r="5"/><circle cx="224.4" cy="223.7" r="5"/><circle cx="166.3" cy="186.7" r="5"/><circle cx="153" cy="111.7" r="5"/><circle cx="195" cy="57" r="5"/></g><g stroke="currentColor" stroke-width="1.5"><line x1="240" y1="135" x2="240" y2="34" marker-end="url(#s3a)"/><line x1="240" y1="135" x2="352" y2="135" marker-end="url(#s3a)"/></g><line x1="240" y1="135" x2="309" y2="77" stroke="#4a8fe0" stroke-width="2.5"/><path d="M240 99 A36 36 0 0 1 267.6 111.9" fill="none" stroke="#4a8fe0" stroke-width="2"/><rect x="303" y="71" width="12" height="12" rx="2" fill="#4a8fe0"/><circle cx="240" cy="135" r="4"/><g font-size="12"><text x="240" y="22" text-anchor="middle">+Y front · 0°</text><text x="358" y="131">+X right</text><text x="358" y="146">90°</text><text x="144" y="139" text-anchor="end">left 270°</text><text x="240" y="243" text-anchor="middle">back 180°</text><text x="321" y="68">Loudspeaker</text><text x="248" y="156" fill-opacity="0.75" font-size="11">Center (ear)</text></g><g font-size="14" font-style="italic" fill="#4a8fe0" font-weight="600"><text x="245" y="118">θ</text><text x="285" y="118">d</text></g><text x="20" y="285" font-size="13" font-weight="700">Side view</text><line x1="30" y1="395" x2="450" y2="395" stroke="currentColor" stroke-opacity="0.45" stroke-dasharray="4 4"/><line x1="110" y1="395" x2="110" y2="302" stroke="currentColor" stroke-width="1.5" marker-end="url(#s3a)"/><line x1="110" y1="395" x2="370" y2="320" stroke="#4a8fe0" stroke-width="2.5"/><path d="M180 395 A70 70 0 0 0 177.2 375.6" fill="none" stroke="#4a8fe0" stroke-width="2"/><line x1="370" y1="326" x2="370" y2="395" stroke="currentColor" stroke-opacity="0.6" stroke-dasharray="3 3"/><line x1="110" y1="408" x2="370" y2="408" stroke="currentColor" stroke-width="1"/><line x1="110" y1="403" x2="110" y2="413" stroke="currentColor" stroke-width="1"/><line x1="370" y1="403" x2="370" y2="413" stroke="currentColor" stroke-width="1"/><rect x="364" y="314" width="12" height="12" rx="2" fill="#4a8fe0"/><circle cx="110" cy="395" r="4"/><g font-size="12"><text x="116" y="314">+Z up</text><text x="34" y="389" fill-opacity="0.75" font-size="11">Ear level</text><text x="370" y="304" text-anchor="middle">Loudspeaker</text><text x="378" y="364">h</text><text x="240" y="428" text-anchor="middle">r (horizontal distance)</text></g><g font-size="14" font-style="italic" fill="#4a8fe0" font-weight="600"><text x="194" y="388">φ</text><text x="236" y="350">d</text></g></svg>
<figcaption style="font-size:1.3rem;opacity:.8;margin-top:.6rem">The decoder's coordinate system: azimuth runs clockwise from the front (0°, 90° = right, 180° = back, 270° = left). x points right, y front, z up. Distances in metres from the centre.</figcaption>
</figure>

1. **Set the origin:** the centre of the listening area (middle of the hall or of the loudspeaker ring), height = ear level. Mark it on the floor and note the tripod height.
2. **Set the front:** the direction that is "front" (0°) in the concert. Count all angles clockwise.
3. **For each loudspeaker** measure to the middle of the diaphragm or acoustic source: slant distance **d** (laser from the centre), azimuth **θ** (floor plan or protractor) and height **h** above ear level.
4. **Convert** with the formulas below if you only have d, θ and h. Alternatively measure x, y, z directly, which is often more accurate with plans or CAD.

<figure style="margin:1.8rem 0">
<svg xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:480px;height:auto;display:block" viewBox="0 0 480 340" role="img" aria-label="Measurement triangle: slant distance d, horizontal distance r and height h above ear level give the elevation φ and the coordinates x, y, z" font-family="system-ui, -apple-system, Segoe UI, sans-serif" fill="currentColor"><path d="M70 230 L400 230 L400 70 Z" fill="#4a8fe0" fill-opacity="0.08" stroke="none"/><line x1="70" y1="230" x2="400" y2="230" stroke="currentColor" stroke-width="1.5"/><line x1="400" y1="230" x2="400" y2="70" stroke="currentColor" stroke-width="1.5"/><line x1="70" y1="230" x2="400" y2="70" stroke="#4a8fe0" stroke-width="2.5"/><path d="M130 230 A60 60 0 0 0 123.9 203.8" fill="none" stroke="#4a8fe0" stroke-width="2"/><path d="M388 230 L388 218 L400 218" fill="none" stroke="currentColor" stroke-width="1.2"/><circle cx="70" cy="230" r="5"/><rect x="394" y="64" width="12" height="12" rx="2" fill="#4a8fe0"/><g font-size="12"><text x="70" y="252" text-anchor="middle">Center (ear)</text><text x="400" y="52" text-anchor="middle">Loudspeaker</text><text x="235" y="252" text-anchor="middle">r  horizontal distance</text><text x="412" y="154">h  height</text><text x="412" y="169">above ear</text></g><g font-size="14" font-style="italic" fill="#4a8fe0" font-weight="600"><text x="144" y="222">φ</text><text x="214" y="136" text-anchor="end">d  slant distance</text></g><g font-size="13.5"><text x="20" y="286">φ = arctan( h / r )</text><text x="250" y="286">d = √( r² + h² )</text><text x="20" y="306">x = r · sin θ</text><text x="170" y="306">y = r · cos θ</text><text x="320" y="306">z = h</text></g><text x="20" y="326" font-size="11" fill-opacity="0.75">θ clockwise from front (0°) · x right · y front · z up</text></svg>
<figcaption style="font-size:1.3rem;opacity:.8;margin-top:.6rem">From slant distance d and height h follows the horizontal distance r = √(d² − h²). Elevation and coordinates are derived from it.</figcaption>
</figure>

### Enter it in the decoder

1. Open the speaker settings (gear icon). The question mark opens the help.
2. Load a preset if one exists (*Speaker → Load preset*), import a CSV list (see below) or define your own layout. Per loudspeaker: **channel index** (= output channel on the interface), **name** and coordinates. The decoder shows XYZ and AED side by side; a double-click on a field lets you type values directly.
3. Set the **order** to 7 and the **weighting** to **Max-rE** as a starting point. Compare with **In-Phase** on the real array if the image is unstable. **Basic** is the neutral reference.
4. **Scaling:** if the preset is normalised or comes from another room, click *Scaling*, enter the room dimensions X, Y, Z in metres and let the decoder recalculate coordinates and delays. Save the preset afterwards.
5. Check the radar (horizontal and vertical): do arrangement and order match the hall? Compare left/right and front/back.

### Import a layout from CSV

In version 4.0 the decoder can import the whole layout from a CSV list. This is the fastest way to use coordinates from the hall's technicians or from your own measurements. Open **Speaker → Import/Export → CSV → Import**. **Export** writes the current layout in the same format, and **Help** shows the required format. The same submenu also offers an export for the ICST Ambisonics Externals (Max).

![Speaker settings: Speaker → Import/Export → CSV with Import, Export and Help](/decoder-einmessen-saal/csv-import-menu.png)

Required format, one loudspeaker per line (the position in the list is the channel number):

```text
Azimuth[Degrees];Elevation[Degrees];Distance[m];{Name};{Color[ARGB Hex]};{Gain[dB]}
```

- Azimuth, elevation and distance are required. Everything in `{}` is optional.
- Semicolons can be omitted after the last parameter you use.
- Without a name, the channel number is used as the name.
- The colour is an ARGB hex value, the gain is given in dB.

Example from the help window:

```text
315;0;10
45;0;9.5
10;-5;4;Subwoofer;ffff0000;-6
```

![Help window with the required CSV format and an example](/decoder-einmessen-saal/csv-format-help.png)

Example of a file written by the decoder's export: an octagon with pairwise channel order (left/right pairs from the front to the back):

```text
337.5;0;1;1;ff00008b;0
22.5;0;1;2;ff00008b;0
292.497;0;1.00011;3;ff00008b;0
67.5026;0;1.00011;4;ff00008b;0
247.503;0;1.00011;5;ff00008b;0
112.497;0;1.00011;6;ff00008b;0
202.517;0;1.00012;7;ff00008b;0
157.483;0;1.00012;8;ff00008b;0
```

The export writes all six fields: azimuth, elevation, distance, name (here the channel number), colour (`ff00008b`) and gain (0 dB). Small deviations such as 292.497 come from the conversion of the coordinates. The distance of 1 m marks a normalised layout: enter your real room size with *Scaling* afterwards. You can download the file as a starting point: [oktagon_pairwise.csv](/decoder-einmessen-saal/oktagon_pairwise.csv)

From the measurements above: azimuth = θ (clockwise from the front), distance = d (slant distance from the centre), elevation = φ = arcsin(h / d). After the import check the radar and the speaker list, run the sequential test and save the preset.

---

## Calibrate in the hall

> [!warning]
> **Hearing protection and level:** start testing at a low level. Pink noise on a single loudspeaker can sound very loud.

### Step 1 · Check channels

1. Open the decoder's **audio test** (pink noise generator, individual speaker test, sequential speaker test).
2. Start the **sequential test** and walk through the hall. For each loudspeaker check: does the signal come from the **right loudspeaker** (position) with the **right number**?
3. Fix swapped channels: correct the assignment in the hall system (Dante subscription, MADI patch) or the channel index in the decoder. Use the **M** and **S** buttons in the speaker list or `Ctrl + Shift + M` (mute) and `Ctrl + Shift + S` (solo) to isolate single loudspeakers.
4. Report defective, reversed-polarity or silent loudspeakers now, not during the listening test.

### Step 2 · Match levels

<figure style="margin:1.8rem 0">
<svg xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:480px;height:auto;display:block" viewBox="0 0 480 360" role="img" aria-label="Level matching: pink noise plays on one loudspeaker, the measurement mic at the center reads the level, the gain is matched in the decoder" font-family="system-ui, -apple-system, Segoe UI, sans-serif" fill="currentColor"><circle cx="240" cy="170" r="110" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-dasharray="4 4"/><g fill="currentColor" fill-opacity="0.4"><rect x="234" y="54" width="12" height="12" rx="2"/><rect x="344" y="164" width="12" height="12" rx="2"/><rect x="311.8" y="241.8" width="12" height="12" rx="2"/><rect x="234" y="274" width="12" height="12" rx="2"/><rect x="156.2" y="241.8" width="12" height="12" rx="2"/><rect x="124" y="164" width="12" height="12" rx="2"/><rect x="156.2" y="86.2" width="12" height="12" rx="2"/></g><rect x="311.8" y="86.2" width="12" height="12" rx="2" fill="#4a8fe0"/><g fill="none" stroke="#4a8fe0" stroke-width="2" stroke-linecap="round"><path d="M296.5 97.9 A22 22 0 0 0 312.1 113.5"/><path d="M285 101 A34 34 0 0 0 309 125"/><path d="M273.4 104.1 A46 46 0 0 0 305.9 136.6"/></g><line x1="240" y1="196" x2="240" y2="178" stroke="currentColor" stroke-width="1.5"/><circle cx="240" cy="170" r="8" fill="#4a8fe0" stroke="currentColor" stroke-width="1.5"/><g font-size="12"><text x="240" y="214" text-anchor="middle">Measurement mic</text><text x="240" y="229" text-anchor="middle" fill-opacity="0.75" font-size="11">Center, ear level</text><text x="332" y="82" fill="#4a8fe0" font-weight="600">Pink noise</text><text x="332" y="97" fill-opacity="0.75" font-size="11">this loudspeaker only</text></g><g font-size="13"><text x="20" y="312"><tspan font-weight="700" fill="#4a8fe0">1</tspan>  Pink noise on one loudspeaker</text><text x="20" y="331"><tspan font-weight="700" fill="#4a8fe0">2</tspan>  Read SPL at center (C-weighted, slow)</text><text x="20" y="350"><tspan font-weight="700" fill="#4a8fe0">3</tspan>  Match gain (dB) in decoder, next loudspeaker</text></g></svg>
<figcaption style="font-size:1.3rem;opacity:.8;margin-top:.6rem">Level matching: one loudspeaker at a time, microphone at the centre at ear level.</figcaption>
</figure>

1. Place the SPL meter or measurement microphone at the **centre** at ear level, capsule pointing up.
2. Send pink noise to **one** loudspeaker and read the level. Do not change the level of the decoder generator or the interface meanwhile.
3. Agree on a target level with the sound engineer. A common approach is to lower the louder loudspeakers to the quietest one so that headroom remains.
4. Enter the difference as **Gain [dB]** of that loudspeaker in the speaker list (the gain can also be part of the CSV import). Alternatively correct it in the hall's amplifier or DSP, but not in both places. Measure again until all loudspeakers match (agree on a tolerance, for example ±1 dB).
5. Set the overall loudness afterwards on the hall system, **not** in the decoder.

### Step 3 · Check timing

1. From the distance values the decoder calculates **delay** and **delay comp.** for every loudspeaker, so that all signals arrive at the centre at the same time (about 2.9 ms per metre). The loudspeaker furthest away needs no compensation; all others wait for it. If the distances are right, no manual delays are needed.
2. Make sure the hall system does not **additionally** correct delays (otherwise they are compensated twice).
3. Manual delay values are possible but are overwritten by the next scaling. Save your preset beforehand.
4. Optionally give an impulse to several loudspeakers with a measurement microphone and compare the arrival times. Large deviations point to wrong coordinates or delays in the hall system.

### Step 4 · Listening test

1. Play the **test file**: sources at known directions (front, right, back, left, above), ideally also a circling source. Do they arrive where they should?
2. Listen at the centre and at one or two positions beside it: do sources stay stable, with no gaps or jumps?
3. Then play the **original material**. If needed compare In-Phase and Max-rE and decide together with the sound engineer.

---

## Save and get concert-ready

1. **Save the preset** in the decoder (*Speaker → Save preset*), using a stable name such as `Room_Array_Order_Date`. Export the configuration as CSV (*Speaker → Import/Export → CSV → Export*) and keep screenshots of the speaker list and the radar.
2. **Save the REAPER project** and put a copy on a USB stick. Project, WAV and test file in one folder.
3. **Prepare the Mac:** power adapter connected, sleep and screen saver off, "Do Not Disturb" on, Wi-Fi and Bluetooth off, other apps closed.
4. **Short run-through** of the whole piece at the concert buffer size, listening for dropouts.

---

## Troubleshooting

| Symptom | Possible cause and remedy |
|---|---|
| Only channels 1–32 audible | MADI at 88.2/96 kHz (only 32 channels per link), outputs in REAPER not enabled up to 64, or Dante subscriptions missing. |
| Sources come from the wrong direction | Front or coordinates wrong, channel index swapped, or left/right mirrored. Check the radar and the coordinate convention (x right, y front, z up). |
| CSV import gives wrong positions | The order must be azimuth;elevation;distance, separated by semicolons and with a decimal point. *Import/Export → CSV → Help* shows the format. |
| Sound dull or blurry | File normalisation not SN3D, wrong channel order, or unsuitable weighting. Check file and decoder settings. |
| Single loudspeakers jump or are missing | Channels swapped or loudspeaker silent. Repeat the sequential test. |
| Clicks, dropouts | Increase the buffer size, align clock and sample rate, check power adapter and energy saving, increase Dante latency. |
| Plugin missing in REAPER | Re-scan, check the architecture (arm64 or Rosetta), check the plugin path. |
| Overall level too low or too high | Adjust at the interface or hall system, not via single loudspeakers. |

---

## Further reading

- [ICST Decoder – setup and operation](/icst-ambisonics-plugins/08_icst_decoder/)
- [XYZ and AED – coordinate systems compared](/post/xyz-vs-aed-koordinatensysteme/)
- [Scaling and delay compensation](/post/decoder-skalierung-laufzeitkompensation/)
- [The Filter tab – practical examples and use cases](/post/decoder-filter-praxisbeispiele/)
- [ICST MultiDecoder](/icst-ambisonics-plugins/09_icst_multidecoder/)
- [Best practices](/icst-ambisonics-plugins/17_best_practices/)
