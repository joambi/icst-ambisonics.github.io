---
title: "ICST AmbiDecoder im Saal einmessen – Schritt für Schritt"
description: "Praktische Anleitung zum Einmessen des ICST AmbiDecoders im Konzertsaal mit MacBook Pro und MADI- oder Dante-Interface: Lautsprecher ausmessen, Layout eintragen, Kanäle prüfen, Pegel und Laufzeit angleichen und das Preset sichern."
date: 2026-11-30T09:00:00+01:00
year: 2026
month: 2026-11
weight: 34
tags: ["decoder", "einmessen", "konzert", "madi", "dante", "reaper", "setup", "tutorial"]
key_points:
  - "Einmessen heisst: Position, Kanalnummer, Pegel und Laufzeit jedes Lautsprechers stimmen mit dem Decoder-Layout überein"
  - "Distanz, Azimut und Höhe vom Hörzentrum messen, dann XYZ oder AED im Decoder eintragen"
  - "Mit dem Rosa-Rauschen-Speaker-Test Kanäle und Pegel prüfen und darauf achten, dass die Laufzeit nur an einer Stelle kompensiert wird"
difficulty: "intermediate"
post_kind: "tutorial"
tool: ["AmbiDecoder"]
---

Level: Intermediate | **Audience:** Techniker:in, Komponist:in, Tonmeister:in, die ein Stück 7. Ordnung im Saal spielen.

Diese Seite zeigt, wie du den ICST AmbiDecoder im Saal einmisst, wenn du ein MacBook Pro (Apple Silicon) mitbringst und eine 64-Kanal-B-Format-Datei (7. Ordnung, ACN/SN3D) über ein MADI- oder Dante-Interface abspielst.

> [!note]
> Dieser Artikel setzt die drei Decoder-Schritte in einen praktischen Saal-Ablauf um: **Geometrie** ([XYZ und AED](/post/xyz-vs-aed-koordinatensysteme/)), **Laufzeit** ([Skalierung und Laufzeitkompensation](/post/decoder-skalierung-laufzeitkompensation/)) und **Abstimmung** ([der Filter-Tab](/post/decoder-filter-praxisbeispiele/)). Zur Bedienoberfläche siehe [ICST Decoder](/de/icst-ambisonics-plugins/08_icst_decoder/).

**Ziel:** Jeder Lautsprecher stimmt mit dem Decoder-Layout überein in **Position**, **Kanalnummer**, **Pegel** und **Laufzeit**. Dann klingt das Stück im Saal so, wie es komponiert wurde.

<figure style="margin:1.8rem 0">
<svg xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:480px;height:auto;display:block" viewBox="0 0 480 454" role="img" aria-label="Ablauf des Einmessens in sechs Schritten: Geometrie messen, Layout eintragen, Kanäle prüfen, Pegel angleichen, Laufzeit prüfen, Hörtest und sichern" font-family="system-ui, -apple-system, Segoe UI, sans-serif" fill="currentColor"><defs><marker id="s2a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs><g stroke="currentColor" stroke-width="1.5"><rect x="70" y="16" width="390" height="52" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="70" y="90" width="390" height="52" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="70" y="164" width="390" height="52" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="70" y="238" width="390" height="52" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="70" y="312" width="390" height="52" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="70" y="386" width="390" height="52" rx="8" fill="currentColor" fill-opacity="0.05"/><line x1="265" y1="68" x2="265" y2="88" marker-end="url(#s2a)"/><line x1="265" y1="142" x2="265" y2="162" marker-end="url(#s2a)"/><line x1="265" y1="216" x2="265" y2="236" marker-end="url(#s2a)"/><line x1="265" y1="290" x2="265" y2="310" marker-end="url(#s2a)"/><line x1="265" y1="364" x2="265" y2="384" marker-end="url(#s2a)"/></g><g fill="#4a8fe0"><circle cx="36" cy="42" r="15"/><circle cx="36" cy="116" r="15"/><circle cx="36" cy="190" r="15"/><circle cx="36" cy="264" r="15"/><circle cx="36" cy="338" r="15"/><circle cx="36" cy="412" r="15"/></g><g fill="#ffffff" font-size="14" font-weight="700" text-anchor="middle"><text x="36" y="47">1</text><text x="36" y="121">2</text><text x="36" y="195">3</text><text x="36" y="269">4</text><text x="36" y="343">5</text><text x="36" y="417">6</text></g><g font-size="14" font-weight="600"><text x="84" y="38">Geometrie messen</text><text x="84" y="112">Layout im Decoder eintragen</text><text x="84" y="186">Kanäle prüfen</text><text x="84" y="260">Pegel angleichen</text><text x="84" y="334">Laufzeit prüfen</text><text x="84" y="408">Hörtest und sichern</text></g><g font-size="11.5" fill-opacity="0.75"><text x="84" y="57">Zentrum, Front, d / θ / h je Lautsprecher</text><text x="84" y="131">Kanalindex, Name, Koordinaten, Max-rE</text><text x="84" y="205">Sequenzieller Test: Position und Nummer</text><text x="84" y="279">Rosa Rauschen, SPL im Zentrum, Gain</text><text x="84" y="353">Delay-Kompensation, Impuls aller Lautsprecher</text><text x="84" y="427">Testdatei, Originaldatei, Preset speichern</text></g></svg>
<figcaption style="font-size:1.3rem;opacity:.8;margin-top:.6rem">Die sechs Schritte im Überblick. Die Abschnitte unten folgen dieser Reihenfolge.</figcaption>
</figure>

