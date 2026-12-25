# Robotics roadmap

Status: planning document for the `robotics/esp32-5g` branch. The upstream implementation remains the technical baseline; this roadmap does not claim that a robot-ready modem exists.

## 1. Verified baseline

The upstream project (`nrwave` / `newmodem`) is a Rust 2021 implementation of a 5G NR user equipment (UE), with a `no_std` protocol/PHY library, a PC ZeroMQ path, and ESP32-S3 firmware.

According to the upstream capability report dated 2026-12-20:

- Registration, IPv4 session setup, ping, and a cell-directed handover have been demonstrated against OCUDU with Open5GS.
- The ESP32-S3 over-the-air demonstration used its own Wi-Fi radio, one antenna, band n53 at 2489 MHz, 5 MHz channel bandwidth, 15 kHz subcarrier spacing, TDD, and a shielded/attenuated lab setup.
- The demonstrated radio path is highly constrained: QPSK, a single code block, a fixed low transmit-power step, and one tested TDD pattern.
- The project has not passed 3GPP conformance testing. The report explicitly identifies NAS security and privacy gaps.

These are upstream-reported results, not independent validation by this robotics project.

## 2. Intended robotics role

Treat this as an experimental cellular UE/link candidate for:
- robot telemetry and diagnostics;
- low-rate command and status channels in a controlled test network;
- learning, prototyping, and evaluating embedded cellular protocol stacks.

Do not use it as the sole safety or emergency-control channel. Keep local control, obstacle avoidance, safe-stop behavior, and loss-of-link handling independent of this radio.

## 3. Development phases

### Phase 0 — Reproducible baseline
- Preserve upstream `main` and track upstream changes separately.
- Record exact source commit, toolchain versions, board revision, radio configuration, and test-cell configuration.
- Reproduce the documented PC/ZeroMQ path before attempting RF transmission.
- Build and run the firmware only on a documented supported ESP32-S3 board.

**Exit criteria:** repeatable build and a reproducible simulation test with logs and configuration captured.

### Phase 1 — Hardware qualification
- Confirm ESP32-S3 variant, flash capacity, PSRAM, antenna connector/path, power supply, USB interface, and thermal behavior.
- Measure memory, CPU time, radio timing, power draw, and reset behavior under sustained operation.
- Establish a safe RF test setup and jurisdiction-specific authorization before any transmission.

**Exit criteria:** a hardware record and repeatable bench measurements; no assumption that every ESP32-S3 board is compatible.

### Phase 2 — Robotics integration prototype
- Define a transport adapter between the UE IP interface and the robot's existing communications middleware.
- Specify packet framing, authentication at the application layer, sequence numbers, freshness limits, and replay rejection.
- Separate telemetry from command/control traffic and define explicit command expiry.
- Implement and test link-loss behavior without relying on the modem to fail safely.

**Exit criteria:** integration test on a stationary robot or hardware-in-the-loop bench; safe-stop and stale-command tests pass.

### Phase 3 — Controlled network trials
- Use an isolated, authorized test network with a documented gNB/core configuration.
- Test range, packet loss, latency distribution, jitter, reconnect time, handover behavior, interference sensitivity, and power consumption.
- Compare results with the robot's current Wi-Fi/LTE/5G communications options.

**Exit criteria:** measured results meet requirements defined for a specific robot and operating environment.

### Phase 4 — Hardening and decision
- Resolve or mitigate upstream NAS security/privacy gaps before carrying real subscriber or operational data.
- Review licensing and third-party notices for every modified or redistributed component.
- Decide whether to maintain a research fork, upstream general fixes, or stop the effort.

**Exit criteria:** documented security review, legal review, test report, and explicit go/no-go decision.

## 4. Non-goals until separately approved

- No claim of compatibility with public mobile operator networks.
- No deployment on a moving, outdoor, or safety-critical robot based only on the upstream demo.
- No modification of upstream protocol/PHY code before baseline reproduction and a scoped issue.
- No storing real SIM credentials in Git, firmware artifacts, logs, or issue reports.
- No transmission outside an authorized/shielded test environment.

## 5. Decision log

| Date | Decision |
|---|---|
| 2026-12-25 | Keep upstream `main` intact; use `robotics/esp32-5g` for robotics documentation and future scoped adaptations. |
| 2026-12-25 | Begin with evidence capture and reproducibility; do not treat the current prototype as a production robot modem. |
