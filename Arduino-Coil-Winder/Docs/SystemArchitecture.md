# ACWM System Architecture

Version: 0.1 | Date: 2026-12-08 | Status: Draft

## 1. Purpose
Define the interfaces between mechanical, electrical and software subsystems.
## 2. Architecture
120 VAC input → protected main switch → 24 VDC supply → fused distribution. Motor branch passes through independent hardware emergency-stop isolation to two STEP/DIR drivers. Logic branch uses regulated 5 V conversion for Arduino Uno and LCD. Keypad is a passive matrix.
## 3. Interfaces
| Subsystem | Interface |
|---|---|
| Rotary spindle | Motor 1, commanded master steps |
| Linear traverse | Motor 2, synchronized follower steps |
| Operator panel | 20×4 I2C LCD, 3×4 keypad |
| Safety | Hardware stop, home/limit inputs, status feedback |
| Mechanical | Chuck, tailstock, guide, tensioner, spool and guarded base |
## 4. Operating states
Power-on → initialization → ready → manual, diagnostics, calibration or automatic winding → completed. Faults transition to safe stop; deliberate reset and rehoming as needed; no automatic restart.
## 5. Verification
Validate interfaces through HTC-001–011. Confirm pin budget, driver logic compatibility, timing, stopping behavior and enclosure clearances before release.

## References
Requirements.md; HardwareTestPlan.md; HardwareTestConfigurations.md; EngineeringToleranceRegister.md.

## Revision history
| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-08 | Initial engineering draft |