---

## Vorbereitung

**Mitbringen:**

- Material: 64-Kanal-WAV (7. Ordnung, ACN/SN3D) und eine kurze Testdatei. Bei 48 kHz / 24 Bit ist die Datei nach etwa 7–8 Minuten grösser als 4 GB, dann als WAV64 oder RF64 speichern.
- MacBook Pro mit Netzteil, REAPER (Apple-Silicon-Version) und ICST Ambisonics Plugins **vorab installiert und getestet**.
- Kabel und Adapter für das Interface (MADI: USB-Interface und MADI-Kabel; Dante: Ethernet-Adapter und ggf. eine Lizenz für Dante Virtual Soundcard).
- Messmittel: Laser-Distanzmesser, Massband, Stativ, SPL-Messgerät (C-Bewertung, slow). Optional: Messmikrofon mit Messsoftware.

**Vorab mit der Saaltechnik klären:**

- Anzahl der Lautsprecher und die **Belegung**: Ausgangskanal → Lautsprecher (Liste oder Plan).
- Koordinaten oder CAD-Plan der Lautsprecher (das spart das Ausmessen). Eine Liste mit Azimut, Elevation und Distanz lässt sich direkt als CSV importieren.
- Sample Rate und Clock-Master (MADI: 48 kHz für 64 Kanäle).
- Wo im Saal bereits Laufzeit, EQ oder Pegel korrigiert wird (Verstärker-DSP, Matrix). **Laufzeit nur an einer Stelle kompensieren**, entweder im Decoder oder im Saal-DSP.
- Subwoofer: Bassmanagement und Zuordnung abstimmen.

---

## Signalweg und Interface

<figure style="margin:1.8rem 0">
<svg xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:480px;height:auto;display:block" viewBox="0 0 480 556" role="img" aria-label="Signalfluss: WAV-Datei mit 64 Kanälen läuft über eine REAPER-Spur in den ICST AmbiDecoder, dann über Core Audio und das MADI- oder Dante-Interface zu den Lautsprechern" font-family="system-ui, -apple-system, Segoe UI, sans-serif" fill="currentColor"><defs><marker id="s1a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs><g stroke="currentColor" stroke-width="1.5"><rect x="60" y="20" width="360" height="56" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="60" y="112" width="360" height="56" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="60" y="204" width="360" height="56" rx="8" fill="#4a8fe0" fill-opacity="0.16" stroke="#4a8fe0" stroke-width="2.5"/><rect x="60" y="296" width="360" height="56" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="60" y="388" width="360" height="56" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="60" y="480" width="360" height="56" rx="8" fill="currentColor" fill-opacity="0.05"/><line x1="240" y1="76" x2="240" y2="110" marker-end="url(#s1a)"/><line x1="240" y1="168" x2="240" y2="202" marker-end="url(#s1a)"/><line x1="240" y1="260" x2="240" y2="294" marker-end="url(#s1a)"/><line x1="240" y1="352" x2="240" y2="386" marker-end="url(#s1a)"/><line x1="240" y1="444" x2="240" y2="478" marker-end="url(#s1a)"/></g><g text-anchor="middle" font-size="14" font-weight="600"><text x="240" y="44">WAV-Datei</text><text x="240" y="136">REAPER-Spur (64 Kanäle)</text><text x="240" y="228">ICST AmbiDecoder (7. Ordnung)</text><text x="240" y="320">Core-Audio-Ausgang 1 … N</text><text x="240" y="412">MADI- oder Dante-Interface</text><text x="240" y="504">Wandler · Verstärker · Lautsprecher</text></g><g text-anchor="middle" font-size="11.5" fill-opacity="0.75"><text x="240" y="63">7. Ordnung · 64 Kanäle · ACN / SN3D</text><text x="240" y="155">Master-Send aus · Hardware-Out 1–64</text><text x="240" y="247">Max-rE · Positionen · Delay · Gain</text><text x="240" y="339">Ausgangskanal n → Lautsprecher n</text><text x="240" y="431">MADI 64 Kanäle @ 48 kHz · Dante über DVS</text><text x="240" y="523">Kanalnummer = Kanalindex im Decoder</text></g><g font-size="11" fill-opacity="0.75"><text x="252" y="97">64 Kanäle B-Format</text><text x="252" y="189">64 Kanäle B-Format</text><text x="252" y="281">N Lautsprecherkanäle</text><text x="252" y="373">N Kanäle digital</text><text x="252" y="465">N Kanäle digital</text></g></svg>
<figcaption style="font-size:1.3rem;opacity:.8;margin-top:.6rem">Signalweg: Eine 64-Kanal-Spur geht in den Decoder, der Decoder gibt pro Lautsprecher einen Kanal aus, die Kanalnummern gehen 1:1 ans Interface.</figcaption>
</figure>

