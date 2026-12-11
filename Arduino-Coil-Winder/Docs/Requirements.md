# Arduino Coil Winding Machine (ACWM)
## System Requirements Specification
Version: 0.10 | Date: 2026-12-11 | Status: Design direction approved; implementation pending

## 1. Objective
Develop an Arduino-controlled coil winding machine with two synchronized stepper motors, supporting single-layer cylindrical, multi-layer cylindrical, and universal crossover coils.

## 2. Architecture
Arduino controls two independent STEP/DIR stepper drivers with independent rotary spindle (Motor 1) and linear lead-screw wire guide (Motor 2). Operator inputs are a telephone-style keypad and switches; output is a four-row display. The wire guide and tensioner control wire placement. Emergency stopping must be independent of Arduino software.

## 3. Hardware requirements
| ID | Component | Purpose |
|---|---|---|
| HW-001 | Arduino | Main controller |
| HW-002 | Two independent STEP/DIR stepper drivers | Independent motor control |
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
- Synchronize by commanded spindle steps, not independent timing alone. Account for motor steps, microstepping, lead screw calibration, acceleration and backlash.
- Universal crossover uses the same synchronization engine with a corrected crossover ratio and reciprocating guide position. Exact geometry, ratio correction and feasible reversal profiles require verification.

## 9. Software architecture
Approved design direction: one common synchronization engine, two stepper motors and three winding algorithms. Electronic cams and electronic gears shall not be used, including virtual cam or gear emulation. Calculate guide position and coordinated motor steps directly from winding geometry and commanded spindle position.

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
| SYNC-011 | The system shall use direct mathematical synchronization of the rotary and linear axes without electronic cams or electronic gears. |

### 16.1 Direct step synchronization
For nominal constant traverse, K = L × S2 / S1, where K is linear steps per rotary step, L is absolute linear travel per spindle revolution (mm), S1 is effective spindle steps per revolution, and S2 is effective guide steps per mm. Direction and reversal are handled separately. Cylindrical winding uses pitch for L; universal winding uses winding width times corrected crossovers per revolution. The ratio describes nominal motion, not instantaneous reversal dynamics. Use a fractional accumulator or equivalent position-based method; schedule pulses within driver and motor limits. Commanded steps do not guarantee actual position if steps are lost.

## 17. Historical research and engineering validation

Reference collection: Adobe Scan Dec 07, 2026.pdf (16 pages), intended repository path References/UniversalCoilWinding.pdf; PDF upload pending.

- A. W. Simon, Winding the Universal Coil, Electronics, October 1936.
- A. W. Simon, Universal Coil Design, Radio, February–March 1947.
- E. Watkinson, Universal Coil Winding, Radio and Electrical Review, March 1961.

Historical cam and gear mechanisms and their equations are reference material only; they are not implementation requirements. Research informs crossover geometry, phase displacement, wire spacing, guide design, tension, and winding stability. Historical empirical starting point: nominal crossovers per revolution n ≤ 2d/(3c), where d is former diameter and c is winding width. Historical spacing factors (Simon approximately 1.25; Watkinson 8/7 under specified wire and guide conditions) are experimental starting points, not mandatory defaults. Verify source equations and definitions before implementation; the scan is imperfect and Watkinson's continuation is missing.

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

## 19. Available hardware inventory and compatibility (2026-12-08)

Source: five operator-supplied photographs and MPJA specification sheets. Inventory does not imply approval for powered operation.

| Existing requirement | Available component | Status |
|---|---|---|
| HW-001 | Arduino Uno R3, ATmega328P-style board | Initial development controller; timing, memory and pin budget to validate |
| HW-003 / HW-004 | Minebea NEMA 23, 23KM-K005-34U, MPJA 35032-MS | Candidate motor; quantity and axis assignment TBD |
| HW-008 | MPJA 32340-SW metal 3x4 matrix keypad | Selected for initial development |
| HW-002 | MPJA 30292-MP L293D Arduino motor shield | Inventory only; not approved for rated-current operation with listed motor |
| HW-019 | Arduino screw shield expansion board | Available terminal breakout; pin continuity and stacking compatibility TBD |

### 19.1 Motor specifications
MPJA 35032-MS sheet: Minebea 23KM-K005-34U, NEMA 23, 5 VDC, 1.5 A, 3.45 ohms, 2.4 mH, 1.8 degrees per full step (200 steps/revolution), 760 mNm holding torque, six leads, described as four-phase unipolar. Shaft diameter 6.35 mm; nominal shaft length 19 mm in description and 20 mm in drawing. Body approximately 56.4 mm square, 54 mm maximum length in drawing. Mounting hole spacing 47.14 mm, four 5.08 mm through holes. Verify actual dimensions and winding ratings before fabrication or driver configuration.

Winding groups: leads 1-2-3 (center tap 2), 4-5-6 (center tap 5). Bipolar series uses outer leads 1/3 and 4/6, with center taps separately insulated; half-coil and unipolar alternatives shown in supplier sheet. Verify connector numbering and continuity with power disconnected. Current setting depends on winding configuration and driver rating conventions; do not assume the listed 1.5 A applies unchanged to full-series operation.

### 19.2 Keypad
MPJA 32340-SW: heavy-duty metal 12-button telephone-style matrix, 7 connections, contact rating 200 mA maximum at 24 VDC, contact resistance 200 ohms maximum, approximate actuation force 100 g. Use low-voltage logic scanning.
| Matrix signal | Keypad connector pin | Keys |
|---|---|---|
| Row 1 | 4 | 1,2,3 |
| Row 2 | 2 | 4,5,6 |
| Row 3 | 1 | 7,8,9 |
| Row 4 | 6 | *,0,# |
| Column 1 | 3 | 1,4,7,* |
| Column 2 | 7 | 2,5,8,0 |
| Column 3 | 5 | 3,6,9,# |

Arduino pin assignments TBD.

### 19.3 Existing motor shield
MPJA 30292-MP: L293D H-bridge shield, 5 V logic, external motor supply 4.5–15 V per sheet, 0.6 A per bridge, supports two bipolar or unipolar steppers. Supplier references legacy Adafruit Motor Shield library. The listed motor current exceeds shield continuous bridge rating. Do not connect these motors for rated-current operation using this shield. Select appropriately rated current-regulated step/direction drivers after confirming winding configuration and supply requirements. The shield's legacy interface differs from step/direction drivers. Separate motor and logic branches from one main supply shall be used as described in Section 21.

### 19.4 Controller and terminal breakout
Arduino Uno R3 is the initial controller (ATmega328P architecture, 16 MHz, 32 KB flash, 2 KB SRAM, nominal 5 V logic). Verify board identity and available resources. Screw shield exposes Arduino digital, analog, power and ground terminals; it does not add GPIO or motor drive capability. Verify pin mapping and electrical continuity before use. A 3x4 keypad requires seven GPIO if directly connected; reserve I2C pins for a compatible display if selected. Prepare a pin allocation table including drivers, keypad, display, limits, homing and safety status before wiring.

### 19.5 Hardware validation requirements
| ID | Requirement |
|---|---|
| HW-019 | Provide a suitable terminal breakout or equivalent secure wiring connections. |
| HW-020 | Motor drivers shall be rated for the selected winding configuration, current, supply voltage and thermal conditions. |
| HW-021 | Verify motor winding continuity, connector pinout and driver current settings before powered testing. |
| HW-022 | Verify controller GPIO, memory and pulse timing capacity for simultaneous motion and operator interface. |

Open items: motor quantity and axis assignment, driver replacement selection, lead screw lead and travel, power supply, LCD model, safety circuit, sensors, pin allocation and achievable motor speed/torque. No wiring or powered operation has been validated.

## 20. Rotary and linear mechanical assemblies (2026-12-08)

Source: four operator-supplied photographs. Available assemblies are recorded; dimensions and performance are not yet validated.

### 20.1 Rotary axis (Motor 1)
Available spindle assembly includes a stepper motor, slotted mounting bracket, direct shaft connection, three-jaw drill chuck, aluminum extrusion base and adjustable pointed tailstock center. Motor appears consistent with the previously documented Minebea NEMA 23; confirm nameplate and axis assignment. Chuck capacity, usable former length, alignment, runout, bearing support and safe speed remain TBD.

### 20.2 Linear axis (Motor 2)
Available linear actuator includes aluminum extrusion, lead screw, end support, moving carriage with mounting holes, motor mounting plate and direct shaft coupling. Carriage is intended to carry the wire guide; tensioner location remains a design option. Measure actual screw lead (travel per revolution), usable stroke, backlash, carriage play and feasible reversal speed.

Motor label: 57H56H3004A2; 1.8 degrees/full step (200 full steps/revolution); 3.0 A; identification number 20210319. Four-wire bipolar configuration; apparent NEMA 23 frame to verify. Voltage, resistance, inductance, torque and exact driver current convention remain TBD.

| Motor terminal | Wire color |
|---|---|
| A+ | Red |
| A- | Green |
| B+ | Yellow |
| B- | Blue |

Verify winding pairs with power disconnected. Existing L293D shield (0.6 A/bridge) is not approved for either motor at rated current. Select appropriately rated current-regulated drivers independently for each motor; a common driver model may be considered if adjustable across both required current ranges.

