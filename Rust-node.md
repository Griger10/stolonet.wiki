# Rust node overview

The Stolonet hardware node runs Rust firmware on an ESP32. It collects sensor readings and publishes telemetry to the platform over MQTT. The firmware lives in the separate [stolonet-node repository](https://github.com/Griger10/stolonet-node).

This overview follows the hardware description in the [platform README](https://github.com/Griger10/stolonet#readme). For board-specific wiring, configuration, build, and flashing instructions, consult the firmware repository for the revision you use.

## Hardware and software

| Part | Role |
| --- | --- |
| ESP32 | Runs the firmware and communicates with the MQTT broker |
| BME280 | Supplies the air temperature measurement |
| Soil moisture probe | Supplies an analog measurement read through the ADC |
| Rust with `esp-idf-svc` and `embassy` | Firmware stack described by the platform README |

The platform telemetry contract currently recognizes `soil_moisture` and `air_temperature`. Other sensor measurements require corresponding changes to the shared contract and backend.

## Measurement flow

1. Read the temperature sensor and soil moisture probe.
2. Convert the measurements into values with explicit units.
3. Assemble a telemetry envelope with the node identity and measurement timestamp.
4. Serialize the envelope as JSON.
5. Publish it to `stolonet/telemetry/<node_id>` on the MQTT broker.

Keep the payload's `node_id` consistent with the topic suffix and use a distinct identity for each physical node. The backend uses the payload identity when storing telemetry.

Use a timestamp with an explicit timezone, preferably UTC. The example in the [MQTT integration page](wiki_mqtt_integration.md) uses the `Z` suffix for UTC.

## Measurement conventions

The JSON schema requires numeric values and a unit string. It does not define physical ranges or enforce a particular unit for each metric.

Choose consistent conventions across devices: for example, Celsius for air temperature and a calibrated percentage for soil moisture. A raw ADC reading needs a defined conversion before it can be interpreted as a moisture percentage. Document the calibration used by your firmware.

## Responsibilities across the system

The node measures and publishes telemetry. Mosquitto routes messages to subscribers. The backend validates and stores readings, while the dashboard retrieves them through the HTTP API.

The device connects to the MQTT listener, not the nginx HTTP endpoint. When the ESP32 runs outside Docker, configure a broker address reachable from its network; the Compose service name `broker` is intended for containers on the Compose network.

## Before connecting a device

- Follow the firmware repository's instructions for the board, pins, and sensor connections.
- Configure the device's network connection and reachable MQTT broker address.
- Choose a unique node identity and consistent measurement units.
- Verify a sample message against the shared telemetry contract.
- Confirm that readings appear through the backend API.

Continue with [MQTT integration](wiki_mqtt_integration.md), or return to the [Wiki homepage](wiki_page.md).