<figure style="margin:1.8rem 0">
<svg xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:480px;height:auto;display:block" viewBox="0 0 480 312" role="img" aria-label="Zwei Wege vom MacBook Pro zu den Lautsprechern: A über ein USB-MADI-Interface, B über Dante Virtual Soundcard und das Dante-Netzwerk" font-family="system-ui, -apple-system, Segoe UI, sans-serif" fill="currentColor"><defs><marker id="s6a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs><text x="10" y="24" font-size="13" font-weight="700" fill="#4a8fe0">A · MADI</text><text x="10" y="150" font-size="13" font-weight="700" fill="#4a8fe0">B · Dante</text><g stroke="currentColor" stroke-width="1.5"><rect x="10" y="36" width="120" height="54" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="180" y="36" width="120" height="54" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="350" y="36" width="120" height="54" rx="8" fill="currentColor" fill-opacity="0.05"/><line x1="130" y1="63" x2="178" y2="63" marker-end="url(#s6a)"/><line x1="300" y1="63" x2="348" y2="63" marker-end="url(#s6a)"/><rect x="10" y="162" width="120" height="54" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="180" y="162" width="120" height="54" rx="8" fill="currentColor" fill-opacity="0.05"/><rect x="350" y="162" width="120" height="54" rx="8" fill="currentColor" fill-opacity="0.05"/><line x1="130" y1="189" x2="178" y2="189" marker-end="url(#s6a)"/><line x1="300" y1="189" x2="348" y2="189" marker-end="url(#s6a)"/></g><g text-anchor="middle" font-size="13" font-weight="600"><text x="70" y="59">MacBook Pro M2</text><text x="240" y="59">MADI-Interface</text><text x="410" y="59">Saal-Technik</text><text x="70" y="185">MacBook Pro M2</text><text x="240" y="185">Netzwerk-Switch</text><text x="410" y="185">Dante-Geräte</text></g><g text-anchor="middle" font-size="11" fill-opacity="0.75"><text x="70" y="76">REAPER</text><text x="240" y="76">über USB / TB</text><text x="410" y="76">Wandler · Verstärker</text><text x="70" y="202">REAPER + DVS</text><text x="240" y="202">Gigabit-Ethernet</text><text x="410" y="202">Wandler · Verstärker</text><text x="154" y="55">USB</text><text x="325" y="55">MADI</text><text x="154" y="181">Ethernet</text><text x="325" y="181">Dante</text></g><g font-size="11.5"><text x="10" y="112">48 kHz → 64 Kanäle · 96 kHz → nur 32 pro MADI-Strecke</text><text x="10" y="238">Routing in Dante Controller: DVS-Sendekanäle → Ausgänge</text><text x="10" y="256">Clock: nur ein Master im Netz</text></g><text x="10" y="292" font-size="12" font-weight="600" fill="#4a8fe0">Sample Rate und Clock müssen überall übereinstimmen.</text></svg>
<figcaption style="font-size:1.3rem;opacity:.8;margin-top:.6rem">Zwei mögliche Wege vom Mac zum Saal: A über ein USB-MADI-Interface, B über Dante.</figcaption>
</figure>

Die folgenden Interface-Hinweise sind allgemeine Richtwerte. Die Details mit der Saaltechnik bestätigen. Zum Aufbau des ICST Kompositionsstudios mit einem RME-MADI-Interface siehe [Pre-Installation](/de/blog/icst-kompositionsstudio-pre-installation/).

### A · MADI

1. Interface per USB anschliessen, MADI-Kabel (koaxial oder optisch) zur Saaltechnik verbinden.
2. Clock-Quelle am Interface auf **MADI** oder Word Clock stellen, passend zum Saal-Master.
3. Sample Rate **48 kHz** wählen. Bei 88,2/96 kHz überträgt eine MADI-Strecke nur 32 Kanäle, für 64 Kanäle wären dann zwei Strecken nötig.
4. Prüfen, ob macOS alle Ausgänge sieht: *Programme → Dienstprogramme → Audio-MIDI-Setup*, Interface wählen und die Ausgangskanalzahl kontrollieren (mindestens so viele wie Lautsprecher).

