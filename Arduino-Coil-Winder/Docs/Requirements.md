# Arduino Coil Winding Machine (ACWM)
## System Requirements Specification
Version: 0.1 | Date: 2026-12-07 | Status: Proposed

## 1. Objective
Develop an Arduino-controlled coil winding machine with two synchronized stepper motors, supporting single-layer cylindrical, multi-layer cylindrical, and universal crossover coils.

## 2. Architecture
Arduino controls a dual stepper driver with independent rotary spindle (Motor 1) and linear lead-screw wire guide (Motor 2). Operator inputs are a telephone-style keypad and switches; output is a four-row display. The wire guide and tensioner control wire placement. Emergency stopping must be independent of Arduino software.

## 3. Hardware requirements
| ID | Component | Purpose |
|---|---|---|
| HW-001 | Arduino | Main controller |
| HW-002 | Dual stepper driver | Independent motor control |
| HW-003 | Stepper motor 1 | Rotary spindle |
| HW-004 | Stepper motor 2 | Linear traverse |
| HW-005 | Lead screw | Guide positioning |
| HW-006 | Wire guide | Wire placement |
| HW-007 | Tensioner | Maintain wire tension |
| HW-008 | Telephone-style keypad | Numeric input |
| HW-009 | Four-row display | Menus and status |
| HW-010 | Power switch | Main power |
| HW-011 | Kill switch | Emergency stop |
| HW-012 | Optional toggle | Function TBD; proposed FWD-OFF-REV |
| HW-013 | Home sensor | Proposed linear reference |
| HW-014 | Limit switches | Proposed overtravel protection |
| HW-015 | Encoder | Optional spindle feedback |
| HW-016 | Wire-break sensor | Optional fault detection |
| HW-017 | Potentiometer | Optional speed adjustment |
| HW-018 | Tension sensor | Optional tension monitoring |

## 4. Coil types
- CW-001: Single-layer cylindrical coil: uniform traverse for one layer.
- CW-002: Multi-layer cylindrical coil: successive traverses with reversal at layer boundaries.
- CW-003: Universal crossover coil: synchronized oscillatory traverse with intersecting windings. Pattern geometry and phase relationship TBD.

## 5. Functional requirements
| ID | Requirement |
|---|---|
| RM-001 | The system shall rotate the spindle clockwise. |
| RM-002 | The system shall rotate the spindle counterclockwise. |
| RM-003 | The system shall support adjustable spindle RPM. |
| RM-004 | The system shall count commanded spindle revolutions. |
| RM-005 | The system shall provide controlled acceleration and deceleration. |
| RM-006 | The system shall decelerate before reversing spindle direction. |
| RM-007 | The system shall stop at the specified turn count. |
| LM-001 | The system shall move the guide left and right. |
| LM-002 | The system shall establish a home position. |
| LM-003 | The system shall track commanded guide position. |
| LM-004 | The system shall support adjustable travel limits. |
| LM-005 | The system shall support manual guide positioning. |
| LM-006 | The system shall synchronize guide motion with spindle rotation. |
| LM-007 | The system shall reverse traverse at programmed boundaries. |
| WC-001 | The operator shall select a winding type. |
| WC-002 | The operator shall specify turn count. |
| WC-003 | The operator shall specify winding width. |
| WC-004 | The operator shall specify wire diameter. |
| WC-005 | The operator shall specify layer count where applicable. |
| WC-006 | The operator shall specify winding pitch. |
| WC-007 | The system shall calculate motor synchronization. |
| WC-008 | The system shall support normal pause and resume. |
| WC-009 | The system shall notify the operator of completion. |
| WC-010 | The system shall support configurable crossover patterns. |

## 6. Operator interface
Proposed 20-character by four-row display and 3-column by 4-row keypad. Keys 0–9 enter values or select menus; * cancels or returns; # confirms. Display coil type, turn count, RPM, layer and status as appropriate. Proposed three-position toggle for manual spindle jogging only. Display technology and exact switch assignments remain TBD.

