# MQTT integration

Rust nodes and the Python simulator integrate with Stolonet through a shared JSON telemetry contract. The backend does not need a separate ingestion endpoint for each device implementation.

## Connection and topics

The Compose stack runs Mosquitto as the `broker` service and publishes its MQTT listener on host port `1883`.

| Client location | Broker address |
| --- | --- |
| Backend or simulator inside Compose | `broker:1883` |
| Client running on the Docker host | `localhost:1883` |
| ESP32 on the local network | Docker host's reachable LAN address, port `1883` |

Nodes publish to `stolonet/telemetry/<node_id>`. The backend subscribes to `stolonet/telemetry/+`, where `+` matches one topic level.

The checked-in Mosquitto configuration allows anonymous connections and configures a plain MQTT listener. It is suitable for isolated local testing; an exposed deployment needs an access and transport security configuration appropriate to its network.

## Telemetry payload

The [JSON schema](https://github.com/Griger10/stolonet/blob/HEAD/contracts/telemetry.schema.json) describes the envelope structure. There is currently a naming mismatch: the schema lists `air_temp`, while the backend's `MetricType` accepts `air_temperature`. The examples below use the backend-compatible name. The schema and firmware must be aligned with the backend before treating schema validation alone as a compatibility check.

```json
{
  "node_id": "node_1",
  "timestamp": "2026-10-15T12:00:00Z",
  "readings": [
    { "metric": "soil_moisture", "value": 42.5, "unit": "%" },
    { "metric": "air_temperature", "value": 23.1, "unit": "C" }
  ]
}
```

Publish this example to `stolonet/telemetry/node_1`.

| Field | Meaning |
| --- | --- |
| `node_id` | String identifying the source node |
| `timestamp` | Date-time string for the measurements; use an explicit timezone |
| `readings` | Array of measurement objects |
| `readings[].metric` | `soil_moisture` or `air_temperature` |
| `readings[].value` | Numeric measurement |
| `readings[].unit` | Unit string |

All fields shown in the table are required. Keep units consistent across publishers. The schema does not enforce metric-specific units or measurement ranges.

## Backend ingestion

1. Mosquitto receives a publication matching `stolonet/telemetry/+`.
2. FastStream parses and validates the message using `TelemetryEnvelopeDTO` and `ReadingDTO`.
3. The handler converts the DTO into a domain telemetry envelope.
4. The `SaveTelemetryData` use case persists the readings through the application's persistence layer.
5. Clients request stored data through the REST API.

The subscriber is registered with QoS 1 (`AT_LEAST_ONCE`). QoS 1 permits redelivery; it does not by itself guarantee exactly-once database writes.

The current handler takes the node identity from the payload. It does not compare `node_id` with the topic suffix, so publishers should keep them consistent.

## Check the integration locally

Prepare the environment files and start the stack as described in the [README](https://github.com/Griger10/stolonet#readme). Replace the example timestamp below with the current UTC time before publishing: the API defaults to a 24-hour query window. With the services running, publish a synthetic message using the Mosquitto client inside the broker container:

```sh
docker compose exec broker mosquitto_pub -h localhost -p 1883 -q 1 -t stolonet/telemetry/wiki_test -m '{"node_id":"wiki_test","timestamp":"2026-10-15T12:00:00Z","readings":[{"metric":"air_temperature","value":23.1,"unit":"C"}]}'
```

The command uses POSIX shell quoting. In other shells, preserve the JSON double quotes when passing the message argument.

Then query the API through nginx:

```sh
curl 'http://localhost/api/telemetry/wiki_test?metric_type=air_temperature&limit=10'
```

The `hours` query parameter controls the time window; its default is `24`.

To observe MQTT traffic directly:

```sh
docker compose exec broker mosquitto_sub -h localhost -p 1883 -t 'stolonet/telemetry/+' -v
```

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Device cannot connect | Reachable host address, port `1883`, firewall, and device network |
| Message visible in MQTT but no stored reading | Backend logs, JSON structure, required fields, and metric names |
| Reading appears under an unexpected node | Payload `node_id`, which the backend uses for storage |
| Historical reading missing from a query | Timestamp, timezone, query window, and metric filter |
| Implausible measurements | Sensor calibration, value conversion, and unit conventions |

See the [Rust node overview](wiki_rust_node.md) for device responsibilities, or return to the [Wiki homepage](wiki_page.md).
