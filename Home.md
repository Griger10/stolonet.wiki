# Welcome to the Stolonet Wiki

Stolonet is an IoT platform for monitoring soil moisture and air temperature. It connects ESP32 sensor nodes, an MQTT broker, a backend API, and a web dashboard to collect and explore live and historical readings.

No hardware yet? The Python simulator publishes sample telemetry through the same pipeline as real devices.

## Getting started

Start with the [project README](https://github.com/Griger10/stolonet#readme) for setup instructions, environment configuration, and available API endpoints.

You will need Docker and Docker Compose to run the stack locally. Use an ESP32 node or enable the simulator to provide telemetry.

## Wiki pages

- [Rust node overview](wiki_rust_node.md) — the ESP32 firmware, sensors, and responsibilities of the device.
- [MQTT integration](wiki_mqtt_integration.md) — the telemetry contract, backend ingestion, and an integration check.

## How it works

1. **Collect** — ESP32 nodes measure soil moisture and air temperature.
2. **Publish** — devices send readings over MQTT.
3. **Store** — the FastAPI backend validates telemetry and saves it in PostgreSQL.
4. **Explore** — the React dashboard displays current readings and historical data.

Each node publishes to `stolonet/telemetry/<node_id>`. Messages follow the shared [telemetry schema](https://github.com/Griger10/stolonet/blob/HEAD/contracts/telemetry.schema.json).

## Project components

| Component | Purpose |
| --- | --- |
| Backend | REST API, telemetry ingestion, and data storage |
| Frontend | Dashboard for live and historical readings |
| ESP32 firmware | Sensor measurements and MQTT publishing |
| Simulator | Sample telemetry for development and testing |
| Infrastructure | Docker Compose, nginx, Mosquitto, and PostgreSQL |

The backend uses Python and FastAPI; the frontend uses React and TypeScript. ESP32 firmware is maintained in the separate [stolonet-node repository](https://github.com/Griger10/stolonet-node).

## Questions and contributions

Found a bug, have a proposal, or need help? [Open an issue](https://github.com/Griger10/stolonet/issues/new/choose) using the appropriate template. Include enough context for others to understand and reproduce the problem.

Report suspected security vulnerabilities privately according to the [security policy](https://github.com/Griger10/stolonet/blob/HEAD/.github/SECURITY.md).
