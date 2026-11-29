# Automated Sorting Station | Siemens S7-1500 & WinCC Unified

**PLC programming • Virtual commissioning • Operator HMI**

Automated sorting station developed in **Ladder (LAD)** with **TIA Portal V21** and a **Siemens S7-1500 (CPU 1511-1 PN)**. The system was tested using **S7-PLCSIM Advanced V8** and **Factory I/O**, with a **WinCC Unified Comfort Panel (MTP700)** operator interface.

![Factory I/O sorting station](screenshots/01_factoryio_sorting_station.png)

## Demo

▶ **[Watch the Sorting Station demonstration](videos/Sorting_Station_S7-1500_FactoryIO_WinCC_Unified_Comfort_Demo.mp4)**

*The video shows the simulated machine and WinCC operator interface.*

## What it does

- Detects and classifies products using a **vision sensor** (blue, green and additional metal-type logic).
- Controls **entry/exit conveyors**, **stop blade** and **three sorting lanes**.
- Counts sorted products and provides **Start, Stop and Reset** operation.
- Supports **Auto/Manual pause and resume** of the automatic sequence.
- Displays product color, machine status and production counters on the **WinCC Unified Comfort HMI**.

## Operator HMI

The **MTP700 Unified Comfort** screen displays live production information and machine controls.

![WinCC Unified operator panel](screenshots/07_wincc_unified_operator_hmi.png)

## PLC and commissioning

The sorting sequence is implemented in the `Sorting_Auto` function block using a step-based state machine, timers and CTU counters.

| Technology | Purpose |
| --- | --- |
| **TIA Portal V21 / LAD** | PLC logic |
| **Siemens S7-1500** | Controller |
| **S7-PLCSIM Advanced V8** | PLC simulation |
| **Factory I/O** | Virtual sorting station |
| **WinCC Unified Comfort (MTP700)** | Operator HMI |

### Project screenshots

| Factory I/O operator station | Ladder sequence |
| --- | --- |
| ![Factory I/O control panel](screenshots/02_factoryio_operator_panel.png) | ![Ladder entry conveyor control](screenshots/04_ladder_entry_conveyor_control.png) |

## Files

- [`project/`](project/) — TIA Portal `.zap21` archive
- [`screenshots/`](screenshots/) — Factory I/O, LAD and WinCC images
- [`videos/`](videos/) — recorded demonstration

> **Scope:** This is a virtual-commissioning and engineering portfolio project, not a safety-certified production system.