### 20.3 Mechanical requirements
| ID | Requirement |
|---|---|
| HW-023 | Provide a rotary chuck and adjustable tailstock or equivalent support for coil formers; verify alignment and secure retention. |
| HW-024 | Provide a lead screw carriage for mounting and positioning the wire guide. |
| HW-025 | Measure and calibrate actual linear travel per screw revolution, usable stroke and backlash before synchronized winding. |
| HW-026 | Verify spindle runout, carriage play, mechanical clearances and achievable motion limits before powered winding. |

The two photographed assemblies are available for prototype development. Final motor identity for the rotary axis, driver selection, power supply, lead screw specifications, guide and tensioner design, guarding, homing and limit switches remain open. No photographs uploaded to GitHub; specifications only.

## 21. Simplified power distribution and controller architecture (approved baseline)

Apply KISS: one main 24 VDC supply, two identical independently configured current-regulated drivers, one regulated 5 V converter, centralized fused distribution, and independent hardware emergency stopping. Retain the existing Uno R3 and screw shield for signal wiring; exclude the L293D motor shield.

| ID | Requirement |
|---|---|
| HW-027 | Retain the Arduino Uno R3 as the initial controller; validate timing, memory and GPIO capacity. |
| HW-028 | Use two independent STEP/DIR current-regulated drivers; Leadshine DM542E is the baseline candidate, subject to winding current and signal compatibility verification. |
| HW-029 | Use one main 24 VDC supply; 6 A (144 W) is preliminary pending load and transient validation. |
| HW-030 | Provide a regulated 24 VDC to 5 VDC buck converter for the Arduino via its USB power input and compatible logic devices; prevent backfeeding during programming. |
| HW-031 | Provide centralized positive and return terminal buses with appropriately protected outgoing branches and a fused main power switch. |
| HW-032 | Provide an independent hardware emergency stop and appropriately DC-rated motor power isolation contactor; keep logic power available for fault indication. |
| HW-033 | Verify grounding, protective earth, conductor and fuse ratings, supply transient behavior, stopping performance and restart prevention before powered operation. |
| SW-009 | Use timer-based or equivalent deterministic coordinated pulse generation. |
| SW-010 | Maintain synchronization while servicing keypad and display operations. |
| SW-011 | Measure maximum reliable synchronized motor speed during prototype testing. |

Functional distribution: 120 VAC input → fused main switch → 24 VDC supply → fused distribution. Motor branch → emergency-stop isolation → separately protected driver branches → motors. Logic branch → buck converter → regulated 5 V USB power for Uno and compatible LCD/logic. Provide appropriate return conductors and protective earth. Never connect 24 V directly to the Uno or motor windings. No custom power distribution PCB or additional power shield is required.

Initial microstepping candidate: 1/8 (1600 pulses/revolution for each 200-step motor). Driver current settings, exact driver revision, logic interface, converter rating, branch protection and emergency stop implementation remain subject to validation. Motor power isolation alone is not proof of safe stopping; evaluate inertia, stored energy and required stopping behavior. This is a functional architecture, not a wiring diagram.

## 22. Electrical enclosure and operator panel (approved baseline)

Use one centralized grounded steel electrical enclosure with hinged door and removable mounting plate, combining power distribution, motor drivers, Arduino and operator interface. Preliminary enclosure size: 16 × 12 × 8 inches; verify actual component dimensions, door depth, wiring bend radii, electrical clearances and thermal performance before purchase.

| ID | Requirement |
|---|---|
| HW-034 | Contain all control and power distribution electronics within a single electrical enclosure. |
| HW-035 | Mount the keypad, four-row display, main power switch, emergency stop and optional speed control on the enclosure door, subject to safe wiring and accessibility. |
| HW-036 | Provide a removable internal mounting plate. |
| HW-037 | Provide adequate ventilation and heat dissipation consistent with environmental protection and component ratings. |
| HW-038 | Separate mains, motor power and low-voltage control wiring. |
| HW-039 | Provide secure external connections, strain relief, protective earth bonding of enclosure and door, and protection against accidental contact with mains terminals. |
| HW-040 | Provide accessible Arduino USB programming connections without exposing live mains wiring or backfeeding power. |

### 22.1 Proposed internal arrangement
Mount the 24 V supply, fused distribution and motor isolation contactor in the power section; mount both DM542E driver candidates with manufacturer-required orientation and cooling clearance. Locate the buck converter and Arduino/screw shield in the low-voltage control section. Use terminal blocks, cable glands and wiring ducts as needed. Keep door wiring flexible, secured and protected.

### 22.2 Proposed external connection designations
| ID | Connection |
|---|---|
| J1 | 120 VAC power input |
| J2 | Motor 1 — rotary spindle |
| J3 | Motor 2 — linear traverse |
| J4 | Home and limit switches |
| J5 | Optional future sensors |
| J6 | Arduino USB programming access |

