# Arduino Coil Winding Machine (ACWM)
## System Requirements Specification
Version: 0.3 | Date: 2026-12-07 | Status: Design direction approved; implementation pending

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
- CW-003: Universal crossover coil: synchronized oscillatory traverse with intersecting windings. Support progressive and retrogressive patterns with configurable spacing; exact geometry and phase equations require verification.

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
- Universal crossover uses the same synchronization engine with a corrected crossover ratio and reciprocating guide position. Exact geometry, ratio correction and feasible reversal profiles require verification.

## 9. Software architecture
Approved design direction: one common synchronization engine, two stepper motors and three winding algorithms. Separate electronic gear and cam modules are not required.

Proposed minimal implementation (C++ header/source pairs as appropriate):
- CoilWinder.ino: orchestration and state machine.
- MotorControl: both motor axes, homing and limits.
- MotorSync: coordinated step generation and position tracking.
- CoilMath: winding parameters and three winding algorithms.
- UserInterface: keypad and four-row display.
- Safety: software fault monitoring; independent hardware emergency stop remains mandatory.

Use nonblocking motion control and continuously monitor inputs and faults. Keep hardware-dependent code separate from winding mathematics. File names and internal organization may evolve.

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
8. Develop retrogressive universal winding first, then progressive winding.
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

The simplified architecture and synchronization requirements are approved as the design direction. Other preliminary choices remain subject to validation. No hardware selection, wiring, or implementation has been validated.

## 16. Motor synchronization requirements (approved design direction)

| ID | Requirement |
|---|---|
| SYNC-001 | The rotary spindle shall serve as the master axis. |
| SYNC-002 | The linear axis shall follow a calculated relationship to commanded spindle position. |
| SYNC-003 | Fractional step ratios shall be supported without cumulative rounding drift. |
| SYNC-004 | The guide shall reverse at calculated winding boundaries using physically achievable motion profiles. |
| SYNC-005 | Universal winding shall support corrected crossover ratios to avoid direct overlap of successive patterns. |
| SYNC-006 | Synchronization shall be maintained during coordinated acceleration and deceleration. |
| SYNC-007 | All three winding types shall use a common synchronization engine. |
| SYNC-008 | Progressive and retrogressive universal winding shall be supported; retrogressive winding shall be developed first. |
| SYNC-009 | Wire spacing shall be configurable. |
| SYNC-010 | The system shall prevent movement beyond established travel limits. |

### 16.1 Direct step synchronization
For nominal constant traverse, K = L × S2 / S1, where K is linear steps per rotary step, L is absolute linear travel per spindle revolution (mm), S1 is effective spindle steps per revolution, and S2 is effective guide steps per mm. Direction and reversal are handled separately. Cylindrical winding uses pitch for L; universal winding uses winding width times corrected crossovers per revolution. The ratio describes nominal motion, not instantaneous reversal dynamics. Use a fractional accumulator or equivalent position-based method; schedule pulses within driver and motor limits. Commanded steps do not guarantee actual position if steps are lost.

## 17. Historical research and engineering validation

Reference collection: Adobe Scan Dec 07, 2026.pdf (16 pages), intended repository path References/UniversalCoilWinding.pdf; PDF upload pending.

- A. W. Simon, Winding the Universal Coil, Electronics, October 1936.
- A. W. Simon, Universal Coil Design, Radio, February–March 1947.
- E. Watkinson, Universal Coil Winding, Radio and Electrical Review, March 1961.

Research informs crossover geometry, phase displacement, wire spacing, guide design, tension, and winding stability. Historical empirical starting point: nominal crossovers per revolution n ≤ 2d/(3c), where d is former diameter and c is winding width. Historical spacing factors (Simon approximately 1.25; Watkinson 8/7 under specified wire and guide conditions) are experimental starting points, not mandatory defaults. Verify source equations and definitions before implementation; the scan is imperfect and Watkinson's continuation is missing.

Engineering validation shall address guide lateral play and backlash, wire tension, insulation protection, feasible reversal speeds, missed steps, pattern consistency, and winding stability as diameter increases. Regular spokes may be used as a diagnostic for patterns designed to produce them. Exact tolerances, spacing defaults, and feedback requirements remain open.

## 18. Programming languages, standards and development tools

| ID | Requirement |
|---|---|
| SW-001 | Embedded machine control shall use C++ with the Arduino framework. |
| SW-002 | Engineering calculations, simulation and supporting validation shall use Python 3. |
| SW-003 | Software shall be modular, using object-oriented design where useful and avoiding unnecessary complexity. |
| SW-004 | Motor control shall use nonblocking, coordinated step generation with timing expressed in microseconds where appropriate. |
| SW-005 | Internal linear measurements shall use metric units (mm); rotary position shall use step counts and revolutions. |
| SW-006 | Hardware-dependent code shall remain separate from winding mathematics. |
| SW-007 | Source code and documentation shall be version controlled in GitHub; project documentation shall use Markdown. |
| SW-008 | Mathematical functions shall validate inputs and be tested before use in powered winding operations. |

### 18.1 Development environment
Start with Arduino IDE 2 for compiling, uploading and bench testing. Visual Studio Code and PlatformIO are optional as complexity increases. Python 3 and Matplotlib are the preferred supporting tools for engineering calculations and winding visualization.

### 18.2 Proposed source organization
- Software/CoilWinder/CoilWinder.ino
- Software/CoilWinder/Config.h
- Software/CoilWinder/MotorControl.h and MotorControl.cpp
- Software/CoilWinder/MotorSync.h and MotorSync.cpp
- Software/CoilWinder/CoilMath.h and CoilMath.cpp
- Software/CoilWinder/UserInterface.h and UserInterface.cpp
- Software/CoilWinder/Safety.h and Safety.cpp
- Simulation/CoilSimulator.py
- Simulation/CoilMathTest.py

File names and internal class boundaries are provisional. The embedded controller shall not depend on Python at runtime.

### 18.3 Candidate libraries
AccelStepper for independent motor testing; FastAccelStepper for higher-performance step generation on supported boards; Keypad for keypad input; LiquidCrystal_I2C for compatible displays; EEPROM or board-supported nonvolatile storage for configuration. These are candidates, not mandated dependencies. Verify compatibility, timing, memory and coordinated motion behavior after selecting hardware. A dedicated synchronization routine may be necessary. Exact C++ standard, board and library versions remain open.

## 19. Revision history
- 0.1 (2026-12-07): Initial requirements.
- 0.2 (2026-12-07): Approved simplified direct motor synchronization architecture, common winding engine, SYNC-001 through SYNC-010, retrogressive-first development, and historical research validation plan. Hardware and exact universal winding equations remain pending.
- 0.3 (2026-12-07): Approved C++/Arduino and Python 3 development languages, SW-001 through SW-008, initial development environment, proposed source organization and candidate libraries.
