# Site Intake

Use this reference to turn a vague agricultural request into a design brief.
Ask only for facts that materially affect architecture, safety, cost, or
maintenance. Otherwise state assumptions and continue.

## Critical Inputs

| Area | Resolve |
| --- | --- |
| Goal | What decision or action should improve? What is today's failure or loss? |
| Production | Crop, animal, or stored product; growth or process stage; target ranges |
| Layout | Site dimensions, zones, distances, terrain, elevation, and service access |
| Environment | Indoor/outdoor, temperature, humidity, dust, rain, wind, frost, flood, pests |
| Power | Source, voltage, available capacity, outage frequency, distance to power |
| Network | Wi-Fi, cellular, Ethernet, LoRa or other options; coverage and data plan |
| Loads | Pump, valve, fan, heater, lamp, dosing pump, motor; voltage, current, duty cycle |
| Control | Manual/automatic operation, schedules, interlocks, alarm recipients, override policy |
| Data | Measurements, sample rate, retention, dashboards, integrations, traceability |
| Operations | Who installs and services it? How often can the site be visited? |
| Constraints | Budget, enclosure/IP needs, certification, existing equipment, delivery date |

## Intake Strategy

Start with the minimum viable decision set:

1. What should the system monitor or control?
2. What happens if it stops working for one hour, one day, or three days?
3. What power and network are available at each zone?
4. Who operates it, and what must they be able to do locally?
5. Is any load or process hazardous, metered, or subject to a compliance rule?

For a small initial design, a concise site brief is enough. Do not force the
user through the full table when defaults can be made safely.

## Brief Template

```text
Objective:
Production object and stage:
Zones and distances:
Critical measurements:
Actuators and loads:
Acceptable manual workflow:
Power availability:
Network availability:
Local autonomy requirement:
Alarm recipients and escalation:
Data retention and integrations:
Maintenance access and frequency:
Budget and schedule:
Hazards or compliance constraints:
```

## From Brief to Architecture

- One greenhouse or small plot with reliable mains and Wi-Fi usually supports a
  single ESP32 controller plus local sensing and protected actuator drivers.
- Multiple distant zones favor distributed nodes and a gateway; do not assume a
  single Wi-Fi link reaches every field location.
- A site with unreliable power needs a local energy budget before board choice.
- A critical irrigation zone needs a local control state machine, bounded run
  times, feedback where feasible, and a defined safe state.
- A user who cannot access the site frequently needs remote diagnostics,
  recovery behavior, and a maintenance plan designed around that limitation.

Record open questions as assumptions with a test or confirmation action.
