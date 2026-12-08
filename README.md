# Gateway

An edge-to-cloud IoT gateway that reads simulated factory PLCs over Modbus TCP, normalizes the data to JSON, buffers it in SQLite during network outages and publishes it over MQTT.

> **Status:** requirements complete, build starting.

## Why

Older factory machines speak industrial protocols that cloud applications do not read directly, and network drops leave gaps in machine history. Gateway translates the data and holds it locally until it can be delivered.

## How it works

```mermaid
flowchart LR
    PLC[PLC simulator] -->|Modbus TCP| P[Poller] --> N[Normalizer] --> DB[(SQLite)]
    DB --> F[Forwarder] -->|MQTT QoS 1| B[Broker] --> C[Cloud consumer]
    DB --> UI[Local dashboard]
```

## Planned stack

C# / .NET 10, FluentModbus, SQLite (WAL), Mosquitto, MQTTnet, Blazor, Docker Compose.

## Roadmap

- [ ] Solution structure, broker and PLC simulator
- [ ] Poller, normalizer and unit tests
- [ ] SQLite queue, MQTT forwarder and cloud consumer
- [ ] Dashboard with live values and trends
- [ ] Sign-in, roles, alarms and demo controls
- [ ] Docker Compose, demo recording
- [ ] OPC-UA support and Supervisor role

## Copyright

© 2026 Tlholo Seitshiro. All rights reserved.
This code is published for portfolio viewing only. No permission is granted
to copy, modify or distribute it without written consent.