### B · Dante

1. Mac per Gigabit-Ethernet mit dem Dante-Netz verbinden (Adapter bei USB-C).
2. **Dante Virtual Soundcard (DVS)** starten, Netzwerkkarte und Sample Rate wie im Saalnetz einstellen, Latenz mit der Technik abstimmen, *Start*.
3. In **Dante Controller** die DVS-Sendekanäle 1…N auf die Ausgänge der Saalgeräte abonnieren. Diese Reihenfolge entspricht später den Decoder-Kanälen.
4. Clock: Nur ein Gerät im Netz ist Master. DVS sollte nicht Master sein, ausser es ist so vereinbart.

---

## REAPER einrichten

1. **Audiogerät:** *REAPER → Einstellungen → Audio → Device*. Audio-System **Core Audio**, Interface (bzw. DVS) wählen, Sample Rate eintragen, Ausgänge **1 bis 64** (bzw. bis N) aktivieren. Puffergrösse 512 oder höher: Im Konzert zählt Sicherheit mehr als Latenz.
2. **Spur anlegen** und die WAV-Datei hineinziehen. Vorher im Routing-Fenster der Spur *Track channels = 64* setzen, sonst werden nicht alle Kanäle abgespielt.
3. **Decoder einfügen:** auf dieser Spur den **ICST AmbiDecoder** laden und die Ambisonics-**Ordnung** auf 7 stellen.
4. **Routing der Spur:** *Master/Parent-Send* ausschalten. Dann *Add new hardware output* → Multichannel → **Ausgänge 1–64** (Quellkanal 1–64 auf Ausgang 1–64).
5. **Sauber halten:** keine weiteren Effekte auf Master oder Spur (kein Limiter, kein EQ), ausser die Tonmeisterin oder der Tonmeister wünscht es.

Zum Abspielen einer fertigen Datei genügt eine Spur mit dem Decoder. Für Sessions mit mehreren Quellen die Drei-Spur-Struktur von der [Decoder-Seite](/de/icst-ambisonics-plugins/08_icst_decoder/) verwenden.

> [!warning]
> **Apple Silicon:** REAPER und Plugins müssen dieselbe Architektur haben (beide arm64 oder beide Rosetta). Falls das Plugin nicht erscheint: *Einstellungen → Plug-ins → VST → Re-scan* und prüfen, ob REAPER nicht unter Rosetta läuft. Falls macOS den Installer blockiert, in *Datenschutz & Sicherheit* „Trotzdem öffnen“ wählen.

---

## Layout im Decoder eintragen

Am schnellsten geht es mit einem fertigen Preset des Saals. Sonst die Lautsprecher einzeln messen und eintragen.

### Geometrie messen

