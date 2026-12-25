# Robotics communications architecture

This document describes a proposed integration boundary. It is not evidence that the upstream modem has already been integrated with a robot.

## 1. Role in the system

The project implements a 5G NR user equipment (UE). In a robotics system it should initially be treated as an experimental IP connectivity component, not as the robot's motion controller.

Recommended separation:

```text
Robot applications
  ├─ Telemetry / diagnostics
  ├─ Mission and fleet services
  └─ Command gateway (authenticated, expiring commands)
             |
       Robotics network adapter
             |
       IP interface / packet transport
             |
       nrwave UE (newmodem)
             |
       ESP32-S3 radio
             |
       Authorized private 5G test cell
       (gNB + 5G Core)
```

Local real-time control, motor control, obstacle avoidance, emergency stop, and safe-state transitions remain on the robot and must continue to work if the cellular link disappears.

## 2. Traffic classes

| Class | Initial use | Required behavior |
|---|---|---|
| Telemetry | status, health, measurements | tolerate loss; timestamp and sequence data |
| Diagnostics | logs and maintenance data | rate-limit and buffer safely |
| Mission updates | non-immediate task data | authenticate, validate, acknowledge |
| Motion/control commands | not enabled by default | require end-to-end authentication, freshness checks, strict expiry, and independent local safety interlocks |

Do not route raw actuator commands directly from an untrusted network to motor drivers.

## 3. Link lifecycle

The adapter should expose explicit states rather than a single connected/disconnected flag:

1. Disabled — radio is not allowed to transmit.
2. Initializing — firmware and radio are starting.
3. Searching — UE is acquiring a cell.
4. Registered — UE has registered with the test network.
5. Addressed — an IP address/session is available.
6. Degraded — packet loss, latency, or signal quality exceeds configured thresholds.
7. Lost — heartbeat or transport deadline expired.
8. Recovering — reconnect procedure is in progress.

Every transition should be timestamped and observable. The robot application must treat stale status as unavailable.

## 4. Safety and security requirements

- Cellular connectivity is not a safety-rated control channel.
- A lost, delayed, duplicated, reordered, or replayed command must not cause unsafe motion.
- Use application-layer mutual authentication and integrity protection; do not assume that the current prototype's cellular security is complete.
- Bind commands to robot identity, session, sequence number, issue time, and expiry.
- Reject stale commands and replayed messages.
- Fail closed: on loss of authenticated command traffic, stop accepting remote motion commands and transition to the robot's locally defined safe state.
- Keep emergency stop independent of the modem, network, and cloud.
- Never put IMSI, Ki, OPc, SIM files, or other credentials in source control, build logs, telemetry, or firmware images shared outside the controlled test process.

The upstream capability report dated 2026-12-20 explicitly states that NAS sequence-number replay checking is absent and SUCI is not implemented (subscriber identity is sent in clear). Do not use real subscriber identities or operational credentials with this prototype until these gaps are addressed and reviewed.

## 5. Integration sequence

1. Reproduce the PC/ZeroMQ path against an isolated test gNB/core.
2. Verify the ESP32-S3 firmware independently, without a robot attached.
3. Connect only a telemetry test application.
4. Add authenticated, expiring mission messages.
5. Conduct hardware-in-the-loop tests for packet loss, delay, duplication, reordering, reconnect, and power interruption.
6. Consider command traffic only after a separate safety review.

## 6. Metrics to collect

At minimum: registration success rate, time to acquire a cell, IP-session setup time, RTT distribution (median/p95/p99), packet loss, jitter, reconnect duration, handover interruption, RSSI/RSRP where available, CPU load, memory high-water mark, current draw, temperature, and reset/watchdog events.

Record the radio/network configuration and firmware commit with every test result.
