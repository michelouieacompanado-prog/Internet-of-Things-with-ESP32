# System Design & Concurrency

## BLE Mesh Topology
- **Group Address:** `0xC000`
- **Light Sensor Node:** Publishes `Generic OnOff Status` to `0xC000` on state change.
- **Switch Node:** Subscribes to `0xC000` on both `Generic OnOff Server` and `Generic OnOff Client`.
- **Gateway Node:** Bridges HTTP `GET /on` and `GET /off` requests to `ESP_BLE_MESH_MODEL_OP_GEN_ONOFF_SET_UNACK`.

## FreeRTOS Tasks
- `ldr_sensor_task` (4096 bytes stack, priority 5): Polls `GPIO21` every `1000 ms` and invokes `appble_update_state()` on transitions.
- `httpd` task (ESP-IDF HTTP Server): Handles `/` , `/on`, and `/off` requests on port `80`.