<figure style="margin:1.8rem 0">
<svg xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:480px;height:auto;display:block" viewBox="0 0 480 440" role="img" aria-label="Koordinatensystem des Decoders: Draufsicht mit Azimut im Uhrzeigersinn von vorne, Seitenansicht mit Elevation über Ohrhöhe" font-family="system-ui, -apple-system, Segoe UI, sans-serif" fill="currentColor"><defs><marker id="s3a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs><text x="20" y="22" font-size="13" font-weight="700">Draufsicht</text><circle cx="240" cy="135" r="90" fill="none" stroke="currentColor" stroke-opacity="0.45" stroke-dasharray="4 4"/><g fill="currentColor" fill-opacity="0.4"><circle cx="240" cy="45" r="5"/><circle cx="328.6" cy="150.6" r="5"/><circle cx="291.6" cy="208.7" r="5"/><circle cx="224.4" cy="223.7" r="5"/><circle cx="166.3" cy="186.7" r="5"/><circle cx="153" cy="111.7" r="5"/><circle cx="195" cy="57" r="5"/></g><g stroke="currentColor" stroke-width="1.5"><line x1="240" y1="135" x2="240" y2="34" marker-end="url(#s3a)"/><line x1="240" y1="135" x2="352" y2="135" marker-end="url(#s3a)"/></g><line x1="240" y1="135" x2="309" y2="77" stroke="#4a8fe0" stroke-width="2.5"/><path d="M240 99 A36 36 0 0 1 267.6 111.9" fill="none" stroke="#4a8fe0" stroke-width="2"/><rect x="303" y="71" width="12" height="12" rx="2" fill="#4a8fe0"/><circle cx="240" cy="135" r="4"/><g font-size="12"><text x="240" y="22" text-anchor="middle">+Y vorne · 0°</text><text x="358" y="131">+X rechts</text><text x="358" y="146">90°</text><text x="144" y="139" text-anchor="end">links 270°</text><text x="240" y="243" text-anchor="middle">hinten 180°</text><text x="321" y="68">Lautsprecher</text><text x="248" y="156" fill-opacity="0.75" font-size="11">Zentrum (Ohr)</text></g><g font-size="14" font-style="italic" fill="#4a8fe0" font-weight="600"><text x="245" y="118">θ</text><text x="285" y="118">d</text></g><text x="20" y="285" font-size="13" font-weight="700">Seitenansicht</text><line x1="30" y1="395" x2="450" y2="395" stroke="currentColor" stroke-opacity="0.45" stroke-dasharray="4 4"/><line x1="110" y1="395" x2="110" y2="302" stroke="currentColor" stroke-width="1.5" marker-end="url(#s3a)"/><line x1="110" y1="395" x2="370" y2="320" stroke="#4a8fe0" stroke-width="2.5"/><path d="M180 395 A70 70 0 0 0 177.2 375.6" fill="none" stroke="#4a8fe0" stroke-width="2"/><line x1="370" y1="326" x2="370" y2="395" stroke="currentColor" stroke-opacity="0.6" stroke-dasharray="3 3"/><line x1="110" y1="408" x2="370" y2="408" stroke="currentColor" stroke-width="1"/><line x1="110" y1="403" x2="110" y2="413" stroke="currentColor" stroke-width="1"/><line x1="370" y1="403" x2="370" y2="413" stroke="currentColor" stroke-width="1"/><rect x="364" y="314" width="12" height="12" rx="2" fill="#4a8fe0"/><circle cx="110" cy="395" r="4"/><g font-size="12"><text x="116" y="314">+Z oben</text><text x="34" y="389" fill-opacity="0.75" font-size="11">Ohrhöhe</text><text x="370" y="304" text-anchor="middle">Lautsprecher</text><text x="378" y="364">h</text><text x="240" y="428" text-anchor="middle">r (horizontale Distanz)</text></g><g font-size="14" font-style="italic" fill="#4a8fe0" font-weight="600"><text x="194" y="388">φ</text><text x="236" y="350">d</text></g></svg>
<figcaption style="font-size:1.3rem;opacity:.8;margin-top:.6rem">Koordinatensystem des Decoders: Der Azimut läuft im Uhrzeigersinn von vorne (0°, 90° = rechts, 180° = hinten, 270° = links). x zeigt nach rechts, y nach vorne, z nach oben. Distanzen in Metern vom Zentrum.</figcaption>
</figure>

1. **Nullpunkt festlegen:** Zentrum des Hörbereichs (Mitte des Saals bzw. des Lautsprecherrings), Höhe = Ohrhöhe. Auf dem Boden markieren, Stativhöhe notieren.
2. **Front festlegen:** die Richtung, die im Konzert „vorne“ (0°) ist. Alle Winkel im Uhrzeigersinn zählen.
3. **Pro Lautsprecher** zur Mitte der Membran bzw. der akustischen Quelle messen: Schrägdistanz **d** (Laser aus dem Zentrum), Azimut **θ** (Grundriss oder Winkelmesser) und Höhe **h** über Ohrhöhe.
4. **Umrechnen** mit den Formeln unten, falls nur d, θ und h vorliegen. Alternativ gleich x, y, z messen, das ist mit Plänen oder CAD oft genauer.

<figure style="margin:1.8rem 0">
<svg xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:480px;height:auto;display:block" viewBox="0 0 480 340" role="img" aria-label="Messdreieck: Schrägdistanz d, horizontale Distanz r und Höhe h über Ohrhöhe ergeben die Elevation φ und die Koordinaten x, y, z" font-family="system-ui, -apple-system, Segoe UI, sans-serif" fill="currentColor"><path d="M70 230 L400 230 L400 70 Z" fill="#4a8fe0" fill-opacity="0.08" stroke="none"/><line x1="70" y1="230" x2="400" y2="230" stroke="currentColor" stroke-width="1.5"/><line x1="400" y1="230" x2="400" y2="70" stroke="currentColor" stroke-width="1.5"/><line x1="70" y1="230" x2="400" y2="70" stroke="#4a8fe0" stroke-width="2.5"/><path d="M130 230 A60 60 0 0 0 123.9 203.8" fill="none" stroke="#4a8fe0" stroke-width="2"/><path d="M388 230 L388 218 L400 218" fill="none" stroke="currentColor" stroke-width="1.2"/><circle cx="70" cy="230" r="5"/><rect x="394" y="64" width="12" height="12" rx="2" fill="#4a8fe0"/><g font-size="12"><text x="70" y="252" text-anchor="middle">Zentrum (Ohr)</text><text x="400" y="52" text-anchor="middle">Lautsprecher</text><text x="235" y="252" text-anchor="middle">r  horizontale Distanz</text><text x="412" y="154">h  Höhe</text><text x="412" y="169">über Ohr</text></g><g font-size="14" font-style="italic" fill="#4a8fe0" font-weight="600"><text x="144" y="222">φ</text><text x="214" y="136" text-anchor="end">d  Schrägdistanz</text></g><g font-size="13.5"><text x="20" y="286">φ = arctan( h / r )</text><text x="250" y="286">d = √( r² + h² )</text><text x="20" y="306">x = r · sin θ</text><text x="170" y="306">y = r · cos θ</text><text x="320" y="306">z = h</text></g><text x="20" y="326" font-size="11" fill-opacity="0.75">θ im Uhrzeigersinn von vorne (0°) · x rechts · y vorne · z oben</text></svg>
<figcaption style="font-size:1.3rem;opacity:.8;margin-top:.6rem">Aus Schrägdistanz d und Höhe h folgt die horizontale Distanz r = √(d² − h²). Daraus ergeben sich Elevation und Koordinaten.</figcaption>
</figure>

