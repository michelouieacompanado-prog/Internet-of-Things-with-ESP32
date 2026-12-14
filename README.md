# ESP32 BLE Mesh Smart Home

A decentralized **Bluetooth Low Energy (BLE) Mesh** smart home lighting control system built with **ESP-IDF v5.3.1** and **PlatformIO** on three **AZ-Delivery ESP32 DevKit V4** boards.

📄 **Detailed Laboratory Report:** [LAB_REPORT.md](LAB_REPORT.md)

---

## 1. System Overview

| Node | Environment | Hardware | Role |
| :--- | :--- | :--- | :--- |
| **Light Sensor** | `light_sensor` | 3-pin LDR Module (`GPIO21`) | Polls ambient light and publishes ON/OFF status to group `0xC000`. |
| **Switch / Relay** | `switch` | 5V Active-LOW Relay (`GPIO4`) | Subscribes to `0xC000` and actuates the physical relay. |
| **Gateway** | `gateway` | Wi-Fi Station + HTTP Server | Hosts a mobile web UI (`/on`, `/off`) and bridges HTTP requests to BLE Mesh. |

---

## 2. Project Structure

```text
Internet-of-Things-with-ESP32/
├── README.md                       # System documentation and operational guide
├── LAB_REPORT.md                   # Detailed laboratory report
├── .gitignore                      # Git ignore rules for build artifacts
├── platformio.ini                  # Environments: light_sensor, switch, gateway, native
├── CMakeLists.txt                  # ESP-IDF root project definition
├── sdkconfig.defaults              # Default ESP-IDF configuration
├── partitions.csv                  # 4MB flash partition table
├── docs/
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

## 3. Building & Flashing

Run PlatformIO from the repository root, specifying the target environment (`light_sensor`, `switch`, or `gateway`):

```powershell
# Light Sensor Node
pio run -e light_sensor -t upload

# Switch / Relay Node
pio run -e switch -t upload

# Gateway Node (set Wi-Fi hotspot credentials first)
$env:WIFI_SSID = "SpanishLatte"
$env:WIFI_PASS = "rirn6917"
pio run -e gateway -t upload
```

### Serial Monitor (CMD / PowerShell)

Use `--dtr 0 --rts 0` so the serial terminal does not hold the ESP32 in reset:

```cmd
pio device monitor --port COM3 --baud 115200 --dtr 0 --rts 0
```

---

## 4. Unit Testing & Static Analysis

All unit tests and static analysis run on the host machine (`native` environment) without requiring ESP32 hardware:

```bash
pio test -e native     # Run all Unity unit tests
pio check -e native    # Run cppcheck static analysis
```

| Suite | Result |
| :--- | :--- |
| `test_light_sensor` | 4/4 Passed |
| `test_switch` | 3/3 Passed |
| `test_gateway` | 2/2 Passed |
| `cppcheck` Static Analysis | Passed (0 High, 0 Medium) |
