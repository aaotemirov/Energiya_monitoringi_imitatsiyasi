# Energy Monitoring System: Simulation, Data Acquisition, and Cloud-Based Monitoring

**A hardware–software research platform for modelling, simulating, instrumenting, and monitoring electrical energy-system components**

[![Repository](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/aaotemirov/Energiya_monitoringi_imitatsiyasi)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24866193.svg)](https://doi.org/10.5281/zenodo.24866193)
[![Platform](https://img.shields.io/badge/Simulation-Proteus-blue)](https://www.labcenter.com/)
[![Controller](https://img.shields.io/badge/Controller-Arduino%20Mega-00979D?logo=arduino)](https://www.arduino.cc/)
[![Language](https://img.shields.io/badge/Language-Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-Research%20prototype-orange)](#current-status-and-limitations)

> **Repository:** <https://github.com/aaotemirov/Energiya_monitoringi_imitatsiyasi>

---

## 1. Project overview

This repository contains an experimental hardware–software platform developed to study the modelling and simulation of electrical-energy-system components, microcontroller-based data acquisition, serial communication, and remote monitoring. The project combines electronic circuit models prepared in **Proteus Design Suite**, an **Arduino Mega**-based control and acquisition layer, and **Python** software for serial-data processing and cloud communication.

The repository is organised around four functional modules:

1. **Energy transmission** – a Proteus model for investigating the electrical transmission section.
2. **Energy reception** – a Proteus model and an Arduino Mega firmware image for the receiving and monitoring section.
3. **Inverter** – a separate circuit model for studying DC/AC energy conversion.
4. **Communication and monitoring** – serial-data acquisition and transfer to a cloud service.

The platform is intended for experimental investigation and pre-prototype verification. A Proteus simulation is not, by itself, evidence of the performance, safety, or field reliability of a physical power installation. Any hardware deployment requires independent electrical protection, isolation, calibration, and safety validation.

## 2. Research purpose and objectives

### 2.1. Purpose

The purpose of the project is to provide an integrated experimental environment in which electrical subsystem models, embedded control, data exchange, and remote monitoring can be examined before or alongside the development of a physical prototype.

### 2.2. Objectives

The project addresses the following objectives:

- model selected energy-transmission and energy-reception circuits;
- simulate an inverter subsystem in Proteus;
- connect an Arduino Mega-based control/acquisition model to the simulated system;
- exchange data between the simulation and a host computer through a serial interface;
- parse and map incoming measurements to monitoring variables using Python;
- demonstrate cloud-oriented publication of selected measurements and source-status indicators;
- provide a modular repository structure that supports repeatable simulation and further development.

## 3. System architecture

The platform is organised into a sequence of electrical, embedded, host-computing, and remote-monitoring layers.

```text
                 ELECTRICAL-ENERGY SYSTEM MODEL
                               │
             ┌─────────────────┼─────────────────┐
             │                 │                 │
       TRANSMISSION        INVERTER         RECEPTION
          MODEL              MODEL             MODEL
             │                 │                 │
             └─────────────────┴─────────────────┘
                               │
                    ARDUINO MEGA INTERFACE
                               │
                     SERIAL COMMUNICATION
                         (e.g., COM3)
                               │
                         PYTHON HOST
                    parsing / mapping / logging
                               │
                   CLOUD COMMUNICATION LAYER
                   Arduino IoT Cloud in v7 script
                               │
                    REMOTE MONITORING VARIABLES
                electrical / environmental / status data
```

**Implementation note.** The folder is currently named `MQQT v2` in the repository. However, the inspected root-level `Serial_sent_v7.py` imports `ArduinoCloudClient` from `arduino_iot_cloud` and connects to **Arduino IoT Cloud**. Therefore, this README does not describe that script as a direct MQTT client. The directory name is retained here to match the existing repository path. The presence of an MQTT-specific Proteus project or earlier experimental files should not be interpreted as proof that the `Serial_sent_v7.py` implementation publishes directly to an MQTT broker.

### 3.1. Functional layers

| Layer | Main component | Function |
|---|---|---|
| Electrical modelling | Proteus Design Suite | Models the transmission, reception, and inverter circuits |
| Embedded interface | Arduino Mega | Exchanges measurement and control-related values with the simulated circuit |
| Host-side processing | Python | Reads serial messages, parses values, maps variables, and logs events |
| Remote monitoring | Arduino IoT Cloud in `Serial_sent_v7.py` | Publishes registered variables to a cloud dashboard/service |

## 4. Repository modules

### 4.1. Energy transmission model

**Directory:** `1. Uzatish/`

The transmission module contains Proteus project files and a PDF document associated with the model.

| File | Description |
|---|---|
| `Azizbek_Uzatish.pdsprj` | Proteus project for the transmission section |
| `Simulyatsiya_1.1(Azizbek).pdsprj` | An additional transmission-simulation project version |
| `Azizbek_Uzatish.PDF` | PDF documentation or schematic export associated with the module |
| `Project Backups/` | Proteus project backup files, where present |

The module can be used to inspect circuit connections and simulate the selected transmission configuration. Its numerical operating limits must be taken from the actual circuit parameters and validated against the intended physical system.

### 4.2. Energy reception and Arduino interface

**Directory:** `2. Qabul/`

| File | Description |
|---|---|
| `Qabul_V2.pdsprj` | Proteus project for the reception section |
| `Qabul_V2.PDF` | PDF documentation or schematic export associated with the module |
| `ARDUINO_MEGA_1.HEX` | Firmware image referenced by the Proteus Arduino Mega model |
| `Project Backups/` | Proteus project backup files, where present |

The HEX image is intended to be associated with the corresponding Arduino Mega component in Proteus. The selected microcontroller model, clock configuration, firmware image, and pin mapping must be mutually consistent.

### 4.3. Inverter model

**Directory:** `Invertor/`

| File | Description |
|---|---|
| `Invertor.pdsprj` | Proteus project for the inverter subsystem |
| `Project Backups/` | Project backup files, where present |

This module provides a circuit-level simulation environment for examining the inverter configuration. Conversion efficiency or waveform-quality claims should only be reported after defining the input/output measurement points and carrying out a documented simulation or physical measurement procedure.

### 4.4. Serial and cloud communication

**Directory:** `MQQT v2/`

The directory name is preserved exactly as it appears in the repository. It contains a Proteus project and several Python development versions used during the communication experiments.

| File | Description |
|---|---|
| `mqqt_v2.pdsprj` | Proteus project stored in the communication directory |
| `Python to serial/Serial sent.py` | Early serial-communication script |
| `Python to serial/Serial_sent_v2.py` – `Serial_sent_v7.py` | Iterative script versions used during development |
| `Project Backups/` | Project backup files, where present |

The root-level `Serial_sent_v7.py` is also present. The current v7 script uses `pyserial` to read a serial port and the `arduino_iot_cloud` client to update cloud variables. Its visible configuration uses `COM3` and `9600` baud as defaults. These are configuration values, not universal requirements; they must be changed to match the user's serial-port assignment and the firmware configuration.

## 5. Measurement variables and data model

The v7 Python script registers and maps a set of variables associated with electrical and environmental conditions. The names below follow the variable mapping in the script; the physical meaning and units should be checked against the Proteus circuit, Arduino firmware, and sensor scaling used in a given experiment.

| Domain | Variables / examples | Meaning indicated by the script |
|---|---|---|
| Ambient conditions | `harorat`, `namlik` | Ambient temperature and relative humidity |
| Central supply | `Markaziy_U` | Central-supply voltage |
| DC load | `DC_U`, `DC_I`, `DC_Pow` | DC-load voltage, current, and power |
| AC load | `AC_U`, `AC_I`, `AC_Pow` | AC-load voltage, current, and power |
| Solar/PV-related input | `QP_U`, `QP_Yo`, `QP_Ch` | Voltage, illumination, and dust-related indication |
| Diesel generator | `DG_U`, `DG_hajm` | Generator voltage and fuel-volume indication |
| Battery/storage | `AB_U`, `AB_T`, `AB_ZM` | Battery voltage, temperature, and state-of-charge indication |
| Wind-related input | `sh_U`, `sh_tez`, `sh_yun` | Voltage, wind speed, and wind direction |
| Source status | `status_M`, `status_SH`, `status_QP`, `status_DG`, `status_AB` | Boolean source-status indicators |

**Important:** variable names do not, by themselves, establish sensor accuracy, calibration status, measurement range, or physical units. Those properties must be specified from the sensor datasheets and the actual circuit implementation. The terms `QP`, `DG`, `AB`, and `SH` are retained from the code and should be expanded consistently in any scientific paper.

## 6. Mathematical model and evaluation quantities

This section defines the mathematical quantities that can be used to process and evaluate measurements produced by the platform. The equations are calculation definitions; they do not imply that every quantity is already calculated internally by the current Python script. In particular, the script maps serial values to cloud variables, while the upstream Proteus/Arduino model is responsible for generating or calculating the values sent over the serial interface.

### 6.1. DC electrical power

For a DC circuit, instantaneous electrical power is calculated as

$$
P_{DC}(t)=U_{DC}(t)I_{DC}(t),
$$

where $U_{DC}$ is voltage in volts (V), $I_{DC}$ is current in amperes (A), and $P_{DC}$ is power in watts (W).

For a quasi-steady operating interval, the mean power can be estimated from $N$ samples:

$$
\overline{P}_{DC}=\frac{1}{N}\sum_{k=1}^{N}U_{DC}[k]I_{DC}[k].
$$

### 6.2. AC active power

For a single-phase AC circuit, active power is defined using the instantaneous voltage and current waveforms:

$$
P_{AC}=\frac{1}{T}\int_{t_0}^{t_0+T}u(t)i(t)\,dt.
$$

A sampled implementation is

$$
P_{AC}\approx\frac{1}{N}\sum_{k=1}^{N}u[k]i[k],
$$

provided that voltage and current samples are synchronised and cover an appropriate measurement interval. For sinusoidal conditions, the familiar expression is

$$
P_{AC}=U_{RMS}I_{RMS}\cos\varphi,
$$

where $\varphi$ is the phase displacement between voltage and current. The simplified expression should not be used as a substitute for waveform-based power calculation when substantial waveform distortion is present.

### 6.3. Electrical energy

Energy accumulated over an observation interval is

$$
E(t_0,t_1)=\int_{t_0}^{t_1}P(t)\,dt.
$$

For uniformly or non-uniformly sampled measurements, the trapezoidal approximation is

$$
E\approx\sum_{k=1}^{N-1}\frac{P[k]+P[k+1]}{2}\,(t_{k+1}-t_k).
$$

When power is measured in watts and time in seconds, the result is in joules. Conversion to watt-hours is

$$
E_{Wh}=\frac{E_J}{3600},\qquad E_{kWh}=\frac{E_J}{3.6\times10^6}.
$$

### 6.4. Inverter conversion efficiency

If input and output power are measured at defined inverter terminals under the same operating condition, conversion efficiency can be estimated as

$$
\eta_{inv}=\frac{P_{out}}{P_{in}}\times100\%,
$$

where $P_{in}$ and $P_{out}$ are measured active powers. The measurement boundary, operating point, and treatment of auxiliary consumption should be stated when reporting this quantity.

### 6.5. ADC scaling and calibration

For an $n$-bit analogue-to-digital converter with reference voltage $V_{ref}$, an ideal code-to-voltage conversion can be represented as

$$
V_{raw}=\frac{D}{2^n-1}V_{ref},
$$

where $D$ is the digital code. A simple two-parameter calibration model is

$$
V_{cal}=aV_{raw}+b,
$$

where $a$ and $b$ are obtained from reference measurements. For a sensor with a voltage-to-physical-quantity transfer function, the corresponding sensor equation must also be applied. The appropriate ADC resolution, reference voltage, sensor transfer function, and calibration coefficients must be taken from the actual implementation rather than assumed from this README.

### 6.6. State-of-charge representation

The v7 script receives a battery charge variable `AB_ZM`, described in the code as a percentage. If the upstream model calculates state of charge, it may be represented as

$$
SoC(t)=\frac{Q_{remaining}(t)}{Q_{nominal}}\times100\%,
$$

where $Q_{remaining}$ and $Q_{nominal}$ use the same charge units. The method used to estimate $Q_{remaining}$ (for example, coulomb counting or a battery model) must be documented separately.

### 6.7. Serial-to-cloud latency

If timestamps are recorded at both the serial acquisition point and the cloud-update point, end-to-end delay can be estimated as

$$
\tau_k=t_{cloud,k}-t_{serial,k}.
$$

The mean latency over $N$ valid observations is

$$
\overline{\tau}=\frac{1}{N}\sum_{k=1}^{N}\tau_k.
$$

Reliable latency measurement requires synchronised or otherwise comparable clocks and clearly defined timestamp locations. The current v7 script should not be assumed to provide validated latency statistics unless timestamp logging is added and tested.

### 6.8. Communication delivery ratio

If transmitted and successfully received messages are counted using message identifiers or sequence numbers, the packet/message delivery ratio can be calculated as

$$
PDR=\frac{N_{received}}{N_{transmitted}}\times100\%.
$$

This metric requires explicit transmit/receive counters and a defined observation period. It is not a performance result supplied by the repository as it currently stands.

## 7. Source-status logic

The v7 script derives five Boolean indicators for the central supply, wind-related source, PV-related source, diesel generator, and battery. These indicators are assigned using voltage-threshold conditions in the Python code. The current implementation uses threshold values around **45–46** in the corresponding voltage comparisons.

The rule-based indicators are intended as demonstration/status logic. Before using them for real energy management, the developer must:

- confirm the voltage variable and engineering unit for every source;
- derive thresholds from the nominal voltage and allowable operating range of the actual source and converter;
- implement hysteresis and time qualification to avoid rapid switching near a threshold;
- define source priority, interlocks, protection conditions, and fail-safe states;
- validate the algorithm in simulation and then under a controlled hardware test.

The current threshold expressions should therefore not be interpreted as a validated dispatch algorithm or as a safety-rated controller.

## 8. Data acquisition and communication workflow

The general workflow supported by the repository is:

```text
1. Open the required Proteus project
              ↓
2. Check circuit parameters and component connections
              ↓
3. Associate the Arduino Mega model with the correct HEX image
              ↓
4. Configure the virtual/physical serial interface
              ↓
5. Run the Proteus simulation
              ↓
6. Start the Python serial application
              ↓
7. Check incoming serial messages and variable mapping
              ↓
8. Establish the configured cloud connection
              ↓
9. Inspect the cloud variables and source-status indicators
              ↓
10. Save logs and document the experimental configuration
```

### 8.1. Serial message handling

The v7 script opens a serial interface using `pyserial`, reads incoming lines, decodes them as UTF-8, and looks for key/value messages separated by ` = `. The key is used to select the corresponding registered cloud variable, while the value is converted to a floating-point number for numeric measurements. Wind direction is additionally mapped from an angle to one of eight compass sectors.

The serial message format generated by the Arduino/Proteus side must therefore be consistent with the keys expected by the Python parser. A change in spelling, spacing, units, or delimiters can prevent a value from being recognised or correctly mapped.

### 8.2. Current v7 communication configuration

| Parameter | Value visible in the v7 script | Notes |
|---|---|---|
| Serial interface | `COM3` | Example/default Windows port; change for the local system |
| Baud rate | `9600` | Must match the transmitting firmware/virtual terminal configuration |
| Serial timeout | `1 s` | Configured in the serial connection call |
| Serial processing | Background thread | The serial-reading function runs in a daemon thread |
| Inter-read delay | `0.5 s` | Delay in the serial-reading loop; not a guaranteed sampling period |
| Cloud client | `ArduinoCloudClient` | Arduino IoT Cloud integration in the v7 script |

## 9. Installation and execution

### 9.1. Clone the repository

```bash
git clone https://github.com/aaotemirov/Energiya_monitoringi_imitatsiyasi.git
cd Energiya_monitoringi_imitatsiyasi
```

### 9.2. Software requirements

- Windows or another operating system supported by the installed Proteus and Python environments;
- Proteus Design Suite capable of opening the supplied `.pdsprj` files;
- Arduino Mega device model/library available in the Proteus installation;
- Python 3;
- a serial interface or virtual COM-port pair configured for the simulation;
- access to an Arduino IoT Cloud device configured with the variables used by the Python application, when running the cloud-enabled v7 script.

The repository does not define exact software versions in this README. For a reproducible study, record the Proteus version, Python version, operating system, Arduino library versions, and the exact repository commit or Git tag used in each experiment.

### 9.3. Install Python dependencies

Create and activate a virtual environment, then install the required packages:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install pyserial arduino-iot-cloud
```

If the installed Arduino IoT Cloud library uses a different package distribution name in your Python environment, follow the package's official installation instructions. A `requirements.txt` file should be added to the repository once the tested dependency versions have been fixed.

### 9.4. Configure the serial port

Before starting the Python application, confirm the COM-port number assigned to the virtual serial interface or physical device. The sender and receiver must be connected as a valid serial pair, and both ends must use the same baud rate and compatible message format.

The current script uses `COM3` and `9600` baud as editable defaults. Do not assume that `COM3` will be available on another computer.

### 9.5. Configure cloud credentials securely

**Never commit device secrets, API keys, passwords, or access tokens to GitHub.** The previously published version of `Serial_sent_v7.py` contains hard-coded cloud credentials. Those credentials should be revoked/rotated immediately, and the source code and repository history should be reviewed before further public distribution.

For future versions, read credentials from environment variables rather than hard-coding them. For example, the Python configuration can be written as:

```python
import os

DEVICE_ID = os.environ["ARDUINO_CLOUD_DEVICE_ID"]
SECRET_KEY = os.environ["ARDUINO_CLOUD_SECRET_KEY"]
```

Set the variables in Windows PowerShell for the current terminal session:

```powershell
$env:ARDUINO_CLOUD_DEVICE_ID = "YOUR_DEVICE_ID"
$env:ARDUINO_CLOUD_SECRET_KEY = "YOUR_ROTATED_SECRET"
```

Use your own newly generated credentials. Do not place real credentials in README examples, screenshots, issue reports, or commit messages. If credentials were committed previously, deleting them from the latest file does not invalidate the exposed credential and does not remove it from the Git history; rotate/revoke first, then clean the history if appropriate.

### 9.6. Run the simulation and Python application

1. Open the selected `.pdsprj` file in Proteus.
2. Check the schematic and component properties.
3. Set the Arduino Mega program file to the matching HEX image, where required.
4. Configure the serial interface and run the simulation.
5. Open a terminal in the repository directory.
6. Activate the Python environment and run:

```bash
python Serial_sent_v7.py
```

7. Verify the serial messages in the console.
8. Verify that the intended cloud variables are updated.
9. Stop the application with `Ctrl+C` and confirm that the serial port and cloud client are closed cleanly.

The exact run order may depend on the virtual COM-port software and the Proteus terminal configuration used on the host computer.

## 10. Experimental protocol and reproducibility

For every reported experiment, record the following information:

| Item | Information to record |
|---|---|
| Repository version | Commit hash or Git tag |
| Simulation environment | Proteus version and project filename |
| Embedded interface | Arduino Mega model, firmware HEX filename, clock and relevant pin configuration |
| Host environment | Operating system and Python version |
| Serial configuration | COM port, baud rate, timeout, and message format |
| Cloud configuration | Service used, variable names, and connection status; never publish secrets |
| Electrical setup | Circuit topology, component values, nominal voltage/current, and load conditions |
| Measurement setup | Sensor model, range, calibration method, sampling method, and units |
| Test conditions | Initial state, operating point, test duration, and scenario description |
| Results | Raw data, processed data, plots, and calculation scripts |

A recommended experimental sequence is:

1. **Baseline verification:** run each Proteus module independently and confirm that its key electrical nodes behave as expected.
2. **Interface verification:** test the Arduino/serial data path with known test values.
3. **Parser verification:** confirm that every serial key maps to the intended Python/cloud variable and that malformed lines are handled safely.
4. **Cloud verification:** confirm connectivity and updates for each registered variable.
5. **Integrated test:** run the selected electrical modules together and record the operating conditions.
6. **Repeatability test:** repeat each scenario using the same configuration and compare the recorded measurements.
7. **Reporting:** publish the exact configuration, raw data, processing method, and uncertainty or limitations alongside any scientific results.

## 11. Suggested performance indicators

The following indicators can be evaluated when the corresponding raw measurements and timestamps are available:

| Indicator | Definition | Required data |
|---|---|---|
| DC power | $P_{DC}=U_{DC}I_{DC}$ | DC voltage and current |
| AC active power | $P_{AC}=\frac{1}{N}\sum u[k]i[k]$ | Synchronous AC voltage/current samples |
| Energy | Numerical integration of power over time | Power samples and timestamps |
| Inverter efficiency | $\eta_{inv}=P_{out}/P_{in}\times100\%$ | Input/output active power |
| Mean communication latency | $\overline{\tau}=\frac{1}{N}\sum\tau_k$ | Paired timestamps |
| Message delivery ratio | $PDR=N_{received}/N_{transmitted}\times100\%$ | Message counters or sequence numbers |
| Measurement error | $e=x_{meas}-x_{ref}$ | Measured and reference values |
| Relative error | $\delta=|x_{meas}-x_{ref}|/|x_{ref}|\times100\%$ | Measured and non-zero reference values |

These are proposed evaluation metrics, not pre-reported experimental outcomes. Numerical performance claims should be added only after the test procedure, dataset, reference method, and uncertainty have been documented.

## 12. Repository structure

The structure below follows the directory and file names currently documented for this repository. Some backup directories may contain additional files.

```text
Energiya_monitoringi_imitatsiyasi/
│
├── 1. Uzatish/
│   ├── Azizbek_Uzatish.pdsprj
│   ├── Simulyatsiya_1.1(Azizbek).pdsprj
│   ├── Azizbek_Uzatish.PDF
│   └── Project Backups/
│
├── 2. Qabul/
│   ├── Qabul_V2.pdsprj
│   ├── Qabul_V2.PDF
│   ├── ARDUINO_MEGA_1.HEX
│   └── Project Backups/
│
├── Invertor/
│   ├── Invertor.pdsprj
│   └── Project Backups/
│
├── MQQT v2/
│   ├── mqqt_v2.pdsprj
│   ├── Python to serial/
│   │   ├── Serial sent.py
│   │   ├── Serial_sent_v2.py
│   │   ├── Serial_sent_v3.py
│   │   ├── Serial_sent_v4.py
│   │   ├── Serial_sent_v5.py
│   │   ├── Serial_sent_v6.py
│   │   └── Serial_sent_v7.py
│   └── Project Backups/
│
├── Serial_sent_v7.py
├── rasm/
│   └── Simulation images
│
└── README.md
```

## 13. Current status and limitations

The repository represents a research and simulation prototype. The following limitations should be considered when interpreting or reusing it:

- the exact Proteus, Python, and library versions are not yet fixed in a dependency manifest;
- the serial port and baud rate in the v7 script are configuration defaults and may need adaptation;
- the v7 script demonstrates Arduino IoT Cloud integration; it should not be described as a direct MQTT implementation without verifying a broker connection in the relevant code;
- the source-status thresholds are hard-coded demonstration rules and are not a validated protection or energy-management strategy;
- calibration coefficients, uncertainty budgets, and traceability to reference instruments are not specified in the README;
- no numerical claims for accuracy, latency, packet delivery, inverter efficiency, or long-term reliability are made here;
- simulation results should be distinguished from physical laboratory measurements in any paper or report.

## 14. Citation

The archived software release is identified by the Digital Object Identifier (DOI) below. Cite the Zenodo record when referring to the archived version, and use the GitHub repository URL when referring to the actively maintained source code.

- **DOI:** [10.5281/zenodo.24866193](https://doi.org/10.5281/zenodo.24866193)
- **Zenodo record:** https://zenodo.org/records/24866193
- **Source-code repository:** https://github.com/aaotemirov/Energiya_monitoringi_imitatsiyasi
- **Archived version:** `1.0.0`

### APA-style citation

Temirov, A. (2026). *Energy Monitoring System: Simulation, Data Acquisition, and Cloud-Based Monitoring* (Version 1.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.24866193

### BibTeX

```bibtex
@software{temirov2026energy_monitoring,
  author    = {Temirov, Azizbek},
  title     = {{Energy Monitoring System: Simulation, Data Acquisition, and Cloud-Based Monitoring}},
  year      = {2026},
  publisher = {Zenodo},
  version   = {1.0.0},
  doi       = {10.5281/zenodo.24866193},
  url       = {https://doi.org/10.5281/zenodo.24866193},
  note      = {Source code is maintained in the associated GitHub repository}
}
```

### DOI badge

```markdown
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24866193.svg)](https://doi.org/10.5281/zenodo.24866193)
```

For reproducibility, cite the specific archived version used in the study. A later Zenodo release may receive a separate version-specific DOI; retain the DOI of the exact version used rather than silently replacing it with a newer release DOI.

## 15. Versioning

Use Git tags to identify the exact software and simulation configuration used in an experiment:

```bash
git tag v1.0.0
git push origin v1.0.0
```

An example versioning convention is:

- `v1.0.0` – initial documented research release;
- `v1.1.0` – verified communication-layer update;
- `v1.2.0` – serial parser and data-mapping update;
- `v2.0.0` – major system architecture or model revision.

Only create a release tag after the files, dependencies, configuration, and documentation for that version have been checked.

## 16. Author

**Azizbek Temirov**

Research and development interests represented by this repository include electrical-energy systems, circuit simulation, embedded systems, serial communication, and energy monitoring.

## 17. License

No open-source license is currently specified in this README. Unless a license file is added to the repository, users should not assume that the code or project files are distributed under MIT, Apache-2.0, or another open-source license. Select and add a license only after confirming the ownership and redistribution permissions for all included files, libraries, schematics, and third-party assets.

---

**Project status:** Research prototype / simulation and software-integration stage.

**Repository:** <https://github.com/aaotemirov/Energiya_monitoringi_imitatsiyasi>
