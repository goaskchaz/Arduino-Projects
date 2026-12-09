# ACWM Software Development Plan

Version: 0.1 | Date: 2026-12-08 | Status: Draft

## 1. Scope
Arduino C++ firmware and Python 3 simulation; Arduino IDE 2 initially. Keep common modules reusable across diagnostics and production.
## 2. Work packages
| ID | Package | Exit criterion |
|---|---|---|
| SWD-01 | Diagnostics | Hardware tests recorded |
| SWD-02 | Motor control | Independent motion verified |
| SWD-03 | Synchronization | Ratio and drift verified |
| SWD-04 | Winding algorithms | Single-layer, multilayer, retrogressive, progressive validated |
| SWD-05 | UI | Input validation and operating menus tested |
| SWD-06 | Safety and faults | Safe startup, stop and deliberate recovery tested |
| SWD-07 | Simulation | Reference calculations and trajectories tested |
## 3. Modules
CoilWinder.ino, Config.h, MotorControl, MotorSync, CoilMath, UserInterface, Safety; Simulation/CoilSimulator.py and CoilMathTest.py. Reuse diagnostic modules per HardwareDiagnosticSoftwarePlan.md.
## 4. Development rules
Nonblocking UI; deterministic step timing; fractional step accumulation; coordinated acceleration and reversal; distinguish commanded from measured position. Implement safety and basic UI throughout. Validate parameters before motion. EEPROM recipes optional, subject to memory budget and write endurance.
## 5. Workflow
Requirements → design → implementation → unit test → hardware test → review → versioned commit. Record test evidence and unresolved defects. No production firmware implemented yet.

## References
Requirements.md; HardwareTestPlan.md; HardwareTestConfigurations.md; EngineeringToleranceRegister.md.

## Revision history
| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-08 | Initial engineering draft |
