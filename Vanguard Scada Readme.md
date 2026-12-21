# VANGUARD SCADA // Industrial Supervisory Runtime

A browser-based **HMI / SCADA supervisory runtime simulator** built around **ISA-101** high-performance HMI and **ISA-18.2** alarm lifecycle management standards. Simulate a **13.8 kV / 415 V substation** and **process water storage & boosting system** with interactive asset faceplates, fault injection, real-time historian trends, Sequence of Events (SOE) logging, and a live **Modbus TCP/IP** register map directly in the browser.

**Live App:** https://jeffry-lacanglacang.github.io/VANGUARD-SCADA-Industrial-Supervisory-Runtime/  
**Repository:** https://github.com/jeffry-lacanglacang/VANGUARD-SCADA-Industrial-Supervisory-Runtime

## Features

### Operating Scenarios

- **Unit 1: Substation & Process Water** — Normal supervisory operation of the 13.8 kV / 415 V electrical incomer and process water storage/boosting loop.
- **Unit 2: High-Demand Peak Load Scenario** — Elevated load and demand conditions for testing alarms, feeder loading, and operator response.
- **Simulation Controls:** Adjustable scan-speed multiplier (`1x`, `2x`, `5x`) and **PAUSE** control with live `250ms` scan telemetry, PLC link status, and uptime clock.

### Interactive Views (4)

| Key | View | Description |
| :--- | :--- | :--- |
| `1` / `Alt+1` | **Overview / P&ID** | Combined 13.8 kV / 415 V electrical Single-Line Diagram (SLD) and Process Water Storage & Boosting P&ID |
| `2` / `Alt+2` | **Alarms & Events** | ISA-18.2 alarm summary table with lifecycle tracking and Operator Audit / Sequence of Events (SOE) log |
| `3` / `Alt+3` | **Live Trends** | Real-time process and electrical historian chart with hover/tap inspection and CSV export |
| `4` / `Alt+4` | **Modbus I/O Driver** | Live Modbus TCP/IP slave simulator showing Discrete Coils (`FC 01`/`FC 05`) and Holding Registers (`FC 03`/`FC 06`) |

### Electrical SLD & Process Water P&ID

- **Electrical Single-Line Diagram (13.8 kV / 415 V MCC):**
  - `GRID 13.8 kV` → `TX-101` (2.5 MVA Dyn11) → `CB-101` (Main 415 V Incomer Air Circuit Breaker) → `415V MAIN BUS` (`415.0 V`, `50.0 Hz`)
  - Variable-frequency drives `VFD-1` (`M1` / `P-101 MOTOR`) and `VFD-2` (`M2` / `P-102 MOTOR`) with live current (`A`), frequency (`Hz`), and winding temperature (`°C`) telemetry
- **Process Water Storage & Boosting P&ID:**
  - `RAW SUPPLY` → `MOV-101` (Inlet Motorized Valve) → `TK-101` (Storage Tank with `LIT` level indicator and `HH 90%`, `HI 80%`, `LO 20%`, `LL 10%` alarm thresholds)
  - `P-101` (Feed Pump) and `P-102` (Booster Pump) discharging into header instrumentation (`PT-101` bar, `FT-101` m³/h, and `IN-FT` m³/h)

### Asset Faceplates & Supervisory Control

Click any asset on the P&ID or choose it from the selector (`CB-101`, `MOV-101`, `TK-101`, `P-101`, `P-102`) to open its supervisory faceplate:

- **Control Mode & Authority:** Switch between **AUTO (SCADA)** and **MANUAL**.
- **Operator Commands:** `CLOSE / START`, `OPEN / STOP`, and `RESET LATCHED TRIP`.
- **VFD Speed Reference:** Adjust drive frequency reference directly (e.g., `Hz`).
- **Diagnostics:** Inspect **Live Tag Telemetry**, **Interlock Permissives**, and run **Fault Injection & Testing**.

### ISA-18.2 Alarms, Audit & SOE Log

- Filter alarms by **ALL**, **UNACK ONLY**, or **ACTIVE ONLY**.
- Bulk actions: **ACK ALL UNACK**, **ACK LATEST**, and **RESET ALL TRIPS**.
- Tracks **Timestamp**, **Priority**, **Lifecycle State**, **Tag ID**, **Condition Description**, and **Value / Limit**.
- **Operator Audit & Sequence of Events (SOE) Log** records timestamped category, source/tag, and event messages with a **CLEAR LOG** control.

### Real-Time Historian Trends

- Selectable rolling trend windows: **Last 60 Samples**, **Last 120 Samples**, or **Last 240 Samples**.
- **PAUSE CHART** control and hover/tap cursor inspection of historical sample values.
- **EXPORT CSV** button to download buffered historian data for offline analysis.

### Modbus TCP/IP Slave Simulator & I/O Register Map

- Displays simulated link metadata (`SLAVE ID: 01`, `10.14.22.10`).
- Toggle 32-bit word ordering between **ABCD (Big-Endian)** and **CDAB (Word-Swapped)**.
- **Discrete Coils (`FC 01` Read / `FC 05` Write):** Inspect mapped tag states and trigger `FC 05` write tests.
- **Holding Registers (`FC 03` Read / `FC 06` Write):** View `Hex`, `Uint16`, decoded engineering values, and perform raw `FC 06` writes.

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `1`–`4` or `Alt+1`–`Alt+4` | Switch between Overview/P&ID, Alarms & Events, Live Trends, and Modbus I/O Driver |
| `A` | Acknowledge all unacknowledged alarms (`ACK ALL`) |
| `Space` | Pause / resume simulation |
| `Esc` | Reset asset selection |

## Quick Start

### Run Online

Open [https://jeffry-lacanglacang.github.io/VANGUARD-SCADA-Industrial-Supervisory-Runtime/](https://jeffry-lacanglacang.github.io/VANGUARD-SCADA-Industrial-Supervisory-Runtime/) in any modern desktop or mobile browser.

### Run Locally

No build tools or dependencies are required. Clone the repository and serve it with a local HTTP server:

```bash
git clone https://github.com/jeffry-lacanglacang/VANGUARD-SCADA-Industrial-Supervisory-Runtime.git
cd VANGUARD-SCADA-Industrial-Supervisory-Runtime
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Project Scope & Disclaimer

This application is an **interactive browser-based simulation** intended for training, demonstration, and educational exploration of SCADA/HMI workflows, ISA-101/ISA-18.2 conventions, and Modbus register mapping. It is **not** connected to physical field PLCs or live industrial equipment.

## License

Add your preferred license here (for example, MIT or Personal & Educational Use License) once a `LICENSE` file is added to the repository.

## Author

**Jeffry Lacanglacang**  
GitHub: [github.com/jeffry-lacanglacang](https://github.com/jeffry-lacanglacang)  
Portfolio: [jeffry-lacanglacang.github.io/Online-Portfolio](https://jeffry-lacanglacang.github.io/Online-Portfolio/)
