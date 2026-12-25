# Test and acceptance plan

This plan separates upstream claims, local reproduction, and future robotics acceptance. A test is not passed merely because a build succeeds.

## 1. Test stages

### A. Source and build reproducibility
- Record repository commit and working branch.
- Record Rust version, Espressif toolchain version, target, and host OS.
- Run the upstream documented tool checks (`cargo xtask doctor`) in a controlled environment.
- Build the PC/ZeroMQ configuration.
- Build the ESP32-S3 firmware only after confirming the exact board and toolchain prerequisites.

Evidence: command transcript, exit status, tool versions, build artifacts' hashes. Never include SIM secrets.

### B. Protocol simulation
- Configure an isolated OCUDU gNB and Open5GS core using the upstream lab instructions.
- Run the documented ZeroMQ path.
- Verify cell acquisition, MIB/SIB1 decoding, random access, registration, IPv4 session, and ping.
- Capture logs and timestamps; repeat enough times to calculate success rate and latency distribution.

Evidence: configuration with secrets removed, logs, packet captures where appropriate, test counts, and summary statistics.

### C. ESP32-S3 bench validation
- Verify board identity, flash, PSRAM, antenna path, and power.
- Flash only after backing up the board as required by the upstream instructions.
- Verify boot, serial monitoring, cell search, registration, and packet exchange in the authorized lab setup.
- Measure current draw, temperature, CPU/memory headroom, resets, and timing under sustained load.

Evidence: board photos/identifier, flash backup reference, firmware commit, test logs, power and thermal measurements.

### D. Robotics hardware-in-the-loop
Use a stationary test rig first. Do not begin with a moving robot.

Inject:
- packet loss and burst loss;
- latency and jitter;
- duplicate and reordered packets;
- stale and replayed commands;
- link loss during mission execution;
- modem reset and power interruption;
- reconnect and cell handover interruption.

Acceptance: the robot application rejects stale/unauthenticated commands, does not execute duplicate commands, expires commands on time, and enters its independently implemented safe state when the link is unavailable.

### E. Field trial
Only after the preceding stages pass and spectrum authorization is documented. Begin with telemetry-only trials and a non-safety-critical platform.

## 2. Minimum acceptance matrix

| Test | Pass condition |
|---|---|
| Reproducible build | clean build from a recorded commit and documented toolchain |
| Simulation registration | repeatable registration and IP session; success rate reported |
| Simulation packet path | bidirectional test packets and measured RTT/loss |
| Board boot | no unexplained resets; serial log captured |
| RF containment | authorization and/or validated shielding documented before transmission |
| Link-loss response | remote commands expire; local safe-state behavior verified |
| Replay/duplicate handling | stale, repeated, and unauthenticated application commands rejected |
| Resource headroom | measured memory, CPU, power, and temperature remain within board limits |
| Recovery | reconnect behavior and worst-case recovery time measured |
| Traceability | every result includes source commit, board, firmware, network config, and date |

Numerical performance thresholds must be set for a specific robot and operating environment before testing. Do not invent universal latency, range, or throughput targets.

## 3. Upstream limitations to preserve in test reports

The upstream report dated 2026-12-20 says:
- its live tests used OCUDU/Open5GS only;
- the ESP32-S3 air test used one narrow, shielded lab configuration;
- no 3GPP conformance testing has been completed;
- NAS sequence-number replay checking is missing;
- SUCI is not implemented, so the subscriber identity is exposed;
- the handover and link behavior have known fragilities.

Record these as open limitations unless later commits and independent tests demonstrate otherwise.

## 4. Test report template

For each run, capture:

- Date/time and operator:
- Repository commit / branch:
- Host OS and toolchain:
- Board and module revision:
- Flash / PSRAM:
- Antenna and RF setup:
- gNB / core versions and configuration:
- Frequency / bandwidth / duplex / power:
- Test stage and exact procedure:
- Number of attempts and successes:
- Registration / session setup time:
- RTT median / p95 / p99:
- Packet loss / jitter:
- Reconnect / handover results:
- CPU / memory / current / temperature:
- Safety and security fault-injection results:
- Logs and artifact hashes (secrets removed):
- Deviations, failures, and next action:
