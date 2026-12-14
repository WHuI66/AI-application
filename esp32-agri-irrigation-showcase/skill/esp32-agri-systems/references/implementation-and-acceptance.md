# Implementation and Acceptance

Use this reference when moving from architecture to prototype, deployment,
commissioning, or maintenance.

## Implementation Package

A build-ready design should make these artifacts explicit:

- zone diagram and power/network topology
- interface and pin map with voltage domains and conflicts
- BOM with electrical and environmental specifications
- enclosure, cable, connector, strain relief, and service-access plan
- firmware module boundaries and configuration model
- state-machine table and failure matrix
- data schema, alarm rules, and retention policy
- commissioning record and acceptance tests
- maintenance schedule and spare-parts list

Use exact board variants and revision-sensitive pin details only after checking
the specific hardware documentation. Do not assume pin behavior is shared across
development boards.

## Phased Delivery

1. **Bench prototype:** validate sensors, drivers, logic levels, and state
   transitions with simulated faults.
2. **Protected pilot:** install one zone or representative area with manual
   isolation available and conservative limits.
3. **Supervised operation:** compare measurements and actions with manual checks;
   tune only from documented observations.
4. **Release:** enable the intended automation after acceptance and operator
   handover.

Keep mains work and field commissioning under appropriately qualified control.
Do not treat an electronics bench test as proof of an agricultural installation.

## Commissioning Tests

Test more than a happy-path sensor reading:

- power-up and power-loss recovery
- brownout and watchdog recovery
- sensor disconnect, short, saturation, and stale data
- implausible rate of change and impossible values
- actuator maximum runtime and mutual-exclusion interlocks
- manual override and return to automatic mode
- network loss, server loss, reboot, and storage exhaustion
- time correction after an outage
- alarm delivery and duplicate suppression
- credential provisioning and management-interface protection
- enclosure, cable, grounding, and service-access inspection

For irrigation, verify actual zone flow, wetting pattern, no-flow handling, and
that shutdown occurs at the configured limit. For climate control, verify sensor
placement and actuator conflicts under realistic ventilation and condensation.

## Acceptance Criteria

Write observable criteria, for example:

```text
The system stops an irrigation zone after the configured maximum duration.
The system enters FAULT rather than IRRIGATING when soil feedback is stale.
The local controller restores the defined safe state after a network outage.
An actuator does not restart after power restoration until inputs are valid.
```

Record the test method, input condition, expected result, observed result, date,
and reviewer. Acceptance criteria should cover operational and safety behavior,
not only whether the dashboard displays a value.

## Operations and Maintenance

Define:

- sensor cleaning, calibration, and replacement intervals
- enclosure, cable, connector, and pest inspection
- battery, power supply, and backup checks
- data-quality review and alarm follow-up
- firmware update, backup, rollback, and recovery access
- seasonal shutdown, frost preparation, and restart procedure
- responsible operator and escalation path
- critical spares and expected lead time

Design maintenance access before installation. A system that cannot be safely
serviced will eventually be bypassed or abandoned.