### Im Decoder eintragen

1. Lautsprechereinstellungen öffnen (Zahnrad-Symbol). Das Fragezeichen öffnet die Hilfe.
2. Preset laden, falls vorhanden (*Speaker → Load preset*), eine CSV-Liste importieren (siehe unten) oder ein eigenes Layout definieren. Pro Lautsprecher: **Kanalindex** (= Ausgangskanal am Interface), **Name** und Koordinaten. Der Decoder zeigt XYZ und AED nebeneinander; per Doppelklick auf ein Feld gibst du Werte direkt ein.
3. **Ordnung** auf 7 und **Gewichtung** zunächst auf **Max-rE** stellen. Bei instabilem Bild an der echten Anlage mit **In-Phase** vergleichen. **Basic** ist die neutrale Referenz.
4. **Scaling:** Ist das Preset normiert oder stammt aus einem anderen Raum, *Scaling* anklicken, die Raummasse X, Y, Z in Metern eingeben und Koordinaten und Delays neu berechnen lassen. Danach das Preset speichern.
5. Im Radar (horizontal und vertikal) kontrollieren: Stimmen Anordnung und Reihenfolge mit dem Saal überein? Links/rechts und vorne/hinten vergleichen.

### Layout aus CSV importieren

In Version 4.0 kann der Decoder das ganze Layout aus einer CSV-Liste importieren. Das ist der schnellste Weg, Koordinaten der Saaltechnik oder eigene Messwerte zu übernehmen. Öffne **Speaker → Import/Export → CSV → Import**. **Export** schreibt das aktuelle Layout im selben Format, **Help** zeigt das geforderte Format. Dasselbe Untermenü bietet auch einen Export für die ICST Ambisonics Externals (Max).

![Speaker settings: Speaker → Import/Export → CSV mit Import, Export und Help](/decoder-einmessen-saal/csv-import-menu.png)

Gefordertes Format, ein Lautsprecher pro Zeile (die Position in der Liste ist die Kanalnummer):

```text
Azimuth[Degrees];Elevation[Degrees];Distance[m];{Name};{Color[ARGB Hex]};{Gain[dB]}
```

- Azimut, Elevation und Distanz sind Pflicht. Alles in `{}` ist optional.
- Nach dem letzten verwendeten Parameter können die Semikolons weggelassen werden.
- Ohne Namen wird die Kanalnummer als Name verwendet.
- Die Farbe ist ein ARGB-Hexwert, der Gain wird in dB angegeben.

Beispiel aus dem Hilfefenster:

```text
315;0;10
45;0;9.5
10;-5;4;Subwoofer;ffff0000;-6
```

![Hilfefenster mit dem geforderten CSV-Format und einem Beispiel](/decoder-einmessen-saal/csv-format-help.png)

Beispiel für eine vom Export des Decoders geschriebene Datei: ein Oktagon mit paarweiser Kanalordnung (links/rechts-Paare von vorne nach hinten):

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

Der Export schreibt alle sechs Felder: Azimut, Elevation, Distanz, Name (hier die Kanalnummer), Farbe (`ff00008b`) und Gain (0 dB). Kleine Abweichungen wie 292.497 stammen von der Umrechnung der Koordinaten. Die Distanz von 1 m steht für ein normiertes Layout: Die echte Raumgrösse danach mit *Scaling* eintragen. Du kannst die Datei als Ausgangspunkt herunterladen: [oktagon_pairwise.csv](/decoder-einmessen-saal/oktagon_pairwise.csv)

Aus den Messwerten oben: Azimut = θ (im Uhrzeigersinn von vorne), Distanz = d (Schrägdistanz vom Zentrum), Elevation = φ = arcsin(h / d). Nach dem Import Radar und Lautsprecherliste kontrollieren, den sequenziellen Test laufen lassen und das Preset speichern.

---

## Im Saal einmessen

> [!warning]
> **Gehörschutz und Pegel:** Mit leisem Pegel beginnen. Rosa Rauschen auf einem einzelnen Lautsprecher kann sehr laut wirken.

