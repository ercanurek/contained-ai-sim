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

Press **M** in any scenario to bypass P3 and see what the pilot would get without the monitor.

Other keys: **Space** pause · **R** reset · **F** present mode (full screen, larger text).

## Example requirements used

- **REQ-SM-01** P3 shall forward a slow-over advisory to the pilot only if certified actuator position telemetry shows a drift greater than 5 % of actuator authority for at least 500 ms.
- **REQ-SM-02** If P4 provides no valid output for 3 consecutive frames, P3 shall switch to the rule-based fallback detector within 100 ms and annunciate "AI INOP" to the pilot.

## Disclaimer

This is an illustrative simulation. The thresholds (5 % / 500 ms, 3 frames / 100 ms, 40 ms freshness, 3 % consistency tolerance) are example values chosen for the demo. A real system derives its values from its own safety analysis and agrees them with the certification authority. This is not certification evidence.

No build step and no dependencies: open `index.html` in a browser. It also works offline.
