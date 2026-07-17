# Study & Construction of a Small Autonomous Photovoltaic System

**Bachelor Thesis — Department of Industrial Engineering and Management (Automation Engineering), International Hellenic University, Thessaloniki, 2023**

**Author:** Georgios Stavaras (2017069) · **Supervisor:** Assoc. Prof. Fotis Stergiopoulos

> Μελέτη και Κατασκευή Μικρού Αυτόνομου Φωτοβολταϊκού Συστήματος

This repository documents my thesis project: the complete design, construction and testing of a **small off-grid (autonomous) photovoltaic system**, built from scratch — including a **custom pure sine wave DC/AC inverter** on a self-designed PCB, a **self-built 4S Li-ion battery pack**, a DC/DC charging stage, and a 12 V solar panel. The full system was tested on the bench and in the field, successfully converting sunlight into stable **230 V / 50 Hz AC power** for real household loads.

📄 The full thesis (in Greek, with English abstract) is available in [`docs/`](docs/).

![Complete autonomous PV system under outdoor test — solar panel, charger, battery and inverter powering an AC lamp](images/outdoor-test-solar-panel.jpg)

---

## Why this project

Rising energy prices and the energy crisis in Greece make small-scale self-production of electricity increasingly attractive for households. Commercial off-grid equipment is a black box: this thesis takes the opposite approach and **builds every stage of the power chain by hand**, in order to fully understand — and document — how solar energy becomes usable AC power:

```
Solar panel (12 V / 18 V max) ──► DC/DC converters (buck + boost) ──► 4S Li-ion battery (16.8 V)
                                                                            │
                                                                            ▼
                                     Household AC loads ◄── Pure sine inverter (EG8010 + IRFB4110) ──► 230 V / 50 Hz
```

The thesis has two parts:

- **Theoretical part** — operating principles of every building block: MOSFETs, PCBs, integrated circuits, inverter topologies (square wave, modified sine, pure sine, micro/string/hybrid inverters), MPPT charge control algorithms (P&O, incremental conductance, fractional open-circuit voltage), lead-acid vs Li-ion storage, PV panel physics, off-grid architectures, and net metering in Greece.
- **Experimental part** — the actual design and construction of the system, described below.

---

## 1. The pure sine wave inverter (the core of the project)

The most complex component of an off-grid system is the inverter. Instead of buying one, I designed and built a low-power **pure sine wave inverter** around the **EGS002 driver board** with the **EG8010 SPWM controller ASIC** and the **IR2110S gate driver**, switching a full bridge of four **IRFB4110** power MOSFETs.

| | |
|---|---|
| Topology | Full-bridge, sinusoidal PWM (SPWM) |
| Control IC | EG8010 (dedicated single-phase pure-sine ASIC) |
| Gate driver | IR2110S (high/low-side, up to 500–600 V rated) |
| Power switches | 4 × IRFB4110 N-channel MOSFETs (up to ~370 W each → ~1.48 kW theoretical bridge capability) |
| Output | 230 V AC, 50 Hz (jumper-selectable 50/60 Hz), via low-frequency transformer + LC output filter |
| Protections | Overcurrent (shunt-based, 0.5 V trip), undervoltage lockout (UVLO), overtemperature, short-circuit, soft-start, dead-time control |

The circuit was drawn as a full schematic, laid out as a PCB and **fabricated on order in China**; all components were then hand-soldered and brought up stage by stage.

**Schematic:**

![EG8010 full-bridge inverter schematic with voltage feedback, current sensing and totem-pole gate stages](images/eg8010-inverter-schematic.jpg)

**The custom PCB, assembled:**

| Assembled board | Top view |
|---|---|
| ![Assembled inverter PCB](images/inverter-pcb-assembled.jpg) | ![Inverter PCB top view](images/inverter-pcb-top-view.jpg) |

Bill of materials highlights: EGS002 module, IRFB4110 & 95N03 MOSFETs, S8050 transistors, LM7805 regulator, 1N4148 diodes, NTC 10K thermistor, electrolytic capacitors (1 µF/250 V, 4700 µF/25 V, 100 µF/25 V), 100 nF ceramics, resistor set from 10 Ω to 100 kΩ.

PCB design considerations covered in the thesis: component placement for thermal management, wide high-current copper traces, solid ground plane for EMI suppression, and signal-integrity aware routing of the SPWM drive signals.

**Output transformer and filter stage:**

| Toroidal transformer coupling | Output filtering & AC wiring |
|---|---|
| ![Inverter with toroidal transformer](images/inverter-with-toroidal-transformer.jpg) | ![Output filter and wiring](images/output-filter-and-wiring.jpg) |

---

## 2. Energy storage — self-built 4S Li-ion pack

Storage is a **4S series pack of Panasonic NCR18650B Li-ion cells** (2700 mAh nominal each), giving **16.8 V at full charge** (4 × 4.2 V). Li-ion was chosen over lead-acid for its high energy density (214 Wh/kg), low self-discharge, absence of memory effect, and tolerance of high discharge currents at low cost.

![Self-built 4S battery pack with Panasonic NCR18650B cells](images/battery-pack-4s-18650.jpg)