### Schritt 1 · Kanäle prüfen

1. Den **Audio-Test** des Decoders öffnen (Rosa-Rauschen-Generator, Einzeltest pro Lautsprecher, sequenzieller Lautsprechertest).
2. **Sequenziellen Test** starten und im Saal mitgehen. Pro Lautsprecher prüfen: Kommt das Signal aus dem **richtigen Lautsprecher** (Position) und mit der **richtigen Nummer**?
3. Vertauschte Kanäle beheben: Zuordnung in der Saaltechnik (Dante-Abo, MADI-Patch) oder den Kanalindex im Decoder korrigieren. Mit den Tasten **M** und **S** in der Lautsprecherliste oder mit `Ctrl + Shift + M` (Mute) und `Ctrl + Shift + S` (Solo) einzelne Lautsprecher isolieren.
4. Defekte, verpolte oder stumme Lautsprecher jetzt melden, nicht erst beim Hörtest.

### Schritt 2 · Pegel angleichen

<figure style="margin:1.8rem 0">
<svg xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:480px;height:auto;display:block" viewBox="0 0 480 360" role="img" aria-label="Pegelabgleich: Rosa Rauschen läuft auf einem Lautsprecher, das Messmikrofon im Zentrum misst den Pegel, der Gain wird im Decoder angeglichen" font-family="system-ui, -apple-system, Segoe UI, sans-serif" fill="currentColor"><circle cx="240" cy="170" r="110" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-dasharray="4 4"/><g fill="currentColor" fill-opacity="0.4"><rect x="234" y="54" width="12" height="12" rx="2"/><rect x="344" y="164" width="12" height="12" rx="2"/><rect x="311.8" y="241.8" width="12" height="12" rx="2"/><rect x="234" y="274" width="12" height="12" rx="2"/><rect x="156.2" y="241.8" width="12" height="12" rx="2"/><rect x="124" y="164" width="12" height="12" rx="2"/><rect x="156.2" y="86.2" width="12" height="12" rx="2"/></g><rect x="311.8" y="86.2" width="12" height="12" rx="2" fill="#4a8fe0"/><g fill="none" stroke="#4a8fe0" stroke-width="2" stroke-linecap="round"><path d="M296.5 97.9 A22 22 0 0 0 312.1 113.5"/><path d="M285 101 A34 34 0 0 0 309 125"/><path d="M273.4 104.1 A46 46 0 0 0 305.9 136.6"/></g><line x1="240" y1="196" x2="240" y2="178" stroke="currentColor" stroke-width="1.5"/><circle cx="240" cy="170" r="8" fill="#4a8fe0" stroke="currentColor" stroke-width="1.5"/><g font-size="12"><text x="240" y="214" text-anchor="middle">Messmikrofon</text><text x="240" y="229" text-anchor="middle" fill-opacity="0.75" font-size="11">Zentrum, Ohrhöhe</text><text x="332" y="82" fill="#4a8fe0" font-weight="600">Rosa Rauschen</text><text x="332" y="97" fill-opacity="0.75" font-size="11">nur dieser Lautsprecher</text></g><g font-size="13"><text x="20" y="312"><tspan font-weight="700" fill="#4a8fe0">1</tspan>  Rosa Rauschen auf einen Lautsprecher</text><text x="20" y="331"><tspan font-weight="700" fill="#4a8fe0">2</tspan>  SPL im Zentrum ablesen (C-bewertet, slow)</text><text x="20" y="350"><tspan font-weight="700" fill="#4a8fe0">3</tspan>  Gain (dB) im Decoder angleichen, nächster Lautsprecher</text></g></svg>
<figcaption style="font-size:1.3rem;opacity:.8;margin-top:.6rem">Pegelabgleich: ein Lautsprecher nach dem anderen, Mikrofon im Zentrum auf Ohrhöhe.</figcaption>
</figure>

1. SPL-Messgerät oder Messmikrofon im **Zentrum** auf Ohrhöhe aufstellen, Kapsel nach oben.
2. Rosa Rauschen auf **einen** Lautsprecher schicken und den Pegel ablesen. Den Pegel am Decoder-Generator und am Interface dabei nicht verändern.
3. Zielpegel mit der Tonmeisterin oder dem Tonmeister festlegen. Üblich ist, die lauteren Lautsprecher auf den leisesten abzusenken, damit Reserve bleibt.
4. Die Differenz als **Gain [dB]** des Lautsprechers in der Lautsprecherliste eintragen (der Gain kann auch Teil des CSV-Imports sein). Alternativ im Verstärker oder DSP des Saals korrigieren, aber nicht an beiden Stellen. Wieder messen, bis alle Lautsprecher übereinstimmen (Toleranz abstimmen, zum Beispiel ±1 dB).
5. Die Gesamtlautstärke danach an der Saal-Anlage einstellen, **nicht** im Decoder.

