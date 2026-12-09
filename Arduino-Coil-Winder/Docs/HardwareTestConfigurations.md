# ACWM Hardware Test Configurations
Version: 0.1 | Date: 2026-12-08 | Approved baseline; execution pending

## Progressive configurations
| ID | Configuration |
|---|---|
| HTC-001 | Arduino, LCD and keypad |
| HTC-002 | Add potentiometer and operator switches |
| HTC-003 | Validate 24 VDC and 5 VDC power distribution |
| HTC-004 | Add and test independent safety circuitry |
| HTC-005 | Add rotary motor and driver |
| HTC-006 | Add linear motor and driver |
| HTC-007 | Test synchronized motor operation |
| HTC-008 | Test wire guide, tensioner and spool holder |
| HTC-009 | Complete machine integration |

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

## Revision history
- 0.1: Initial approved progressive configurations and HTC-001 baseline.
