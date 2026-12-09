# ACWM Hardware Component Test Plan (HCTP)
Version: 0.4 | Date: 2026-12-08 | Status: Approved framework; execution pending

## 1. Methodology
Visual inspection → electrical/mechanical verification → individual tests → subsystem tests → integration → final acceptance. Establish quantitative acceptance criteria from component specifications and design tolerances before executing tests. All tests initially Not Tested. Optional components may be Not Applicable with justification.

## 2. Safety prerequisites
Inspect wiring and verify continuity with power isolated. Qualified personnel shall validate mains protection, bonding and independent emergency stop before powered motion. Use guarded, secured unloaded assemblies for initial motion tests; verify driver current and winding configuration first. Never disconnect energized motor leads. Test safety functions before other powered motion, regardless of test ID order. Stop on abnormal heat, motion or electrical behavior.

## 3. Component test register
| Test ID | Component | Requirements | Verification objective | Status |
|---|---|---|---|---|
| HT-001 | 24 V supply | HW-029 | Verify voltage, stability and load capacity | Not Tested |
| HT-002 | Buck converter | HW-030 | Verify regulated 5 V under load | Not Tested |
| HT-003 | Distribution block | HW-031 | Verify continuity, polarity and branch protection | Not Tested |
| HT-004 | Main switch | HW-010, HW-031 | Verify isolation and operation | Not Tested |
| HT-005 | Arduino Uno | HW-027 | Upload diagnostics; verify GPIO and memory budget | Not Tested |
| HT-006 | Screw shield | HW-019 | Verify continuity and absence of shorts | Not Tested |
| HT-007 | Keypad | HW-008 | Verify all 12 keys | Not Tested |
| HT-008 | LCD | HW-009 | Verify four rows and 20 character positions | Not Tested |
| HT-009 | Potentiometer (optional) | HW-017 | Verify range and stability | Not Tested |
| HT-010 | Direction toggle (optional) | HW-012 | Verify forward/off/reverse | Not Tested |
| HT-011 | Driver 1 | HW-020, HW-028 | Verify current configuration and pulse response | Not Tested |
| HT-012 | Driver 2 | HW-020, HW-028 | Verify current configuration and pulse response | Not Tested |
| HT-013 | Rotary motor | HW-003, HW-021 | Verify winding continuity, rotation, speed and temperature | Not Tested |
| HT-014 | Linear motor | HW-004, HW-021 | Verify winding continuity, rotation, speed and temperature | Not Tested |
| HT-015 | Spindle and chuck | HW-023, HW-026 | Verify retention, alignment and runout | Not Tested |
| HT-016 | Tailstock | HW-023 | Verify alignment, adjustment and locking | Not Tested |
| HT-017 | Linear traverse | HW-025 | Measure screw lead, stroke and backlash | Not Tested |
| HT-018 | Wire guide | HW-046 | Verify smooth movement and insulation protection | Not Tested |
| HT-019 | Tensioner | HW-045 | Verify adjustable consistent tension | Not Tested |
| HT-020 | Spool holder | HW-044 | Verify retention and smooth delivery | Not Tested |
| HT-021 | Machine base | HW-041 | Verify rigidity and stability | Not Tested |
| HT-022 | Home switch | HW-013 | Verify repeatable activation | Not Tested |
| HT-023 | Limit switches | HW-014, SF-003 | Verify activation and overtravel protection | Not Tested |
| HT-024 | Emergency stop | SF-001, SF-002, HW-032 | Verify independent safe stopping and restart prevention | Not Tested |
| HT-025 | Contactor | HW-032 | Verify isolation and safe operation | Not Tested |
| HT-026 | Enclosure | HW-034–040 | Verify bonding, clearances and temperature | Not Tested |
| HT-027 | Guarding | HW-047, SF-006 | Verify protection and safe access | Not Tested |
| HT-028 | Cable connections | HW-039, HW-050 | Verify continuity, retention and strain relief | Not Tested |

## 4. Diagnostic sketches (planned)
TestArduino.ino; TestKeypad.ino; TestLCD.ino; TestPotentiometer.ino; TestSwitches.ino; TestRotaryMotor.ino; TestLinearMotor.ino; TestMotorSync.ino; TestSafetyStatus.ino. Safety status software is not a substitute for independent hardware safety verification.

## 5. Equipment
Digital multimeter, oscilloscope or logic analyzer, digital caliper, dial indicator, noncontact tachometer, thermometer. Use equipment rated for the measurement environment.

## 6. Test record template
Test ID; component; associated requirement; objective; prerequisites; procedure; expected result; actual result; acceptance tolerance; status; date; comments. Statuses: Not Tested, In Progress, Pass, Fail, Retest Required, Not Applicable. Example HT-017: with power isolated, measure guide travel over ten screw revolutions if stroke permits; divide by ten for lead. Compare to established specification and tolerance. Record backlash and stroke separately.

## 7. Repository organization (planned)
Tests/Hardware/{Controller,Power,OperatorInterface,Motors,Mechanical,Safety}/; Tests/Integration/; Tests/TestResults/. Diagnostic sketches and detailed procedures are not yet implemented. Extend coverage for optional sensors, stand and other selected hardware as applicable; this register is an initial baseline, not exhaustive acceptance evidence.

## 8. Revision history
- 0.1: Initial approved test framework and 28 component test objectives.

## 9. Progressive test configurations
Use [HardwareTestConfigurations.md](HardwareTestConfigurations.md) for approved HTC-001 through HTC-011. Begin with Arduino, LCD and keypad together; retain individual component checks and safety prerequisites.

Revision 0.2 (2026-12-08): Adopted progressive test configurations.

## 10. Diagnostic development
Follow [HardwareDiagnosticSoftwarePlan.md](HardwareDiagnosticSoftwarePlan.md) for software and manual diagnostics covering all eleven configurations. Revision 0.3 (2026-12-08): expanded configuration sequence and diagnostic coverage.

## 11. Engineering tolerances
Maintain acceptance limits and validation evidence in [EngineeringToleranceRegister.md](EngineeringToleranceRegister.md). Establish applicable limits and measurement uncertainty before executing acceptance tests. Provisional targets are not final specifications.

Revision 0.4 (2026-12-08): Added engineering tolerance register reference.