### Schritt 3 · Laufzeit prüfen

1. Aus den Distanzwerten berechnet der Decoder für jeden Lautsprecher **Delay** und **Delay comp.**, damit alle Signale gleichzeitig im Zentrum ankommen (rund 2,9 ms pro Meter). Der am weitesten entfernte Lautsprecher braucht keine Kompensation, alle anderen warten auf ihn. Stimmen die Distanzen, braucht es keine manuellen Delays.
2. Sicherstellen, dass die Saaltechnik nicht **zusätzlich** Laufzeiten korrigiert (sonst wird doppelt kompensiert).
3. Manuelle Delay-Werte sind möglich, werden aber beim nächsten Scaling überschrieben. Preset vorher speichern.
4. Optional mit Messmikrofon einen Impuls auf mehrere Lautsprecher geben und die Ankunftszeiten vergleichen. Grosse Abweichungen deuten auf falsche Koordinaten oder Delays in der Saaltechnik hin.

### Schritt 4 · Hörtest

1. **Testdatei** abspielen: Quellen an bekannten Richtungen (vorne, rechts, hinten, links, oben), idealerweise auch eine kreisende Quelle. Kommen sie dort an, wo sie sein sollen?
2. Im Zentrum und an ein bis zwei Positionen daneben hören: Bleiben Quellen stabil, entstehen keine Lücken oder Sprünge?
3. Danach das **Original-Material** abspielen. Wenn nötig In-Phase und Max-rE vergleichen und gemeinsam mit der Tonmeisterin oder dem Tonmeister entscheiden.

---

## Sichern und konzertbereit machen

1. **Preset speichern** im Decoder (*Speaker → Save preset*), mit einem stabilen Namen wie `Room_Array_Order_Date`. Die Konfiguration als CSV exportieren (*Speaker → Import/Export → CSV → Export*) und Screenshots der Lautsprecherliste und des Radars ablegen.
2. **REAPER-Projekt speichern** und eine Kopie auf einen USB-Stick legen. Projekt, WAV und Testdatei in einem Ordner.
3. **Mac vorbereiten:** Netzteil an, Ruhezustand und Bildschirmschoner aus, „Nicht stören“ an, WLAN und Bluetooth aus, andere Programme schliessen.
4. **Kurzer Durchlauf** des ganzen Stücks bei Konzertpuffer, auf Aussetzer achten.

---

## Fehlersuche

| Symptom | Mögliche Ursache und Abhilfe |
|---|---|
| Nur Kanäle 1–32 hörbar | MADI bei 88,2/96 kHz (nur 32 Kanäle pro Strecke), Ausgänge in REAPER nicht bis 64 aktiviert oder Dante-Abos fehlen. |
| Quellen kommen aus falscher Richtung | Front oder Koordinaten falsch, Kanalindex vertauscht oder Links/Rechts gespiegelt. Radar und Koordinatenkonvention prüfen (x rechts, y vorne, z oben). |
| CSV-Import ergibt falsche Positionen | Reihenfolge muss Azimut;Elevation;Distanz sein, mit Semikolon getrennt und Dezimalpunkt. *Import/Export → CSV → Help* zeigt das Format. |
| Klang dumpf oder unscharf | Normalisierung der Datei nicht SN3D, falsche Kanalordnung oder ungeeignete Gewichtung. Datei und Decoder-Einstellungen prüfen. |
| Einzelne Lautsprecher springen oder fehlen | Kanäle vertauscht oder Lautsprecher stumm. Sequenziellen Test wiederholen. |
| Knackser, Aussetzer | Puffer erhöhen, Clock und Sample Rate abgleichen, Netzteil und Energiesparmodus prüfen, Dante-Latenz erhöhen. |
| Plugin fehlt in REAPER | Re-scan, Architektur prüfen (arm64 oder Rosetta), Plugin-Pfad kontrollieren. |
| Gesamtpegel zu leise oder zu laut | Am Interface oder an der Saal-Anlage anpassen, nicht über einzelne Lautsprecher. |

---

## Weiterführende Seiten

- [ICST Decoder – Einrichtung und Bedienung](/de/icst-ambisonics-plugins/08_icst_decoder/)
- [XYZ und AED – Koordinatensysteme im Vergleich](/post/xyz-vs-aed-koordinatensysteme/)
- [Skalierung und Laufzeitkompensation](/post/decoder-skalierung-laufzeitkompensation/)
- [Der Filter-Tab – Praxisbeispiele und Anwendungsfälle](/post/decoder-filter-praxisbeispiele/)
- [ICST MultiDecoder](/de/icst-ambisonics-plugins/09_icst_multidecoder/)
- [Best Practices](/de/icst-ambisonics-plugins/17_best_practices/)
