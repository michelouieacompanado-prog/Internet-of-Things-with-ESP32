# Hardware Specification & Wiring

## Components
- **3× AZ-Delivery ESP32 DevKit V4** (ESP32-D0WD-V3, 4MB Flash)
- **1× 3-Pin LDR Photosensitive Module** (LM393 comparator)
- **1× 5V Single-Channel Relay Module** (Active-LOW)

## Pinout

| Node | Signal | ESP32 Pin | Notes |
| :--- | :--- | :--- | :--- |
| **Light Sensor** | LDR `DO` | `GPIO21` | Digital input with internal pull-up (`DO=1` Dark, `DO=0` Bright) |
| **Light Sensor** | Attention LED | `GPIO19` | Mesh provisioning attention indicator |
| **Switch** | Relay `IN` | `GPIO4` | Active-LOW (`0` = Relay ON, `1` = Relay OFF) |
| **Switch** | Attention LED | `GPIO19` | Mesh provisioning attention indicator |
| **Gateway** | Attention LED | `GPIO19` | Mesh provisioning attention indicator |