Connection designations are provisional; connector types, ratings, enclosure protection rating, ventilation method and exact layout remain TBD. Motor connections must not be disconnected while drivers are energized. The enclosure is not a substitute for guarding moving mechanical parts. Verify emergency stop accessibility and electrical safety before powered operation.

## 23. Mechanical work area and machine base (approved baseline)

Provide a modular benchtop winding station with a rigid common mechanical base, existing rotary spindle and adjustable tailstock, linear traverse, wire guide, spool holder, mechanical tensioner and transparent guarding. The electrical enclosure may be secured to the base or separately to the workbench, with controls and emergency stop accessible outside the guarded area. A dedicated stand is optional; secure the machine to a stable supporting surface.

| ID | Requirement |
|---|---|
| HW-041 | Provide a rigid common machine base. |
| HW-042 | Provide adjustable mounting of mechanical assemblies. |
| HW-043 | Maintain alignment between rotary spindle, tailstock and linear traverse. |
| HW-044 | Provide an interchangeable wire spool holder. |
| HW-045 | Provide adjustable mechanical wire tension control. |
| HW-046 | Provide a wire guide that minimizes insulation damage. |
| HW-047 | Provide transparent guarding of hazardous moving components; evaluate interlocking and containment requirements. |
| HW-048 | Provide unobstructed access for coil installation and removal when safely stopped. |
| HW-049 | Secure the electrical enclosure to the machine base or workbench, with accessible controls outside the guarded area. |
| HW-050 | Provide organized and protected cable routing. |
| HW-051 | A dedicated machine stand is optional; operation on a suitable existing workbench shall be supported. |

Preliminary base concept: 36 × 24 inches using 40 × 40 mm aluminum extrusion. Dimensions and materials are provisional pending measurement of existing assemblies, maximum coil length and diameter, traverse stroke, guard clearance, rigidity and stability. Use adjustable mechanical tensioning without additional electronics as the initial approach. Normal operation is intended to require only an external AC power connection. Guard design and safe access must be validated before powered operation.

## 24. Hardware testing and acceptance (approved baseline)

Maintain a separate [Hardware Component Test Plan](HardwareTestPlan.md) with component test IDs, traceability, diagnostic sketches and recorded results.

| ID | Requirement |
|---|---|
| TEST-001 | Test each hardware component independently. |
| TEST-002 | Establish acceptance criteria before testing. |
| TEST-003 | Develop reusable hardware diagnostic programs. |
| TEST-004 | Record all test results. |
| TEST-005 | Correct and retest failed components. |
| TEST-006 | Maintain traceability between requirements and tests. |
| TEST-007 | Complete subsystem testing before system integration. |
| TEST-008 | Version-control test procedures and diagnostic programs. |
| TEST-009 | Validate electrical and mechanical safety before powered motion testing. |

## 25. Revision history
- 0.1 (2026-12-07): Initial requirements.
- 0.2 (2026-12-07): Approved simplified direct motor synchronization architecture, common winding engine, SYNC-001 through SYNC-010, retrogressive-first development, and historical research validation plan. Hardware and exact universal winding equations remain pending.
- 0.3 (2026-12-07): Approved C++/Arduino and Python 3 development languages, SW-001 through SW-008, initial development environment, proposed source organization and candidate libraries.
- 0.4 (2026-12-08): Recorded available hardware and keypad pinout, identified motor shield current incompatibility, and added HW-019 through HW-022. Final driver selection and hardware validation remain pending.
- 0.5 (2026-12-08): Added rotary spindle and linear actuator assemblies, Motor 2 nameplate and wiring, and HW-023 through HW-026. Mechanical calibration and driver selection pending.

- 0.6 (2026-12-08): Adopted simplified single-supply power distribution baseline, retained Uno R3, selected DM542E as baseline driver candidate, and added HW-027 through HW-033 and SW-009 through SW-011. Electrical ratings and safety implementation remain pending validation.

- 0.7 (2026-12-08): Adopted single electrical enclosure and integrated operator panel; added HW-034 through HW-040 and proposed external connection designations. Enclosure dimensions and detailed layout remain preliminary.

- 0.8 (2026-12-08): Approved mechanical work area and machine base, HW-041 through HW-051, optional dedicated stand and flexible enclosure mounting. Dimensions and guarding details remain preliminary.

- 0.9 (2026-12-08): Approved hardware testing framework, TEST-001 through TEST-009, and separate HardwareTestPlan.md v0.1. Detailed procedures, tolerances and execution pending.

- 0.10 (2026-12-11): Explicitly excluded electronic cams and gears, including virtual emulation; added SYNC-011 and retained direct mathematical motor synchronization. Historical mechanisms remain reference material only.
