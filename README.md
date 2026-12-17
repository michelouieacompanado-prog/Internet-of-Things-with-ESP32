<div align="center">

# Internet of Things with ESP32 — Chapter 9 (BLE Mesh Smart Home)

![PlatformIO](https://img.shields.io/badge/PlatformIO-ESP--IDF%205.3.1-orange?logo=platformio)
![Hardware](https://img.shields.io/badge/ESP32-DevKit%20V4-blue?logo=espressif)
![Unit Tests](https://img.shields.io/badge/Unit%20Tests-9%2F9%20Passed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

</div>

**Authors:**  
Shyane Novelle R. Canayan  
Miche Louie B. Acompañado  
Emmery Mendoza  

**Program:** BS Computer Applications — Mindanao State University – Iligan Institute of Technology (MSU-IIT)  
**Course:** BCA152 – Microcontrollers  
**Instructor:** Asst. Prof. Paul Rodolf P. Castor, M.Sc.

---

A decentralized **Bluetooth Low Energy (BLE) Mesh** smart home lighting control system built with **ESP-IDF v5.3.1** and **PlatformIO** across three **AZ-Delivery ESP32 DevKit V4** nodes: **Light Sensor**, **Switch/Relay**, and **Wi-Fi HTTP Gateway**.

- **Detailed Laboratory Report:** [LAB_REPORT.md](LAB_REPORT.md)
- **Hardware Wiring:** [docs/hardware.md](docs/hardware.md)
- **System Design:** [docs/design.md](docs/design.md)

---

## Key Features

- **Autonomous Edge Control (No Wi-Fi Required):** The Light Sensor and Switch nodes communicate directly over 2.4 GHz BLE Mesh (`0xC000`), allowing automatic lighting control even without internet or router access.
- **Local Wi-Fi Web Gateway:** The Gateway node hosts an embedded HTTP server on port `80` with mobile-friendly `GET /on` and `GET /off` controls, bridging any smartphone browser on the local hotspot to the BLE Mesh.
- **Active-LOW Relay Protection:** `GPIO4` initializes `HIGH` at boot so the 5V relay remains safely `OFF` during power-up and resets.
- **Host-Based Verification:** Core application logic is unit-tested on the `native` PlatformIO environment using **Unity** and statically analyzed with **cppcheck** (0 High, 0 Medium defects).

---

## System Architecture

```text
                        +----------------------+
                        |   Browser / Client   |
                        +----------+-----------+
                                   | HTTP (GET /on, /off)
                                   v
                        +----------------------+
                        |     Gateway Node     |
                        |  (Gen OnOff Client)  |
                        +----------+-----------+
                                   |
                       BLE Mesh    | Generic OnOff Set
                                   v
+--------------------+  Publish  +--------------------+
| Light Sensor Node  |  Status   |    Switch Node     |
| (Gen OnOff Server) +---------->| (Gen OnOff Server  |
|   LDR (GPIO21)     |  (0xC000) |  & OnOff Client)   |
+--------------------+           +---------+----------+
                                           |
                                           v
                                      Relay Module
                                        (GPIO4)
```

### How It Works
1. **Sensor-to-Relay (Autonomous):** `LightSensorNode` polls `GPIO21` every `1000 ms`. When covered (`DO=1`, Dark), it publishes `ON` to group `0xC000`. `SwitchNode` receives the publication via its subscribed `Generic OnOff Client` and drives `GPIO4` `LOW` to energize the relay.
2. **Web-to-Relay (Gateway):** A user on the local Wi-Fi network opens `http://<Gateway-IP>` and taps **ON** or **OFF**. `GatewayNode` broadcasts `ESP_BLE_MESH_MODEL_OP_GEN_ONOFF_SET_UNACK` to the mesh, which `SwitchNode` handles on its `Generic OnOff Server`.

---

## Hardware Circuit & Pinout

![Hardware Circuit Setup](docs/circuit.jpg)

| Node | Component | ESP32 Pin | Notes |
| :--- | :--- | :--- | :--- |
| **Light Sensor** | LDR Module `DO` | `GPIO21` | Digital input with internal pull-up (`DO=1` Dark, `DO=0` Bright) |
| **Switch** | 5V Relay `IN` | `GPIO4` | Active-LOW (`0` = Relay ON, `1` = Relay OFF) |
| **All Nodes** | Attention LED | `GPIO19` | Visual indicator during BLE Mesh provisioning |

---

## Repository Structure

```text
Internet-of-Things-with-ESP32/
├── README.md                       # System documentation and operational guide
├── LAB_REPORT.md                   # Detailed laboratory report
├── LICENSE                         # MIT License
├── .gitignore                      # Git ignore rules for build artifacts
├── platformio.ini                  # Environments: light_sensor, switch, gateway, native
├── CMakeLists.txt                  # ESP-IDF root project definition
├── sdkconfig.defaults              # Default ESP-IDF configuration
├── partitions.csv                  # 4MB flash partition table
├── docs/
│   ├── circuit.jpg                 # Physical breadboard circuit setup
│   ├── hardware.md                 # Pin tables and hardware wiring
│   └── design.md                   # BLE Mesh topology and FreeRTOS design
├── include/                        # Header files (mirrors src/)
│   ├── common/                     # Shared BLE Mesh & LED attention headers
│   ├── gateway/                    # Gateway Wi-Fi, HTTP, and BLE headers
│   ├── light_sensor/               # LDR sensor and threshold headers
│   └── switch/                     # Relay hardware and state headers
├── src/                            # Implementations (mirrors include/)
│   ├── CMakeLists.txt              # Selects sources based on PIOENV
│   ├── common/                     # Shared BLE Mesh & LED attention sources
│   ├── gateway/                    # Gateway implementation
│   ├── light_sensor/               # Light sensor implementation
│   └── switch/                     # Switch/relay implementation
├── test/                           # Unity native unit tests
│   ├── test_gateway/               # Gateway command unit tests
│   ├── test_light_sensor/          # Light threshold unit tests
│   └── test_switch/                # Switch state unit tests
└── reports/                        # Static analysis (cppcheck) reports
```

---

## Prerequisites

* [PlatformIO Core or VS Code PlatformIO IDE](https://platformio.org/)
* ESP-IDF framework (v5.3.1)
* ESP32 Development Boards (x3, AZ-Delivery DevKit V4)
* 3-Pin LDR Photosensitive Module & 5V Relay Module
* [nRF Mesh Mobile App](https://www.nordicsemi.com/Products/Development-tools/nRF-Mesh) for iOS / Android

---

## Getting Started

### 1. Build & Flash Each Node
```bash
# Light Sensor Node
pio run -e light_sensor -t upload

# Switch / Relay Node
pio run -e switch -t upload

# Gateway Node (set Wi-Fi hotspot credentials first)
export WIFI_SSID="your_wifi_ssid"
export WIFI_PASS="your_wifi_password"
pio run -e gateway -t upload
```

### 2. nRF Mesh App Configuration
Provision all three nodes in **nRF Mesh** and bind **Application Key 1** to each model:

| Node Name | Element | Model Name | AppKey | Publish | Subscribe |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `LightSensorNode` | Element 1 | Generic OnOff Server | AppKey 1 | `0xC000` | — |
| `SwitchNode` | Element 1 | Generic OnOff Server | AppKey 1 | — | `0xC000` |
| `SwitchNode` | Element 1 | Generic OnOff Client | AppKey 1 | — | `0xC000` |
| `GatewayNode` | Element 1 | Generic OnOff Client | AppKey 1 | — | — |

### 3. Serial Monitor (CMD / PowerShell)
Always include `--dtr 0 --rts 0` so the serial terminal does not hold the ESP32 in reset:
```cmd
pio device monitor --port COM3 --baud 115200 --dtr 0 --rts 0
```

---

## Troubleshooting

- **Relay does not respond after re-flashing:** Flashing erases NVS mesh credentials. Re-provision the flashed node(s) in the **nRF Mesh** app.
- **LDR sensor stays `BRIGHT` when covered:** Adjust the blue potentiometer on the LDR module clockwise until covering it switches `DO` to `DARK`.
- **ESP32 freezes when opening PuTTY:** Set **Flow control** to `None` in PuTTY, or use `pio device monitor ... --dtr 0 --rts 0`.

---

## Testing

The application logic for each node is verified with the PlatformIO **Unity** test framework on the `native` environment, which builds and runs the tests on the host machine. Static analysis is performed with **cppcheck**, which PlatformIO installs automatically. Neither check requires ESP32 hardware.

### Running the Tests

Run the following commands from the project root:

```bash
pio test -e native     # Run all Unity unit tests
pio check -e native    # Run cppcheck static analysis
```

### Results Summary

| Node | Unit Tests | Static Analysis (cppcheck) |
|------|:----------:|:--------------------------:|
| Gateway (`test_gateway`) | Passed (2/2) | Passed (6 low) |
| Light Sensor (`test_light_sensor`) | Passed (4/4) | Passed (5 low) |
| Switch (`test_switch`) | Passed (3/3) | Passed (5 low) |

No HIGH or MEDIUM severity findings were reported.

**Overall unit test**

<img width="312" height="173" alt="unit-test-overall" src="https://github.com/user-attachments/assets/ad19f0a1-9e46-4927-ad51-b9dee1c5716f" />


### Unit Test Details

#### Switch Node

Test file: `test/test_switch/test_switch_state.cpp`

| Test Case | Description | Result |
|-----------|-------------|:------:|
| `test_switch_off` | Verifies that the switch state can be set to OFF | Passed |
| `test_switch_on` | Verifies that the switch state can be set to ON | Passed |
| `test_switch_can_turn_off_after_on` | Verifies that the switch returns to OFF after being turned ON | Passed |

**Switch unit test**

<img width="709" height="380" alt="unit-test-switch" src="https://github.com/user-attachments/assets/f7c32f67-a98c-42b4-a1df-f4da643bbaa0" />


**Summary:** 3 test cases, 3 succeeded, completed in 3.37 s.

#### Gateway Node

Test file: `test/test_gateway/test_switch_command.cpp`

| Test Case | Description | Result |
|-----------|-------------|:------:|
| `test_switch_on_returns_one` | Verifies that an ON command returns `1` | Passed |
| `test_switch_off_returns_zero` | Verifies that an OFF command returns `0` | Passed |

**Gateway unit test**

<img width="675" height="368" alt="unit-test-gateway" src="https://github.com/user-attachments/assets/0d6b846a-8d09-4954-88f8-393a08c022b7" />


**Summary:** 2 test cases, 2 succeeded, completed in 4.21 s.

### Static Analysis

Tool: cppcheck (v1.21100.230717), executed through `pio check`.

| Node | HIGH | MEDIUM | LOW | Status |
|------|:----:|:------:|:---:|:------:|
| Gateway | 0 | 0 | 6 | Passed |
| Light Sensor | 0 | 0 | 5 | Passed |
| Switch | 0 | 0 | 5 | Passed |

**Light sensor cppcheck**

<img width="676" height="344" alt="static-analysis-light-sensor" src="https://github.com/user-attachments/assets/5703e87a-aa05-4f87-b590-38e1516043f8" />


**Switch cppcheck**

<img width="312" height="173" alt="unit-test-overall" src="https://github.com/user-attachments/assets/40ce77b0-517e-4c35-8457-ecdac7183fbb" />


All LOW findings are of type `unusedFunction` (style). The complete list is shown below.

<details>
<summary>View LOW-severity findings</summary>

| Node | File | Line | Function |
|------|------|-----:|----------|
| Gateway | `src/app_ble.c` | 101 | `appble_set_switch` |
| Gateway | `src/app_ble.c` | 125 | `init_ble` |
| Gateway | `src/app_ip.c` | 54 | `appip_connect_wifi` |
| Gateway | `src/app_web.c` | 48 | `appweb_init` |
| Gateway | `src/app_web.c` | 53 | `appweb_start_server` |
| Gateway | `src/main.c` | 32 | `app_main` |
| Light Sensor | `src/app_ble.c` | 132 | `appble_update_state` |
| Light Sensor | `src/app_ble.c` | 145 | `init_ble` |
| Light Sensor | `src/app_sensor.c` | 73 | `init_hw` |
| Light Sensor | `src/app_sensor.c` | 98 | `is_light_low` |
| Light Sensor | `src/main.c` | 20 | `app_main` |
| Switch | `src/app_ble.c` | 174 | `init_ble` |
| Switch | `src/app_sw.c` | 8 | `init_hw` |
| Switch | `src/app_sw.c` | 23 | `switch_set` |
| Switch | `src/app_sw.c` | 30 | `switch_get` |
| Switch | `src/main.c` | 20 | `app_main` |

</details>

**Note:** The flagged functions are module API functions, functions passed between modules as callbacks, or the `app_main` entry point. cppcheck does not resolve these call sites across source files in this configuration, so they are reported as unused. These are style-level notices and do not indicate functional defects.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