## 7. Coil profile parameters
Coil name, winding type, insulated wire diameter, form diameter, winding width, total turns, layer count, RPM, pitch, direction, starting position and crossover pattern. Optional reusable profiles in nonvolatile storage. Example only: 0.5 mm wire, 25 mm form, 50 mm width, 500 turns, five layers, 60 RPM, 0.5 mm pitch.

## 8. Motion mathematics
For constant-pitch cylindrical winding:
- Linear speed (mm/s) = spindle RPM × winding pitch (mm/rev) / 60.
- Linear motor RPM = spindle RPM × winding pitch / lead screw lead (mm/rev), assuming direct drive.
- Nominal turns per layer ≈ floor(winding width / pitch); actual capacity depends on wire diameter and edge clearance.
- Example: 60 RPM, 0.5 mm pitch, 8 mm lead gives 0.5 mm/s traverse and 3.75 linear motor RPM.
- Synchronize by commanded spindle steps, not independent timing alone. Account for motor steps, microstepping, gearing, acceleration and backlash.
- Universal crossover requires a separate position-versus-spindle-angle model; geometry, traverse ratio and reversal profile TBD.

## 9. Software architecture
Proposed modules (C++ header/source pairs where appropriate):
- CoilWinder.ino: orchestration and state machine.
- Config.h: hardware pins and constants.
- MotorRotary: spindle motion.
- MotorLinear: traverse motion and homing.
- MotionSync: coordinated step generation.
- CoilSingle, CoilMulti, CoilUniversal: winding algorithms.
- KeypadControl, DisplayControl: operator interface.
- SafetyControl: software fault monitoring.
- CoilProfile: configuration and storage.

Use nonblocking motion control and continuously monitor inputs and faults. Keep hardware-dependent code separate from winding mathematics.

## 10. Operating states
POWER ON → INITIALIZE → HOME → READY → WINDING → COMPLETE.
Normal winding may transition to PAUSED and resume. FAULT/E-STOP must be accessible from every state. Recovery requires deliberate operator action and re-establishing position when necessary.

## 11. Safety requirements
| ID | Requirement |
|---|---|
| SF-001 | Emergency stop shall stop hazardous motion independently of Arduino software. |
| SF-002 | The system shall prevent automatic restart after emergency stop. |
| SF-003 | The system shall prevent linear overtravel. |
| SF-004 | The system shall prevent unexpected startup motion. |
| SF-005 | The system shall validate parameters before starting. |
| SF-006 | The machine shall provide appropriate guarding of moving parts. |

Safety circuit, power supply, driver ratings, stopping behavior and guarding must be established before powered motion testing. This document is not a wiring diagram.

## 12. Development roadmap
1. Identify hardware and approve requirements.
2. Establish safety controls and bench-test setup.
3. Develop rotary motor control.
4. Develop linear control, homing and limits.
5. Synchronize both motors.
6. Implement single-layer winding.
7. Implement multi-layer winding.
8. Develop universal crossover algorithm.
9. Develop keypad and display menus.
10. Implement coil profile storage.
11. Integrate and validate safety and fault handling.
12. Complete testing and documentation.

## 13. Proposed documentation
Docs/Requirements.md, Hardware.md, SoftwareDesign.md, WindingAlgorithms.md, Wiring.md, TestPlan.md, UserManual.md; separate Hardware/, Software/, Examples/, and Tests/ directories as needed.

## 14. Collaborative development
Use this specification as the baseline for iterative engineering and AI-assisted code generation. Maintain unique requirement IDs and traceability to code and acceptance tests. Track status as Proposed, Approved, In Development, Implemented, Tested or Deferred. Do not treat proposed design choices as approved without operator confirmation. Develop and test modules incrementally.

## 15. Open decisions
Arduino model; driver model and interface; motor ratings and step angle; lead screw lead, travel and backlash; power supply; display model; keypad model; toggle function; sensor selection; spindle and guide speed limits; winding accuracy and tension targets; crossover geometry; emergency stop circuit; test acceptance tolerances.

All requirements are preliminary. No hardware selection, wiring, or implementation has been validated.
