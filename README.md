# sawy-house.com

Smart home project based on Home Assistant, running on `sawy.local` VLAN.

## Stack

- **Home Assistant OS** 2026.3.1 — automation platform
- **Tuya** (local protocol) — energy monitoring, switches, sensors
- **iSolar** (Modbus RTU) — solar inverters
- **Frigate NVR** — object detection, video recording
- **Ecowitt WH2650A** — weather station
- **InfluxDB** — time-series metrics

## Structure

```text
sawy-house.com/
├── homeassistant/   HA configuration files
├── frigate/         Frigate NVR IaC (Terraform + Ansible)
├── iac/             Home Assistant host IaC (coming soon)
└── docs/            Design specs and plans
```

## Domain

[sawy-house.com](https://sawy-house.com)
