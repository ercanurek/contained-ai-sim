# ContAIned · Safety Monitor Simulator

An interactive, single-file simulation of one way to put an AI function into a safety-critical avionics system without trusting the model:

1. **Isolation.** The AI function runs alone in its own ARINC 653 partition (P4). Space and time partitioning keep crashes, overruns and illegal memory writes inside P4; the flight-critical partitions (P1, P2) keep meeting their deadlines.
2. **Safety monitor.** P4's only output goes through a queuing port to P3, a conventional, rule-based monitor with no ML. It checks every message for validity, range (C1), consistency with certified sensor data (C2) and timing (C3). If a check fails or P4 goes silent, the gate closes and a deterministic fallback detector takes over.
3. **STPA.** Both the AI function and the monitor are analysed as controllers. Every unsafe control action (UCA) becomes a constraint and a testable requirement on P3. The STPA tables update live as the simulation runs.

**Live demo:** https://ercanurek.github.io/contained-ai-sim/

## Scenarios

| Key | Scenario | What to watch |
|---|---|---|
| 1 | Nominal | All checks pass; nothing reaches the pilot |
| 2 | Real fault: slow-over | AI sees the drift early; P3 holds it until confirmed (> 5 % for 500 ms) |
| 3 | False alarm | C2 blocks the claim; certified telemetry shows no drift |
| 4 | Missed fault | C2 detects the disagreement; fallback raises the advisory |
| 5 | Implausible value | C1 rejects 140 % of actuator authority |
| 6 | Stale message | C3 rejects a 200 ms old message |
| 7 | Budget overrun | Scheduler cuts P4 off; P3 engages the fallback within 100 ms and annunciates AI INOP |
| 8 | Memory violation | MMU traps the write; only P4 restarts; AI INOP latches |
| 9 | Corrupted message | FMT rejects every message that fails its CRC; counted as no valid output → fallback + AI INOP |

Press **M** in any scenario to bypass P3 and see what the pilot would get without the monitor.

Other keys: **Space** pause · **R** reset · **F** present mode (full screen, larger text).

## Requirements (P3 · Safety Monitor · DAL B)

- **REQ-SM-01** P3 shall forward a slow-over advisory to the pilot only if certified actuator position telemetry shows a drift greater than 5 % of actuator authority for at least 500 ms.
- **REQ-SM-02** If P4 provides no valid output for 3 consecutive frames, P3 shall switch to the rule-based fallback detector within 100 ms and annunciate "AI INOP" to the pilot.
- **REQ-SM-03** *(C1 · range)* P3 shall reject any P4 output whose reported magnitude lies outside the physical authority range of the actuator (0–100 %).
- **REQ-SM-04** *(C3 · timing)* P3 shall reject any P4 message whose timestamp is older than one major frame (20 ms) at the time of evaluation.
- **REQ-SM-05** *(FMT · format)* P3 shall reject any P4 message that fails format, length or integrity checks, and shall count it as "no valid output" for REQ-SM-02.
- **REQ-SM-06** *(annunciation)* P3 shall indicate the source of every advisory shown to the pilot, either AI-assisted or rule-based fallback.
- **REQ-SM-07** *(independent confirmation path)* If certified telemetry confirms a slow-over per the REQ-SM-01 criterion and P4 has not issued a corresponding advisory, P3 shall issue the advisory from the rule-based detector.
- **REQ-SM-08** *(latency)* P3 shall forward a confirmed advisory to the pilot within one major frame (20 ms) of the confirmation instant.

## Traceability

Every UCA in both STPA tables cites at least one requirement, and every scenario is a test case (TC-01 … TC-09) that shows PASS or FAIL live from the run's measurements. Running a test with P3 bypassed shows which requirement the monitor enforces.

| Test | Scenario | Verifies |
|---|---|---|
| TC-01 | Nominal | REQ-SM-01 |
| TC-02 | Real fault: slow-over | REQ-SM-01, 06, 08 |
| TC-03 | False alarm | REQ-SM-01 |
| TC-04 | Missed fault | REQ-SM-07, 06, 08 |
| TC-05 | Implausible value | REQ-SM-03, 07 |
| TC-06 | Stale message | REQ-SM-04, 07 |
| TC-07 | Budget overrun | REQ-SM-02, 05, 06 |
| TC-08 | Memory violation | REQ-SM-02, 05 |
| TC-09 | Corrupted message | REQ-SM-05, 02, 07 |

## Disclaimer

This is an illustrative simulation. The thresholds (5 % / 500 ms, 3 frames / 100 ms, 20 ms freshness, 3 % consistency tolerance) are example values chosen for the demo. A real system derives its values from its own safety analysis and agrees them with the certification authority. This is not certification evidence.

No build step and no dependencies: open `index.html` in a browser. It also works offline.
