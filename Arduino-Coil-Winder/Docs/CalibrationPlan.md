# ACWM Calibration Plan

Version: 0.1 | Date: 2026-12-08 | Status: Draft

## 1. Procedure
Use calibrated instruments where practical; record instrument resolution, uncertainty, setup, direction, load, speed and environmental conditions.
| ID | Measurement | Method |
|---|---|---|
| CAL-01 | Spindle steps/rev | Compare commanded steps with independent angular measurement |
| CAL-02 | Lead screw travel/rev | Unpowered manual measurement over multiple revolutions |
| CAL-03 | Linear steps/mm | Command known travel and independently measure displacement |
| CAL-04 | Backlash | Measure lost travel after reversal |
| CAL-05 | Runout | Dial indicator at chuck and representative former |
| CAL-06 | Speed | Independent tachometer versus command |
| CAL-07 | Home repeatability | Repeated approaches and position measurements |
| CAL-08 | Wire tension | Suitable force gauge at representative feed conditions |
| CAL-09 | Synchronization | Compare measured spindle turns and traverse travel; assess cumulative drift |
## 2. Acceptance
Use EngineeringToleranceRegister.md; provisional tolerances require approval. Repeat measurements in both directions where applicable; record actual values, pass/fail, date and corrective action. Microstep resolution is not positioning accuracy.
## 3. Configuration
Record calibrated steps/mm, steps/rev, usable travel and approved limits with firmware version. All calibrations pending.

## References
Requirements.md; HardwareTestPlan.md; HardwareTestConfigurations.md; EngineeringToleranceRegister.md.

## Revision history
| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-08 | Initial engineering draft |
