# System Design

Use this reference for architecture, hardware, power, connectivity, firmware,
safety, and security decisions.

## Architecture Patterns

Choose the simplest topology that satisfies range, power, and failure needs:

- **Single controller:** one ESP32 handles local sensors, control, buffering, and
  uplink. Suitable for a compact greenhouse, plot, or single pump/zone system.
- **Distributed nodes:** ESP32 nodes collect measurements across zones and send
  them to a local controller or gateway. Prefer field buses or low-power radio
  when Wi-Fi range is marginal.
- **Local gateway plus cloud:** the gateway preserves alarms, history, and local
  control when the internet is unavailable; the cloud provides dashboards,
  reporting, and remote visibility.
- **Hybrid automation:** local hardware enforces timeouts and interlocks, while a
  cloud or mobile layer supplies schedules, recommendations, and notifications.

Avoid putting a high-consequence control loop behind a browser session, cloud
API, or human confirmation unless the risk analysis supports that dependency.

## Sensing Choices

Specify the measurement principle and installation, not only a sensor name:

- temperature and humidity: radiation shield, aspiration, condensation, and
  representative height
- soil moisture: soil type, depth, salinity sensitivity, calibration, and
  representative sampling locations
- light: spectral range, mounting angle, shadowing, and cleaning
- CO2 or gas: calibration, cross-sensitivity, airflow, and sensor lifetime
- water flow: expected range, pulses or analog output, filtration, and debris
- pressure or level: wet/dry media compatibility, surge exposure, and fouling
- EC/pH: calibration schedule, electrode care, grounding, and chemical exposure

Check supply voltage, output range, logic-level compatibility, cable length,
ingress protection, and serviceability. Use isolation or level shifting where
the field wiring creates ground or voltage risk. Do not infer a threshold from a
manual unless the source and operating conditions are applicable.

## Actuators and Interlocks

For each actuator define:

- safe default when the controller boots, resets, loses network, or loses power
- maximum continuous run time and minimum off time
- start and stop preconditions
- feedback that proves the intended action, where feasible
- mutual exclusion and sequencing, such as pump-valve and vent-fan conflicts
- manual override, lockout, and restart behavior
- electrical isolation, fusing or breaker requirements, and contactor capacity

Use a certified contactor or relay module as appropriate for the load and
environment. A GPIO must drive a suitable driver stage, never a mains load
directly. Include flyback protection for inductive loads and separation between
logic and power wiring. Require qualified review for mains installation.

## Local Control

Represent control as explicit states and transitions. A typical irrigation
sequence is:

```text
IDLE -> PRECHECK -> START_DELAY -> IRRIGATING -> SETTLING -> IDLE
                         |              |
                         `-> FAULT <-----'
```

At each transition, state which sensors and interlocks are required, what a
stale reading means, what timeout applies, and how the operator recovers. Keep
manual commands bounded by the same safety checks unless an explicitly
documented maintenance mode says otherwise.

Use deterministic local schedules for time-critical tasks. Correct time after
reboots and network loss with a real-time clock or another documented method.
Persist configuration atomically and preserve the last known safe state.

## Power Budget

Build a table for each subsystem:

| Item | Active current/voltage | Active hours/day | Idle current | Idle hours/day | Notes |
| --- | --- | --- | --- | --- | --- |

Then estimate:

```text
daily_Wh = sum(active_power_W * active_hours + idle_power_W * idle_hours)
required_source_Wh = daily_Wh * autonomy_days / usable_battery_fraction
```

Add converter losses, sensor warm-up, actuator surge, battery aging margin, and
measured low-sunlight losses. Do not derive solar production from panel wattage
alone. Verify startup surge, cable voltage drop, fuse coordination, and low-
temperature battery behavior. For long cable runs, calculate drop from actual
current and conductor properties.

## Connectivity and Data

Compare at least the plausible transport choices for the site:

- Wi-Fi for short range with reliable infrastructure
- Ethernet for fixed, serviceable locations when supported
- cellular for remote locations with acceptable recurring cost
- LoRa or another low-power field link with a local gateway for dispersed nodes

Define sample rates, payload size, retry and backoff, local buffering, time
stamping, duplicate handling, and behavior when storage is exhausted. Use a
device-specific identity and provision credentials without embedding shared
secrets in firmware. Protect management interfaces and plan signed or otherwise
controlled updates and rollback.

## Firmware Boundaries

Keep these concerns separable when producing code:

- hardware abstraction and pin mapping
- sensor acquisition, validation, filtering, and calibration
- control policy and state machine
- actuator drivers and interlocks
- telemetry, buffering, and provisioning
- diagnostics, watchdog, logging, and update mechanism

Provide simulation hooks so control decisions can be tested without real
hardware. Log state transitions and fault reasons, not every raw sample by
default.
