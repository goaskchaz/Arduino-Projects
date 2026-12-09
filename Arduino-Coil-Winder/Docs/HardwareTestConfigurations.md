# ACWM Hardware Test Configurations
Version: 0.2 | Date: 2026-12-08 | Approved baseline; execution pending

## Progressive configurations
| ID | Configuration |
|---|---|
| HTC-001 | Arduino, LCD and keypad |
| HTC-002 | Unpowered motor testing |
| HTC-003 | Independent powered motor testing |
| HTC-004 | Potentiometer and operator switches |
| HTC-005 | Permanent power distribution |
| HTC-006 | Integrated safety circuitry |
| HTC-007 | Rotary mechanical assembly |
| HTC-008 | Linear mechanical assembly |
| HTC-009 | Motor synchronization |
| HTC-010 | Wire guide, tensioner and spool holder |
| HTC-011 | Complete machine integration |

Perform individual component checks before connection. Complete independent safety verification and guarding before powered motion. Each configuration builds on validated hardware.

## HTC-001 — Arduino and operator interface
Hardware: Uno R3, screw shield, MPJA 32340-SW keypad, proposed 20x4 I2C LCD, USB cable and wiring. USB power only; no motor drivers or 24 V supply. Confirm LCD model, voltage, I2C address and library compatibility before connection.

| Arduino pin | Signal | Keypad pin |
|---|---|---|
| D6 | Row 1 | 4 |
| D7 | Row 2 | 2 |
| D8 | Row 3 | 1 |
| D9 | Row 4 | 6 |
| D10 | Column 1 | 3 |
| D11 | Column 2 | 7 |
| D12 | Column 3 | 5 |
| A4 | LCD SDA | — |
| A5 | LCD SCL | — |
| 5V | Compatible LCD power | — |
| GND | LCD ground | — |

Diagnostic sketch: TestHTC001.ino (planned). Candidate libraries Wire.h, Keypad.h, LiquidCrystal_I2C.h.

| Test | Acceptance criterion | Status |
|---|---|---|
| HTC-001-01 | Compile and upload diagnostic sketch successfully | Not Tested |
| HTC-001-02 | Arduino initializes without error | Not Tested |
| HTC-001-03 | All four LCD rows display correctly | Not Tested |
| HTC-001-04 | All 20 character positions per row display correctly | Not Tested |
| HTC-001-05 | All 12 keypad buttons register correctly | Not Tested |
| HTC-001-06 | Each pressed key appears on LCD | Not Tested |
| HTC-001-07 | Numeric entry works correctly | Not Tested |
| HTC-001-08 | * clears entered value | Not Tested |
| HTC-001-09 | # confirms entered value | Not Tested |
| HTC-001-10 | Power cycling restores ready state | Not Tested |

Traceability: HT-005 through HT-008; TEST-001 through TEST-009 as applicable. Record actual results using HardwareTestPlan.md. LED interpreted as LCD display. Subsequent configurations require detailed procedures and acceptance criteria before execution.

## HTC-002 — Unpowered motor testing
MT-001 visual inspection; MT-002 shaft/bearings; MT-003 winding pairs; MT-004 resistance; MT-005 winding isolation; MT-006 housing shorts; MT-007 manual rotation; MT-008 shaft play; MT-009 mounting dimensions; MT-010 record specifications/results. No driver or Arduino required. Isolate all power.

## HTC-003 — Independent powered motor testing
PMT-001 current settings; PMT-002 microstepping; PMT-003 holding torque; PMT-004 CW; PMT-005 CCW; PMT-006 acceleration; PMT-007 deceleration; PMT-008 speed; PMT-009 reversal; PMT-010 step count; PMT-011 positioning; PMT-012 vibration/noise; PMT-013 motor temperature; PMT-014 driver temperature; PMT-015 emergency stop; PMT-016 endurance. Verify protected temporary power and independent safety circuit before motion, even though permanent installation occurs later. Test one motor at a time. All tests pending.

See [Hardware Diagnostic Software Development Plan](HardwareDiagnosticSoftwarePlan.md) for diagnostic coverage of all eleven configurations.

## Revision history
- 0.1: Initial approved progressive configurations and HTC-001 baseline.

- 0.2: Added unpowered and powered motor tests, renumbered subsequent configurations, and linked complete diagnostic plan.
