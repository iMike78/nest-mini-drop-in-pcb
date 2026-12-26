# MiciMike drop-in PCB replacement for Google Nest Mini

[MiciMike Nest Mini](https://github.com/iMike78/nest-mini-drop-in-pcb) is an open-source drop-in PCB replacement for the ["Google Nest Mini" (Google's second-generation smart speaker with a barrel connector charging port)](https://en.wikipedia.org/wiki/Google_Nest_(smart_speakers)). It is built around the ESP32-S3, ESP32-P4 and (optionally) ESP32-C6 and is meant to run open-source firmware, primarily [ESPHome](https://esphome.io).

Tip! If you are instead looking for a similar drop-in PCB replacement for the "Google Home Mini" (Google's first-generation smart speaker with a Micro-USB charging port), check out the sister project at https://github.com/iMike78/home-mini-v1-drop-in-pcb

Both are fully open-source hardware projects. They take concept inspiration from the [Onju Voice](https://github.com/justLV/onju-voice) and from the [Home Assistant Voice Preview Edition](https://www.home-assistant.io/blog/2024/12/19/voice-preview-edition-the-era-of-open-voice/) by the Open Home Foundation and Nabu Casa.

## The rev 3 prototypes are up and running

<img width="350" alt="kép" src="https://github.com/iMike78/nest-mini-drop-in-pcb/blob/main/pics/v3_prototype_front..webp?raw=true" />  <img width="350" alt="kép" src="https://github.com/iMike78/nest-mini-drop-in-pcb/blob/main/pics/v3_prototype_back.webp?raw=true" />



# Project scope

The goal of this project is a custom replacement PCB for the Google Nest Mini (2nd Gen) that fits the original enclosure and reuses the original speaker, power supply, flex cable, mute switch and touch surface.

It primarily targets people who want to convert their old Google Nest Mini into an open-source [voice satellite for Home Assistant](https://www.home-assistant.io/voice_control/) and/or a media-player speaker for [Music Assistant](https://www.music-assistant.io). Because it is based on the Espressif ESP32 platform, the hardware can be used with other firmware as well.

### Relation to the Home Assistant Voice Preview Edition

Earlier revisions of this board followed the Voice Preview Edition (Voice PE) reference design closely, including its XMOS XU316 audio processor. The goal is still the same kind of device: a local, open voice assistant for Home Assistant running ESPHome, with on-device wake word detection and a cleaned-up microphone signal.

The hardware has since moved away from the Voice PE. Microcontroller technology has evolved beyond the XMOS-based approach, and this revision uses an ESP32-P4 for audio processing instead. The P4 may not outperform the XMOS in every respect, but it is a more open platform: it is programmed with Espressif's open-source ESP-IDF, the same ecosystem as the ESP32-S3 and ESPHome, instead of a separate proprietary toolchain. As a result, this board is **not hardware-compatible** with the Voice PE, and the Voice PE firmware does not run on it unchanged.

Developing new ESPHome features is out of scope for this repository. The Voice PE firmware remains a useful reference, and general features belong upstream in ESPHome:

- https://github.com/esphome/home-assistant-voice-pe
  - https://github.com/esphome/esphome
      - https://github.com/esphome/feature-requests

## Current status

> [!CAUTION]
> The rev 3 prototype boards work, and firmware development and testing run on them. The design files in this repository are at **rev 4**, which has **not been built yet**, and more changes are planned before it is (see [Planned for rev 4](#planned-for-rev-4-not-in-the-design-files-yet)). Do not order production quantities from these files.

**Hardware**

- The rev 3 prototypes (chip-antenna version) were assembled by Elecrow. All three ESP32s, the amplifier, the touch controller, the LEDs, the microphones and the mute switch work.
- The board fits the original enclosure, with two exceptions that rev 4 has to fix: the amplifier output inductors (L11/L12) are too tall for the upper plastic stiffener plate, and one locating pin of the housing touches the ESP32-P4 flash chip (U9). On the prototype the pin was removed and the stiffener left out.
- The Johanson chip antenna is often out of stock, so there is an alternative layout with PCB antennas in [`alternativ-pcb-antenna`](alternativ-pcb-antenna).

**Firmware**

- Working on the prototype: on-device wake word, voice assistant with Home Assistant, media playback with Music Assistant, touch control, EQ profiles, amplifier sleep and the Thread border router. See [Firmware](#firmware).
- In progress: reliable wake word detection during loud music and from a distance.
- The firmware is not published in this repository yet.

## Hardware variants

One PCB, two assembly variants. They are defined as KiCad 10 design variants, so the BOM, position file and fabrication outputs can be generated per variant.

| Variant | Description | Radios |
|---|---|---|
| **Full** | ESP32-S3 + ESP32-P4 + ESP32-C6 | Wi-Fi 4 / BLE (S3), Wi-Fi 6 / BLE / 802.15.4 Thread & Zigbee (C6) |
| **No C6** | ESP32-S3 + ESP32-P4, the whole ESP32-C6 section not populated | Wi-Fi 4 / BLE (S3) |

In the **No C6** variant all 27 parts of the ESP32-C6 sheet are DNP (U8, Y2, AE2, its RF matching network, decoupling, FB2 and the C6 boot/reset parts). FB2 is the only feed of the C6 supply rail, so the whole C6 power domain is unpowered. The S3 GPIOs that connect to the C6 (reset, GPIO9/boot, UART) must not be used by the firmware in this variant.

Example exports with `kicad-cli`:

```
kicad-cli sch export bom --variant "No C6" -o bom_noC6.csv nest-mini-v2-drop-in-pcb.kicad_sch
kicad-cli pcb export pos --variant "No C6" --exclude-dnp -o pos_noC6.csv nest-mini-v2-drop-in-pcb.kicad_pcb
```

## Architecture

| Block | Part | Role |
|---|---|---|
| Main MCU | ESP32-S3R8 (8 MB PSRAM) + 16 MB W25Q128 flash | Wi-Fi/BLE, ESPHome, wake word, audio playback to the amplifier (I²S), I²C master, LEDs, mute detection, boot/reset and UART control of the P4 and C6 |
| Audio processor | ESP32-P4 + 16 MB W25Q128 flash | Microphone input and audio processing (echo cancellation, beamforming, noise reduction, AGC), I²S clock master |
| Thread / Zigbee (optional) | ESP32-C6FH8 (8 MB in-package flash) | 802.15.4 radio, e.g. OpenThread Border Router (ESP-IDF `ot_br`) |
| Amplifier | TAS5805M (TAS5805MPWPR) | Class-D amplifier with DSP, I²S audio, I²C control by the S3 |
| Microphones | 3x TDK InvenSense T3902 (MMICT390200012) | PDM MEMS microphones to the ESP32-P4 |
| Touch | MPR121 | Capacitive touch on the original touch surface, I²C with IRQ to the S3 |
| LEDs | 4x SK6805-EC20 + 2x SK6812D-EC3210R (side-emitting, board edge) | Addressable RGB, driven by the S3 through an SN74AHCT1G125 3.3 V to 5 V level shifter |

The ESP32-P4 replaces the XMOS XU316 used in earlier revisions.

### Inter-chip links

- **S3 → amplifier:** I²S data (SDIN) and I²C control. The bus clocks (BCLK, LRCK) come from the P4.
- **Amplifier → P4 (AEC reference):** the TAS5805M SDOUT goes to the ESP32-P4, which is on the same I²S bus, so the P4 gets the post-DSP playback signal as the echo-cancellation reference.
- **S3 ↔ P4:** I²S data line from the P4 to the S3 (I2S_DIN_SEC, processed microphone audio) and a second I²S clock pair (I2S2 BCLK/LRCLK), plus UART, P4_BOOT and P4_RST driven by the S3.
- **S3 ↔ C6:** UART plus C6 reset and GPIO9 (boot), driven by the S3, for firmware updates of the C6 from the S3.
- **I²C bus:** S3, TAS5805M, MPR121 and the Qwiic connector (J4).

## Firmware

Each ESP32 runs its own firmware. All three are in development and not published here yet.

| Chip | Firmware | Status |
|---|---|---|
| ESP32-S3 | ESPHome, derived from the [Voice PE firmware](https://github.com/esphome/home-assistant-voice-pe) | Working |
| ESP32-P4 | Own ESP-IDF application, using modules from Espressif's [ESP-SR](https://github.com/espressif/esp-sr) | Working, being tuned |
| ESP32-C6 | OpenThread Border Router, based on the ESP-IDF `ot_br` example | Working |

### Main features

- **Voice assistant:** the wake word is detected on the device (microWakeWord on the ESP32-S3), and Home Assistant handles the command and the spoken answer.
- **Media player:** plays from Home Assistant and from Music Assistant (Sendspin).
- **Touch:** the original left, center and right touch areas work, with LED feedback.
- **Thread:** the C6 runs as an additional border router in an existing Home Assistant Thread network. The S3 passes it the Wi-Fi and Thread settings.
- **Updates:** the S3 updates itself over Wi-Fi and flashes the P4 and the C6 over UART, so the programming pads are only needed for the first flash of the S3.
- **Monitoring:** the internal temperatures of the S3 and the P4, and the fault flags of the amplifier, are visible in Home Assistant.

### Audio processing on the ESP32-P4

The P4 cleans up the signal of the three microphones before the S3 looks for the wake word in it. The processing runs all the time, in this order:

1. **Acoustic echo cancellation (AEC)** on all three microphones. The reference is the signal the amplifier really plays, after its EQ.
2. **Beamforming (GSC)** with **direction of arrival (DOA)** estimation, using the real positions of the three microphones on the board.
3. **Noise reduction (WebRTC NS)**, medium strength.
4. **Automatic gain control (AGC)**, only on the channel used for speech recognition. The wake word channel is sent without it.

Results so far on a rev 3 prototype:

| Test | Result |
|---|---|
| Echo cancellation | the device's own playback is reduced by about 60 dB |
| Quiet room, live voice, 4 m | wakes up (tested with an earlier build, without beamformer and noise reduction) |
| Music from another speaker, 20–30° away from the voice | 6 of 6 wake words detected, 4 of 6 without the beamformer |
| Loud pink noise from another speaker | 3 of 6 wake words detected, 0 of 6 without noise reduction |

The last two tests used a synthetic voice from a speaker about 1.1 m away, which later turned out to be about 12 dB louder than normal speech. They show what each step adds, not the performance in everyday use, and will be repeated at a realistic level. With the device's own music at 50 % volume, wake word detection is not reliable yet.

The next step is locking the beamformer to the direction of the person who said the wake word, so that it does not follow a TV or another speaker. A first version is being tested.

### Amplifier sleep

After 2 minutes without playback, announcement, voice session or timer alarm, the firmware puts the TAS5805M into deep sleep to reduce the heat in the closed enclosure. It wakes up for the next sound, with no audible pop, and the echo cancellation reference comes back with it. According to the datasheet, the typical idle current from the 14 V rail (13.5 V test condition) drops from 32.5 mA to 0.12 mA. The effect on the temperature is being measured.

The firmware also lowers the volume if the amplifier reports an over-temperature warning. This has not been triggered in a test yet.

## Power

- **Input:** 14 V from the original Nest Mini power supply (14 V / 1.1 A), through the original flex cable (Hirose FH34SRJ-10S, 14 V on pins 7–10).
- **Protection:** PMEG4030ER Schottky diode in series (reverse polarity) and SMAJ15A TVS on the 14 V rail.
- **Rails:**
  - 14 V → TPS62130 → 5 V (LEDs, microphone LDO, LED level shifter)
  - 5 V → TPS62130 → 3.3 V, then separate filtered branches through ferrite beads for the S3, P4 and C6
  - 3.3 V → TLV62569 → ESP32-P4 core supply (ESP_VDD_HP)
  - 14 V → TAS5805M PVDD
  - 5 V → TLV73333 → microphone supply (switched off by the mute switch)
- **Bench supply / test pads:**

| Pad | Rail | Type | Powers |
|---|---|---|---|
| TP1 (+) / TP4 (GND) | +14 V, **max 15 V** | 3 mm THT pads (front) | the whole board, including the amplifier |
| TP2 | +5 V | 1 mm test pad (back) | everything except the amplifier (TAS5805M PVDD stays off) |
| TP3 | +3.3 V | 1 mm test pad (back) | the ESP32s, flash, touch controller; no LEDs, no microphones, no amplifier |

Use only one supply input at a time. When feeding +5 V or +3.3 V directly, the rail above it is not driven, and the regulator in front of it may be back-powered through its internal switch.

> ⚠️ There is no USB-C port on this revision. The board is powered through the original flex cable or the bench / test pads above.

## Audio

- TAS5805M in **mono PBTL** mode with pre-filter paralleling (OUT_A+ ∥ OUT_A− → L11 and OUT_B+ ∥ OUT_B− → L12, per TI TAS5805M PBTL wiring), output filter with 2x cjiang FEXL0550A-100M (10 µH) inductors.
- Original 4 Ω / 15 W speaker. The original firmware limits the amplifier to about 40 %. The firmware sets PBTL mode (`DAMP_PBTL`) and a reduced analog gain to suit the speaker and the 14 V / 1.1 A supply. Any other firmware must do the same.
- Speaker connection: TE 1775443-2 connector (J5) or the parallel solder pads TP8/TP9.

## EQ profiles

The ESPHome firmware uses the DSP of the TAS5805M for a 5-band EQ. The **EQ profile** select in Home Assistant switches between eight profiles. The amplifier runs the EQ, so it adds no load to the ESP32s.

| Profile | Character |
|---|---|
| **Flat** | No EQ, the natural response of the speaker |
| **Loudness** | Strong bass at low volume plus treble correction; approaches Flat as the volume goes up |
| **Natural** | Evens out the measured response of the speaker between about 120 Hz and 14 kHz |
| **Rock** | V-shape: strong bass and treble, recessed mids |
| **Pop** | Milder bass and treble boost, slightly forward mids |
| **Voice** | Less bass, strong boost in the speech range |
| **Clear** | Slightly less bass, strong treble (default) |
| **Jazz** | Warm: more bass, softer upper mids |

Each profile has its own five peaking filters, tuned to the speaker (frequency, gain, Q):

| Profile | Band 1 | Band 2 | Band 3 | Band 4 | Band 5 |
|---|---|---|---|---|---|
| Flat | – | – | – | – | – |
| Loudness (at low volume) | 115 Hz, +10.5 dB, Q 1.1 | 180 Hz, +8.5 dB, Q 1.1 | – | – | 10.5 kHz, +10 dB, Q 0.7 |
| Natural | 120 Hz, +7 dB, Q 1.4 | 175 Hz, +7 dB, Q 1.4 | 700 Hz, −1.5 dB, Q 0.5 | 7.8 kHz, +7 dB, Q 1.4 | 12.5 kHz, +8.5 dB, Q 1.2 |
| Rock | 130 Hz, +9 dB, Q 1 | – | 900 Hz, −4 dB, Q 0.7 | 3.5 kHz, +2 dB, Q 1 | 10.5 kHz, +8 dB, Q 0.8 |
| Pop | 130 Hz, +6 dB, Q 1 | – | 1.2 kHz, +2 dB, Q 0.8 | – | 10.5 kHz, +5 dB, Q 0.8 |
| Voice | 130 Hz, −8 dB, Q 0.7 | 400 Hz, −1 dB, Q 1 | 1 kHz, +2 dB, Q 1 | 3 kHz, +6 dB, Q 0.8 | 8 kHz, +3 dB, Q 1 |
| Clear | 130 Hz, −2 dB, Q 1 | 400 Hz, −2 dB, Q 1 | – | 3.5 kHz, +3 dB, Q 1 | 9.5 kHz, +9 dB, Q 0.7 |
| Jazz | 130 Hz, +7 dB, Q 0.9 | 300 Hz, +2 dB, Q 1 | – | 3 kHz, −2 dB, Q 0.8 | 10.5 kHz, +3 dB, Q 0.8 |

### How the EQ follows the volume

The volume slider covers −40 dB (just above 0 %) to 0 dB (100 %), 0.4 dB per 1 %.

- **Loudness:** the bass boost is strongest at low volume (up to about 48 %), then shrinks and is gone from 85 % on. The treble boost stays at +10 dB up to 75 % and then also falls to zero.
- **All other profiles:** the boosts are fixed at normal volume. Near full volume they shrink as far as the headroom needs it, so the mids keep getting louder up to 100 % and the output does not exceed digital full scale.
- **High-pass:** a fixed 80 Hz filter (4th order Butterworth, 24 dB/octave) runs in every profile, Flat included. The speaker plays little below that, but the cone movement would reach the microphones as vibration. It changes the curves by less than 0.3 dB above 115 Hz.
- **Bass limit:** in every profile the range below about 250 Hz is held at about −6 dBFS or less, because that is where the small speaker distorts. In Flat this only acts above 85 %. In the profiles with a bass boost it starts earlier, for example at about 59 % in Natural. The mids and highs are not affected.

### Measurements

Measured on a rev 3 prototype with the original speaker, using REW and a calibrated UMIK-1 microphone: logarithmic sweep with a −12 dBFS peak, 48 kHz, −15 dB volume, all profiles from the same microphone position, 25 cm from the speaker, with the Nest Mini lying on a table. The result includes the enclosure and the surroundings, so it is not an anechoic response. The sweeps, the chart and the tables below were made before the 80 Hz high-pass was added, which lowers the 63 Hz values by about 9 dB and the 100 Hz values by 0.7 dB.

![Response of the EQ profiles compared with Flat](pics/eq_profiles_response.png)

The Flat curve is measured. The other curves are the measured Flat response plus the calculated filters. This was checked by sweeping all eight profiles with an earlier tuning: between 125 Hz and 15 kHz every measured profile was within 1.0 dB of the calculation. Natural has not changed since then, and the current Loudness was swept again at −14, −8 and −4 dB volume with the same result.

Level relative to the 300 Hz – 4 kHz average of the same profile (dB, 1/3 octave smoothing), at a volume of −22 dB or less, where every boost is fully active:

| Profile | 63 Hz | 100 Hz | 160 Hz | 250 Hz | 500 Hz | 1 kHz | 2 kHz | 5 kHz | 8 kHz | 10 kHz | 16 kHz |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Flat | −29 | −16 | −9 | −2 | +3 | +1 | 0 | −5 | −12 | −17 | −22 |
| Loudness | −25 | −5 | +4 | +4 | +4 | 0 | 0 | −2 | −5 | −8 | −17 |
| Natural | −26 | −8 | +1 | +2 | +3 | 0 | 0 | −1 | −1 | −6 | −15 |
| Rock | −25 | −8 | −1 | +1 | +3 | −2 | +1 | 0 | −4 | −8 | −16 |
| Pop | −28 | −13 | −5 | −2 | +3 | +1 | 0 | −5 | −9 | −13 | −20 |
| Voice | −35 | −25 | −19 | −9 | 0 | +1 | +3 | −2 | −10 | −16 | −23 |
| Clear | −30 | −18 | −12 | −5 | +1 | 0 | +2 | +1 | −3 | −8 | −17 |
| Jazz | −26 | −10 | −2 | +2 | +5 | 0 | −1 | −5 | −10 | −14 | −20 |

- Without EQ the speaker is fairly even between about 250 Hz and 5 kHz, and falls off on both sides. There is little usable output below about 80 Hz, so the bass boosts are centered above that.
- Natural reduces the deviation from the average level between 120 Hz and 14.5 kHz from 6.3 dB to 3.3 dB (RMS).
- Distortion (THD, 1/6 octave medians) at −15 dB volume is at most about 1.5 % between 250 Hz and 5 kHz for every profile. Between 100 and 230 Hz it is 3 to 5 %, partly measurement noise.
- Bass distortion rises with the volume, which is why the bass limit was added. The following values were measured without it. The highest value between 100 and 230 Hz is 6.6 % with Loudness at −4 dB, and with Flat at 100 % it is 8 % for a −12 dBFS sweep and 11.5 % for a −9 dBFS sweep. Above 500 Hz it stays below 2.5 % in all three cases.
- Loudness follows the volume setting within 0.5 dB up to −4 dB, so the speaker shows no compression at the level of the sweep.
- Levels above −9 dBFS at 100 % volume have not been measured. Music peaks can be up to 9 dB higher.

## Microphones and mute

- 3 PDM microphones, connected to the ESP32-P4 through an SN74LVC125A buffer.
- The original mute slide switch (flex cable pin 2) is read by the S3 and also acts **in hardware**: in the muted position the microphone LDO is switched off and the buffer outputs go high-impedance, so the microphones cannot be enabled from firmware.

## Sensor expansion (Qwiic)

J4 is a 4-pin Qwiic / STEMMA QT compatible connector (JST SH, 1.0 mm) for adding external I²C sensors without soldering. It was added in rev 4, so the rev 3 prototype boards do not have it.

| J4 pin | Signal |
|---|---|
| 1 | GND |
| 2 | 3.3 V (S3 supply rail) |
| 3 | SDA (ESP32-S3 GPIO5) |
| 4 | SCL (ESP32-S3 GPIO6) |

Sensors on J4 are handled by the ESP32-S3, so any I²C sensor supported by ESPHome can be used. Some examples:

| Measurement | Sensor | ESPHome default address |
|---|---|---|
| Temperature, humidity | SHT4x | 0x44 |
| Temperature, humidity, pressure | BME280 | 0x77 |
| CO₂, temperature, humidity | SCD4x | 0x62 |
| Air quality (VOC / NOx) | SGP4x | 0x59 |
| Ambient light | BH1750 / VEML7700 | 0x23 / 0x10 |

- J4 shares the internal I²C bus with the amplifier and the touch controller. Addresses **0x2C** (TAS5805M) and **0x5A** (MPR121) are already in use.
- 3.3 V only. The bus already has 4.7 kΩ pull-ups on the board.
- The Nest Mini enclosure has very little free space, so most sensor boards will not fit inside. Expect to mount the sensor outside and route the cable out. Temperature sensors also read more accurately away from the heat of the board.

## Programming

Each ESP has its own unpopulated 5-pin pogo / header footprint: GND, BOOT, RST, USB D−, USB D+.

| Header | Chip | USB |
|---|---|---|
| J1 | ESP32-S3 | native USB (USB Serial/JTAG) |
| J2 | ESP32-C6 | native USB (USB Serial/JTAG) |
| J3 | ESP32-P4 | USB 1.1 FS (GPIO24/25) |

After the S3 has been flashed, it can program and update the P4 and the C6 over UART, controlling their boot and reset lines.

## PCB

- 4 layers, 1.6 mm: F.Cu signal / In1 GND / In2 power planes / B.Cu signal.
- In1 is a solid ground layer with a separate GNDA area under the TAS5805M power stage. GNDA joins GND at a single point next to the amplifier (net tie NT1), and no I²S or I²C trace crosses the gap between the two.
- All vias 0.4 / 0.3 mm (24 thermal vias under the TAS5805M).
- Two Johanson 2450AT18A100E chip antennas (S3 and C6), each with its own keepout, LC matching network, RF netclass and GND via fence.
- GND stitching vias along the board edge.
- Custom DRC rules (`.kicad_dru`) allow the narrow RF track at the ESP32-S3 and ESP32-C6 antenna pins.
- Intentional DRC exclusions (microphone pads at the acoustic openings, touch pads with NPTH, I²S fan-out, programming footprint overlap) are documented with reasons in the project file.

## Hardware changes in rev 4 (compared to rev 3)

- GNDA limited to the TAS5805M power stage and joined to GND at net tie NT1. R70 removed.
- MIC_DATA_M_2 rerouted away from the GNDA area.
- ESP32-P4 core supply: output capacitor C17 moved next to the inductor (L3), with more vias.
- U1 changed from TLV62569DRLR to TLV62569DBVR (SOT-23-5), the version verified by Espressif.
- Qwiic connector (J4) added.

### Planned for rev 4, not in the design files yet

- **Lower output inductors:** L11 and L12 (10 µH) are too tall for the upper stiffener plate of the enclosure. They will be replaced by four Coilcraft XGL5020-472MEC (4.7 µH, max. 2.1 mm high), two in series per output, one on the top side and one directly below it on the bottom side.
- **ESP32-P4 flash (U9) moved** away from the locating pin of the housing, with a component keepout around the pin.

The last rev 3 design files are in commit [`17d3002`](https://github.com/iMike78/nest-mini-drop-in-pcb/tree/17d3002).

## Hardware changes in rev 3 (compared to rev 2)

- XMOS XU316 replaced by ESP32-P4 (with its own flash and TLV62569 core supply).
- ESP32-C6 section added as an assembly option (Full / No C6 variants).
- USB-C input, FUSB302B PD controller, USB mux and the GPIO expander removed. Power comes from the original 14 V input, or from the 14 V / 5 V / 3.3 V bench and test pads.
- Programming moved to per-chip pogo footprints with USB.
- S3 controls the P4 and C6 boot/reset lines and has a UART to both.
- 14 V input protection added (series Schottky + TVS), plus bench supply pads TP1/TP4 (14 V) and test pads TP2 (5 V) / TP3 (3.3 V).
- Speaker solder pads TP8/TP9 added next to the speaker connector.
- TAS5805M changed to mono PBTL with 10 µH output inductors.
- Microphone buffer and microphone LDO controlled by the hardware mute switch.
- TPS62130 regulators: DEF tied to GND, PG not used.
- Complete re-layout in KiCad 10, with RF keepouts, matching networks and via fencing for both antennas.

## Tools used

- 🛠️ KiCad 10
- 🧰 SnapEDA / LCSC for footprint sourcing

## References

### Home Assistant Voice Preview Edition resources (inspiration)
- https://www.home-assistant.io/blog/2024/12/19/voice-preview-edition-the-era-of-open-voice/
  - https://voice-pe.home-assistant.io/resources/
    - https://support.nabucasa.com/hc/en-us/articles/26195279589277-Home-Assistant-Voice-Preview-Edition-PCB-design-files
      - https://raw.githubusercontent.com/NabuCasa/support/refs/heads/main/static/docs/voice/home_assistant_voice_pe_schematic_v1.0_241009.pdf

#### ESPHome firmware for Home Assistant Voice PE

- https://github.com/esphome/home-assistant-voice-pe
  - https://esphome.github.io/home-assistant-voice-pe/
- https://voice-pe.home-assistant.io/

### ESP32-P4 resources

- https://www.espressif.com/en/products/socs/esp32-p4
- https://documentation.espressif.com/esp32-p4_datasheet_en.html
- https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/

## License

This project is licensed under the [CERN Open Hardware License Version 2 - Strongly Reciprocal (CERN-OHL-S v2)](LICENCE).
Any modified version of this hardware must also be distributed under the same license.

## Development note

AI agents were used as assistants during the development of this hardware, for design review, verification and documentation. All design decisions and the final design files are the author's own.

☕ If you'd like to support this project, feel free to [buy me a coffee on Ko-fi](https://ko-fi.com/imike78)!
