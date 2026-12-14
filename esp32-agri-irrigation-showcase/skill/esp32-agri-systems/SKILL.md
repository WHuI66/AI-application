---
name: esp32-agri-systems
description: Design and review ESP32-based agricultural monitoring and control systems for greenhouses, soil and irrigation, livestock, storage, and off-grid sites. 用于大棚、土壤监测、灌溉控制、养殖、仓储和离网农业节点的 ESP32 方案设计、审查、部署与故障分析；exclude generic ESP32 tutorials that do not depend on field-deployment decisions.
---

# ESP32 Agricultural Systems

Design practical agricultural systems around the field conditions, operators,
maintenance constraints, and failure behavior, not around a parts list alone.

## Establish the Design

Identify the target crop, animal, stored product, or process and the observable
outcome the system must improve. Classify the project as one or more of:

- monitoring and logging
- alarm and notification
- closed-loop control
- dosing, fertigation, or another metered process
- traceability and records

Resolve the inputs that materially change the design: site and zones, operating
range, power and network availability, loads, operator workflow, required local
autonomy, data retention, and budget. If an input is unavailable, state the
assumption and explain which decision it affects.

## Design Workflow

1. Define measurable success criteria and unsafe or unacceptable outcomes.
2. Choose measurement points, sensor principles, mounting locations, and
   calibration methods.
3. Decide what must remain functional locally when the network or cloud is lost.
4. Select the ESP32 variant and external interfaces from workload and I/O needs.
5. Design actuator drive, isolation, interlocks, timeouts, and fail-safe states.
6. Estimate power and communication demand, then size supply and storage with
   realistic duty cycles and site losses.
7. Define data flow, buffering, alarm delivery, identity, provisioning, and
   update strategy.
8. Produce an implementation package: architecture, BOM, interfaces, firmware
   modules, commissioning checks, acceptance criteria, and maintenance plan.

## Non-Negotiable Engineering Checks

- Keep critical control local; treat cloud connectivity as optional telemetry,
  not the controller for pumps, valves, ventilation, or other risky loads.
- Treat missing, stale, saturated, or implausible readings as a fault. Never
  silently substitute a comfortable value.
- Define each actuator's default state, maximum run time, restart behavior, and
  response to power loss, sensor failure, and network loss.
- Separate low-voltage logic from mains-powered loads and specify isolation,
  protective devices, enclosure, and service access. Flag work that requires a
  qualified electrician or local code compliance.
- Account for condensation, dust, UV, corrosion, pests, flooding, and seasonal
  temperature extremes in the physical installation.
- Use measured or explicitly estimated power figures with duty cycle, converter
  losses, battery depth of discharge, and consecutive low-sunlight days.
- Verify sensor representativeness, fouling, drift, and serviceability; a clean
  lab reading is not evidence of a valid field installation.
- Do not commit credentials in firmware. Define secret provisioning, secure
  transport where appropriate, device identity, and a recovery path.
- Identify assumptions and tradeoffs. Do not invent crop thresholds, calibration
  coefficients, local weather statistics, or regulatory limits.

## Route to References

Read only the references needed for the current request:

- For requirements intake and a site brief, read
  [references/site-intake.md](references/site-intake.md).
- For architecture, hardware, actuators, power, connectivity, firmware, and
  security decisions, read
  [references/system-design.md](references/system-design.md).
- For greenhouse climate, soil sensing, irrigation, fertigation, and their fault
  cases, read
  [references/greenhouse-irrigation.md](references/greenhouse-irrigation.md).
- For prototyping, commissioning, acceptance, operation, and maintenance, read
  [references/implementation-and-acceptance.md](references/implementation-and-acceptance.md).

For livestock, grain storage, cold chain, or off-grid field nodes, reuse the
general workflow and design checks. Add domain-specific thresholds only from a
user-provided standard, measured local data, or a cited authoritative source.

## Deliverable Standard

Adapt the format to the request. For a design brief, normally provide:

- objective, assumptions, and constraints
- zone and system architecture
- sensing and actuator plan
- controller and interface choices with tradeoffs
- power and connectivity budgets
- local control state machine and failure matrix
- data, alarm, security, and update approach
- BOM with critical specifications rather than shopping links alone
- phased implementation and acceptance tests
- calibration, maintenance, and spare-parts plan

Distinguish facts, estimates, recommendations, and items requiring field
measurement. When the user asks for code, keep hardware abstraction separate
from control policy and include test hooks for simulated sensors, network loss,
and actuator faults.
