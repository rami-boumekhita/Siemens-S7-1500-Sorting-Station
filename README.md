# Automated Sorting Station | Siemens S7-1500 Virtual Commissioning

Virtual commissioning of an **automated product sorting station** using **Siemens TIA Portal V21**, **S7-PLCSIM Advanced V8** and **Factory I/O**. The PLC program is written in **Ladder (LAD)** for an **S7-1500 CPU 1511-1 PN**.

The station detects products, manages the inlet and outlet conveyors, controls a stop blade, routes products to sorting lanes and counts sorted parts.

![Factory I/O automated sorting station](screenshots/01_factoryio_sorting_station.png)

## Demonstration video

▶️ **[Watch the Factory I/O sorting demonstration](videos/Demonstration_Tri_Automatise_S7-1500_FactoryIO.mp4)**

The video demonstrates the virtual machine controlled by the Siemens PLC program. *The link becomes active after the MP4 file is added to the `videos` folder.*

## Main technologies

- **Siemens TIA Portal V21** — SIMATIC S7-1500 (CPU 1511-1 PN)
- **Ladder (LAD)** — sequential PLC logic using an FB and an instance DB
- **S7-PLCSIM Advanced V8** — virtual PLC execution
- **Factory I/O** — 3D plant simulation and virtual commissioning

## Functional overview

- Product identification through the **Vision Sensor**
- Automatic entry and exit conveyor sequencing
- **Stop Blade** control and timed release
- Product routing by detected type to the sorting lanes
- **Counters** for each sorting lane
- Operator control panel with start, stop, reset and auto/manual selection
- Online PLC monitoring and functional tests

The Factory I/O scene is primarily tested with **blue and green products**. The PLC also contains a sorting path for the additional numerical type group (`7–9`).

## PLC sequence

The automatic logic is implemented in `Sorting_Auto` using a `Step` variable:

| Step | Function |
| --- | --- |
| `0` | Idle / stopped |
| `1` | Wait for and identify a product |
| `2` | Hold the product using the Stop Blade and a timer |
| `3–4` | Green-product sorting and exit detection |
| `5–6` | Blue-product sorting and exit detection |
| `7–8` | Additional product-type sorting path |

The `DetectedType` variable memorizes the Vision Sensor result. A `ProductClearedVision` flag and timed clearance logic help coordinate conveyor flow and Stop Blade reactivation. Exit detection returns the machine to the next sorting cycle.

## Operator panel

The Factory I/O station includes a simulated **physical operator panel** with push buttons, a selector switch and sorting counters. This panel is part of the virtual plant; it is **not** a WinCC HMI screen.

<img src="screenshots/02_factoryio_operator_panel.png" alt="Factory I/O operator panel" width="420" />

## PLC monitoring and Ladder examples

**I/O monitoring** — checking actuator outputs and PLC communication:

![TIA Portal PLC I/O monitoring](screenshots/03_tia_plc_io_monitoring.png)

**Entry Conveyor control** — state-based conveyor operation:

![TIA Portal Ladder entry conveyor network](screenshots/04_ladder_entry_conveyor_control.png)

**Sorting FB online values** — monitoring the active step, detection and counters:

![TIA Portal sorting FB online values](screenshots/05_tia_sorting_fb_online_values.png)

**Sorting-cycle completion and reset** — transition to the next product:

![TIA Portal Ladder sorting completion](screenshots/06_ladder_sorting_complete_reset.png)

*The LAD screenshots are commissioning snapshots. For the authoritative current program, use the archived TIA Portal project.*

## PLC / Factory I/O communication

The simulated PLC exchanges sensor and actuator values with Factory I/O through the Siemens S7-PLCSIM driver.

Selected I/O addresses:

| Address | Signal |
| --- | --- |
| `%ID30` | Vision Sensor (`DInt`) |
| `%I0.0` | AtExit sensor |
| `%Q0.0` | Entry Conveyor |
| `%Q0.1` | Stop Blade |
| `%Q0.2` | Exit Conveyor |
| `%Q0.3–%Q1.0` | Sorter actuators and belts |
| `%QD30`, `%QD34`, `%QD38` | Sorting counters |

**Commissioning detail:** `AtExit` is normally TRUE when the beam is clear and becomes FALSE while a product interrupts it. Stop and Emergency Stop logic reflects normally closed signals in this simulation.

## Running the project

1. Restore the archived `.zap21` project in **TIA Portal V21**.
2. Start the **S7-PLCSIM Advanced** PLC instance and download the program.
3. Put the simulated CPU in **RUN**.
4. Open the **Sorting Station** scene in Factory I/O.
5. Connect Factory I/O to the matching S7-PLCSIM Advanced instance.
6. Start the simulation and operate the panel to test sorting and counting.

The Factory I/O scene/software must be available separately; the PLC archive alone is not the complete simulation environment.

## Repository contents

```text
Siemens-S7-1500-Sorting-Station/
├── README.md
├── screenshots/
│   ├── 01_factoryio_sorting_station.png
│   ├── 02_factoryio_operator_panel.png
│   ├── 03_tia_plc_io_monitoring.png
│   ├── 04_ladder_entry_conveyor_control.png
│   ├── 05_tia_sorting_fb_online_values.png
│   └── 06_ladder_sorting_complete_reset.png
├── videos/
│   └── Demonstration_Tri_Automatise_S7-1500_FactoryIO.mp4
└── project/
    └── Sorting_System_S7_1500.zap21
```

The video and `.zap21` archive should be added from your local computer. The actual archive filename may be different.

## Project scope

This project demonstrates **PLC sequencing, virtual commissioning and industrial automation testing**. It is a simulation and is not presented as a safety-certified production machine. WinCC HMI/SCADA screens are **not included** in this repository version.
