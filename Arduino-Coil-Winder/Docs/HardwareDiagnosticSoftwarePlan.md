# ACWM Hardware Diagnostic Software Development Plan (HDSDP)
Version: 0.1 | Date: 2026-12-08 | Approved plan; implementation pending

## 1. Scope
Provide diagnostic coverage for all eleven configurations, including manual checks where software cannot measure physical properties. Reuse validated C++ Arduino functions in production modules. All tests remain Not Tested until actual evidence is recorded.

## 2. Diagnostic coverage
| Configuration | Hardware | Diagnostic program or method | Checks | Production module |
|---|---|---|---|---|
| HTC-001 | Arduino, LCD and keypad | TestHTC001.ino | GPIO, I2C discovery, all LCD characters, all keys, numeric entry, clear/confirm, power cycle | UserInterface |
| HTC-002 | Unpowered motor testing | Manual procedure | Inspect both motors, identify winding pairs and center taps, resistance, winding/housing isolation, shaft rotation/play, dimensions; record readings | None |
| HTC-003 | Independent powered motor testing | TestHTC003.ino | Driver current and microstep verification; holding torque, CW/CCW, acceleration/deceleration, speed, reversal, step count, positioning, vibration/noise, motor/driver temperature, emergency stop, endurance | MotorControl |
| HTC-004 | Potentiometer and operator switches | TestHTC004.ino | ADC range, stability, switch states, debounce, optional direction toggle and stop command | UserInterface |
| HTC-005 | Permanent power distribution | Manual procedure | Inspect polarity, fuses, bonding, 24 V and 5 V regulation under load, voltage drop, temperature, USB backfeed prevention | None |
| HTC-006 | Integrated safety circuitry | TestHTC006.ino (monitor only) | Home/limit status and repeatability, emergency stop indication, independent hardware isolation, no automatic restart, guarding and safe access | Safety |
| HTC-007 | Rotary mechanical assembly | TestHTC007.ino | Chuck retention, alignment, runout, tailstock, commanded revolutions, actual RPM, repeatability, loaded operation within established limits | MotorControl |
| HTC-008 | Linear mechanical assembly | TestHTC008.ino | Measure lead, stroke, backlash, homing, travel limits, commanded vs measured displacement, repeatability | MotorControl / Safety |
| HTC-009 | Motor synchronization | TestHTC009.ino | Fractional step ratio, coordinated acceleration and reversal, commanded vs measured travel, cumulative drift, missed steps, timing under UI load | MotorSync / CoilMath |
| HTC-010 | Wire guide, tensioner and spool holder | Manual procedure; optional reuse HTC-007/008 | Retention, wire delivery, guide alignment, insulation protection, adjustable tension, repeatability; measure tension independently | None initially |
| HTC-011 | Complete machine integration | TestHTC011.ino | Startup, parameter validation, dry run, single/multilayer cylindrical winding, retrogressive then progressive crossover winding, stop/restart, fault handling, coil measurements and endurance | All production modules |

## 3. Common software requirements
Use Arduino IDE 2 and C++ initially. Candidate libraries: Wire, Keypad, LiquidCrystal_I2C, suitable step pulse generation library subject to timing verification. Use nonblocking UI and deterministic motion timing. Validate inputs and enforce configured motion limits. Default to stopped at startup and after faults; require explicit start. Report configuration, commanded values, step counts, input states, errors and test identifiers via USB serial and LCD where appropriate. Do not present commanded values as measured values. Safety software only monitors independent hardware safety; never substitute software for emergency stopping.

## 4. Powered motor diagnostic (HTC-003)
Test one secured unloaded motor at a time. First verify protected temporary supply, driver logic interface, winding configuration, current settings, guarding and independent emergency stopping. Proposed 1/8 microstep (1600 pulses/rev); initial RPM 10, 30, 60, 90, 120, subject to validation. Menu selects motor, speed, direction, revolutions, acceleration/deceleration, start/stop and repeated cycles. Measure actual speed, position, torque and temperature externally. Establish limits and test duration before operation. Never connect motors directly to Arduino or 24 V supply; never disconnect energized motor leads.

## 5. Repository layout (planned)
Tests/Hardware/HTC001/TestHTC001.ino and corresponding HTC003, HTC004, HTC006, HTC007, HTC008, HTC009, HTC011 sketch directories. Each HTC001 through HTC011 has a TestProcedure.md. Arduino IDE sketch folder must match sketch basename; use e.g. HTC001/TestHTC001/TestHTC001.ino when implementing. Shared reusable code in Tests/Hardware/Common/ as an Arduino-compatible library or explicitly included sources. Results in Tests/TestResults/. No source files are implemented by this plan.

## 6. Acceptance and traceability
Each procedure shall specify prerequisites, wiring, instruments, steps, expected results, numerical tolerances, actual results and status; link HTC and HT identifiers and applicable requirements. Compile and bench-test sketches before acceptance. Include fault cases and safe recovery. Extend diagnostics for all selected optional hardware and final component inventory. Manual measurements remain mandatory where sensors are absent.

## 7. Revision history
- 0.1: Approved complete diagnostic development plan for HTC-001 through HTC-011.
