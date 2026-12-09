# ACWM Electrical Design

Version: 0.1 | Date: 2026-12-08 | Status: Draft

## 1. Power architecture
Protected 120 VAC input to regulated 24 V supply; separately fused motor and logic branches. Independent DC-rated emergency-stop isolation on motor branch; logic remains powered for fault indication. Proposed LRS-350-24 and fixed 5 V 3 A buck; sizing not yet validated.
## 2. Preliminary I/O
D2/D3 rotary STEP/DIR; D4/D5 traverse STEP/DIR; D6–D9 keypad rows; D10–D12 columns; D13 status; A0 optional speed; A1 home; A2 limit; A3 safety status; A4/A5 I2C. D0/D1 serial. Additional I/O requires redesign.
## 3. Enclosure
Separate mains, motor wiring and signal wiring; bonded steel enclosure and door; guarded mains terminals, strain relief, flexible door harness, ventilation. Door LCD/keypad/main switch/E-stop. Proposed 16×12×8 in, verify actual fit.
## 4. Design deliverables
Power schematic, safety circuit, terminal schedule, wiring diagram, connector pinout, protection sizing, grounding and panel cutout drawings. All pending detailed design. Verify driver input interface, motor current settings and USB backfeed prevention. Never apply 24 V directly to Uno. Qualified review before energizing mains.

## References
Requirements.md; HardwareTestPlan.md; HardwareTestConfigurations.md; EngineeringToleranceRegister.md.

## Revision history
| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-08 | Initial engineering draft |