| Cell parameter (NCR18650B) | Value |
|---|---|
| Nominal capacity | 2700 mAh (min) / 2900 mAh (max) |
| Nominal voltage | 3.6 V |
| Charging | CC-CV, 1925 mA, 4.20 V, ~3 h |
| Energy density | 577 Wh/l · 214 Wh/kg |
| Weight | ≤ 46.5 g per cell |

---

## 3. Charging stage — DC/DC conversion from the panel

A 12 V-class PV panel delivers up to **18 V at its maximum power point**. To feed the 12 V inverter input and charge the 16.8 V battery, the design uses:

- a **buck converter** to regulate the panel voltage down for the inverter supply rail, and
- a **boost converter** to step up to the 16.8 V CC-CV charging voltage of the pack.

The boost stage was chosen for its simplicity (inductor, switch, diode, capacitor) and very high efficiency — well-designed boost converters reach up to ~99 %. The thesis also analyses full **MPPT charge controllers** (P&O, INC, FOCV algorithms) as the production-grade evolution of this charging stage.

![Boost converter charging stage with heatsink](images/boost-converter-charger.jpg)

---

## 4. Bringing it up — bench testing

The inverter was brought up progressively on a laboratory bench power supply before ever touching the battery or panel: first the drive electronics, then the bridge with a test transformer and the feedback filter capacitor.

![Bench test setup with lab PSU, multimeter and load lamp](images/bench-testing-setup.jpg)

**First milestone:** with just **20 V DC** from the bench supply, the inverter produced its first stable **~220 V AC output**:

![Multimeter reading ~222 V AC at the inverter output](images/multimeter-220v-output.jpg)

**Waveform verification on the oscilloscope** — from the raw SPWM switching waveform to the clean filtered sine:

| SPWM switching waveform | Square drive signal |
|---|---|
| ![SPWM switching waveform](images/scope-spwm-switching-waveform.jpg) | ![Square drive signal](images/scope-square-drive-signal.jpg) |

| Filtered pure sine output | 50 Hz sine detail |
|---|---|
| ![Pure sine output](images/scope-pure-sine-output.jpg) | ![Sine 50 Hz detail](images/scope-sine-50hz-detail.jpg) |

The filtered output is a clean, low-distortion sine wave at mains frequency — exactly what sensitive household electronics require, and the key advantage of the EG8010 SPWM approach over cheap modified-sine designs.

![First real load test — AC lamps driven by the inverter](images/first-load-test-lamps.jpg)

---

## 5. Field testing — the complete autonomous system

Finally, the whole chain was assembled on a portable board and tested outdoors: **panel → charger → battery → inverter → 230 V lamp**, running fully off-grid.

| Daylight — charging while powering the load | Full system on its portable board |
|---|---|
| ![Outdoor test, panel and load](images/outdoor-test-panel-and-load.jpg) | ![Outdoor test, full system](images/outdoor-test-full-system.jpg) |

And the real proof of autonomy — **after dark, on stored solar energy alone**:

| | |
|---|---|
| ![Night test, lamp running on battery](images/night-test-lamp-on-battery.jpg) | ![Night test, system running](images/night-test-system-running.jpg) |

---

## Skills demonstrated

- **Power electronics design**: full-bridge SPWM inverter topology, gate driving, dead-time, output LC filtering, protection circuits (OCP/UVLO/OTP)
- **PCB design & fabrication**: schematic capture, layout for high-current and thermal constraints, outsourced fabrication, hand assembly and staged bring-up
- **Energy storage engineering**: Li-ion cell selection, series pack construction, CC-CV charging characteristics
- **DC/DC conversion**: buck & boost converter design and application; MPPT algorithm analysis
- **Test & measurement**: oscilloscope waveform analysis, bench PSU bring-up, multimeter verification, field testing
- **Renewable energy systems**: off-grid PV architecture, panel series/parallel configurations, net metering framework in Greece

---

## Repository contents

```
├── README.md            ← you are here
├── docs/
│   └── thesis-stavaras-georgios-2017069.docx   ← full thesis (Greek, English abstract)
└── images/              ← photos of the build and testing
```

---

## Περίληψη (Greek summary)

Η πτυχιακή αυτή εργασία μελετά και κατασκευάζει ένα μικρό αυτόνομο φωτοβολταϊκό σύστημα: έναν ιδιοκατασκευασμένο αντιστροφέα καθαρού ημιτόνου βασισμένο στον οδηγό EGS002 (EG8010 + IR2110S) με τέσσερα MOSFET IRFB4110 σε τυπωμένη πλακέτα ειδικής παραγγελίας, συσσωρευτή 4S από κελιά Panasonic NCR18650B (16,8 V), μετατροπείς buck/boost για τη φόρτιση από φωτοβολταϊκό πάνελ 12 V, και πλήρεις δοκιμές σε πάγκο και σε πραγματικές συνθήκες με παραγωγή σταθερής τάσης 230 V / 50 Hz.

## Acknowledgements

Supervisor **Assoc. Prof. Fotis Stergiopoulos** (International Hellenic University); **Georgios Loulourgas** for his valuable assistance; and my mother **Konstantina Mega** for her support and funding of this work.

## License

Thesis text, photographs and design © 2023 Georgios Stavaras. Shared here for portfolio and educational purposes.
