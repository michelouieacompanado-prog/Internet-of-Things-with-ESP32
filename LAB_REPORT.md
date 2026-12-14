# Laboratory Report: ESP32 BLE Mesh Smart Home System

**Course:** Internet of Things (IoT)  
**Platform:** ESP32 DevKit V4 (ESP-IDF v5.3.1 / PlatformIO)  
**Branch:** `main` (merged from `feature/ldr-sensor`)  

---

## 1. Objective

Design, implement, and verify a decentralized **Bluetooth Low Energy (BLE) Mesh** smart home lighting control system using three ESP32 nodes:
1. **Light Sensor Node** — Detects ambient light levels using a 3-pin LM393-based LDR module and publishes state changes to a BLE Mesh group address (`0xC000`).
2. **Switch / Relay Node** — Subscribes to group `0xC000` and actuates a 5V active-LOW relay module.
3. **Gateway Node** — Bridges a local Wi-Fi HTTP web server to the BLE Mesh network, allowing smartphone browsers to control the relay without internet access.

---

## 2. System Architecture

The system operates on two complementary layers:
- **Edge Mesh Layer (BLE Mesh):** Peer-to-peer managed-flood mesh network. The Light Sensor and Switch nodes communicate directly over 2.4 GHz BLE Mesh packets without requiring Wi-Fi, a router, or internet connectivity.
- **Local Web Gateway Layer (Wi-Fi + HTTP):** The Gateway node connects to a local Wi-Fi hotspot (`SpanishLatte`) and hosts an embedded HTTP server on port `80`. HTTP `GET /on` and `GET /off` requests are translated into `ESP_BLE_MESH_MODEL_OP_GEN_ONOFF_SET_UNACK` mesh commands.

### Node Summary

| Node | Hardware Pinout | BLE Mesh Model | Role |
| :--- | :--- | :--- | :--- |
| **Light Sensor** | LDR `DO` $\rightarrow$ `GPIO21`<br/>Attention LED $\rightarrow$ `GPIO19` | Generic OnOff Server | Polls `GPIO21` every 1s; publishes `ON` (dark, `DO=1`) or `OFF` (bright, `DO=0`) to `0xC000`. |
| **Switch / Relay** | Relay `IN` $\rightarrow$ `GPIO4` (Active-LOW)<br/>Attention LED $\rightarrow$ `GPIO19` | Generic OnOff Server & Client | Subscribed to `0xC000`; drives `GPIO4` LOW (`0`) for ON and HIGH (`1`) for OFF. |
| **Gateway** | Wi-Fi Station + HTTP Server<br/>Attention LED $\rightarrow$ `GPIO19` | Generic OnOff Client | Serves mobile-friendly `/on` and `/off` buttons; broadcasts OnOff Set (unack) to mesh. |

---

## 3. Hardware & Wiring

- **Microcontrollers:** 3× AZ-Delivery ESP32 DevKit V4 (ESP32-D0WD-V3, 4MB Flash, 520KB RAM).
- **Light Sensor:** 3-pin LDR Photosensitive Module (LM393 comparator) wired to `3.3V`, `GND`, and `GPIO21` (with internal pull-up enabled).
- **Actuator:** 5V Single-Channel Relay Module (Active-LOW) wired to `5V`/`VIN`, `GND`, and `GPIO4`.

---

## 4. BLE Mesh Provisioning & Configuration

Using the **nRF Mesh** mobile application, all three nodes are provisioned into the same mesh network and bound to **Application Key 1**:

| Node | Element | Model | AppKey | Publish | Subscribe |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `LightSensorNode` | Element 1 | Generic OnOff Server | AppKey 1 | `0xC000` | — |
| `SwitchNode` | Element 1 | Generic OnOff Server | AppKey 1 | — | `0xC000` |
| `SwitchNode` | Element 1 | Generic OnOff Client | AppKey 1 | — | `0xC000` |
| `GatewayNode` | Element 1 | Generic OnOff Client | AppKey 1 | — | — |

---

## 5. Key Engineering Fixes & Troubleshooting

During development and hardware integration, four critical issues were identified and resolved:

1. **Active-LOW Relay Polarity (`switch/app_sw.c`):** The relay module energizes when `IN` is pulled LOW (`0V`). Initialized `GPIO4` to `1` (OFF) at boot and inverted `switch_set()` (`state ? 0 : 1`) so `ON` energizes the relay and `OFF` de-energizes it.
2. **BLE Mesh Publish Event Handling (`switch/app_ble.c`):** In ESP-IDF BLE Mesh, `ESP_BLE_MESH_GENERIC_CLIENT_PUBLISH_EVT` delivers unsolicited status publications with `param->params == NULL`. Separated `PUBLISH_EVT` from `GET_STATE_EVT`/`SET_STATE_EVT` so incoming sensor publications reliably trigger `s_cbs.sw_set(onoff)`.
3. **LDR Sensor Polarity & Task Stack (`light_sensor/app_sensor.c`):** Calibrated `is_dark = (level == 1)` for the module's comparator output, increased `ldr_sensor_task` stack from `2048` to `4096` bytes to prevent stack overflow during BLE Mesh callbacks, and added 1-second periodic logging.
4. **HTTP Header Size Limit on Mobile Browsers (`gateway/app_web.c`):** Mobile browsers send >512 bytes of headers on `POST` requests, exceeding ESP-IDF's default `CONFIG_HTTPD_MAX_REQ_HDR_LEN=512`. Replaced the `POST` form with lightweight `GET /on` and `GET /off` links, eliminating `431 Request Header Fields Too Large` errors.

---

## 6. Verification: Unit Testing & Static Analysis

All application logic is verified on the host machine using PlatformIO's `native` environment (Unity test framework) and `cppcheck` static analysis:

| Node | Unit Tests (`pio test -e native`) | Static Analysis (`pio check -e native`) |
| :--- | :--- | :--- |
| **Light Sensor** | 4/4 Passed (`test_light_threshold.cpp`) | Passed — 0 High, 0 Medium, 5 Low (`unusedFunction`) |
| **Switch** | 3/3 Passed (`test_switch_state.cpp`) | Passed — 0 High, 0 Medium, 5 Low (`unusedFunction`) |
| **Gateway** | 2/2 Passed (`test_switch_command.cpp`) | Passed — 0 High, 0 Medium, 6 Low (`unusedFunction`) |

*Note: All `LOW` severity `unusedFunction` notices are expected style findings for `app_main` and callback functions invoked across translation units.*

---

## 7. Conclusion

The three-node BLE Mesh smart home system was successfully built, flashed, provisioned, and verified. Both autonomous edge control (LDR sensor $\rightarrow$ relay) and local web control (smartphone browser $\rightarrow$ Gateway $\rightarrow$ relay) operate reliably, with clean host-side unit test coverage and zero high/medium static analysis defects.
