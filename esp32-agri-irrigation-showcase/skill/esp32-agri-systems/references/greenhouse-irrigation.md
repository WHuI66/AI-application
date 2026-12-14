# Greenhouse and Irrigation

Use this reference when the design concerns greenhouse climate, soil monitoring,
irrigation, or fertigation.

## Greenhouse Climate

Start from the crop stage and the producer's target ranges. If the user has no
verified range, ask for it or mark the range as an assumption requiring local or
agronomic confirmation.

Plan measurements around representativeness:

- air temperature and humidity in the crop canopy, not against an outer wall or
  directly in sunlight
- outside conditions for control context
- light at canopy level and without avoidable structural shading
- CO2 with attention to sensor placement, airflow, calibration, and ventilation
  effects
- leaf or canopy temperature only when the chosen method and maintenance plan
  justify it

Control ventilation, shade, heating, humidity, and lighting as a coordinated
system. Define priority and conflicts: opening vents and running heating,
humidification, or CO2 enrichment may be incompatible in a given state. Use
hysteresis, minimum dwell times, and actuator limits to prevent rapid cycling.

## Soil Sensing

Soil moisture is not directly a crop-water requirement. Document:

- soil texture and expected electrical conductivity
- sensor depth and root-zone rationale
- number and placement of probes
- factory calibration plus field checks
- installation method that avoids air gaps and preferential water paths
- fouling, corrosion, rodent, and tillage risk

Use multiple representative points when spatial variation is material. A single
probe beside an emitter is not a field average. Preserve a manual sampling or
gravimetric check when accuracy matters.

## Irrigation Control

Choose and justify the scheduling method:

- fixed schedule
- threshold with hysteresis
- sensor feedback after an irrigation event
- evapotranspiration or crop-demand based scheduling
- manual or operator-confirmed events

For every zone, define:

- water source, pump, valve, flow path, and zone size
- maximum application volume or duration
- prechecks and pump/valve sequencing
- expected flow range and what a no-flow or excess-flow reading means
- rain, wind, frost, low-reservoir, or unsafe-condition inhibits
- soak cycles and minimum interval between starts
- manual override, fault recovery, and daily limits

An open-loop schedule needs bounded duration and a way to detect failures. A
closed-loop schedule must not keep irrigating when its feedback is stale or
implausible. If flow cannot be measured, state the reduced fault coverage.

## Fertigation

Fertigation adds chemical, contamination, and dosing hazards. Resolve:

- separate water and stock paths and backflow protection
- dose calculation ownership and independent volume limits
- EC/pH placement, calibration, drift, and response delay
- pump or injector feedback and maximum dose
- flush sequence and line-cleaning procedure
- emergency stop, lockout, labeling, and operator training

Do not automate dose selection without verified crop, product, concentration,
and local compliance inputs. Provide hard volume or duration limits independent
of a cloud recommendation.

## Failure Matrix

Define behavior for at least:

| Fault | Required design response |
| --- | --- |
| Stale soil reading | Stop sensor-driven starts; follow configured conservative policy |
| Sensor out of range | Raise alarm and classify as fault, not dry/wet evidence |
| Pump feedback absent | Stop after bounded start delay; do not retry indefinitely |
| Valve feedback disagrees | Close/stop safely and prevent conflicting zone starts |
| Network or cloud unavailable | Maintain or safely suspend local control per policy |
| Power restored after outage | Revalidate inputs before restarting actuators |
| Manual command conflict | Apply interlocks and record override state |

Use actionable alarms with zone, condition, timestamp, and recovery guidance.
Prevent notification storms with state-change alerts and escalation rules.

## Minimal Viable Project

For a first greenhouse and irrigation build, prefer:

- one or a few representative climate points
- clearly bounded irrigation zones
- local scheduling and interlocks
- direct actuator feedback where it materially detects failure
- local buffering plus remote visibility
- an explicit manual-maintenance mode

Add crop models, advanced forecasting, and full fertigation only when the site
has the sensors, maintenance capability, and verified operating data to support
them.
