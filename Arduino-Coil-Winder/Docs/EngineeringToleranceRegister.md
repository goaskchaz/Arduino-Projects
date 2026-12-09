# ACWM Engineering Tolerance Register (ETR)
Version: 0.1 | Date: 2026-12-08 | Approved register framework; numerical targets provisional

## 1. Method
Derive limits from manufacturer specifications, functional winding requirements, engineering calculations, historical winding references, experiments and applicable safety requirements. Do not relax safety or functional requirements merely to accommodate hardware. Manufacturer limits and safety requirements override provisional targets.

## 2. Initial register
| ID | Parameter | Configuration | Acceptance target | Measurement | Basis/status |
|---|---|---|---|---|---|
| TOL-001 | 24 V supply | HTC-005 | 22.8–25.2 V | Multimeter under load | Proposed; verify supply and driver ratings |
| TOL-002 | 5 V supply | HTC-005 | 4.75–5.25 V | Multimeter under load | Proposed; verify all component limits |
| TOL-003 | Keypad | HTC-001 | 12/12 keys correct | Diagnostic sketch | Functional |
| TOL-004 | LCD | HTC-001 | 80/80 character positions | Diagnostic patterns | Functional; proposed 20x4 display |
| TOL-005 | Motor speed | HTC-003 | ±2% | Independent tachometer | Proposed |
| TOL-006 | Direction | HTC-003 | 100% correct | Observe defined shaft reference | Functional |
| TOL-007 | Missed full steps | HTC-003/009 | Zero detected | Independent position measurement with adequate resolution | Proposed; commanded counts alone insufficient |
| TOL-008 | Spindle runout | HTC-007 | ≤0.05 mm TIR | Dial indicator | Proposed |
| TOL-009 | Linear position | HTC-008 | ±0.05 mm | Calibrated displacement instrument | Proposed |
| TOL-010 | Linear repeatability | HTC-008 | ±0.025 mm from reference | Repeated measured moves | Proposed |
| TOL-011 | Backlash | HTC-008 | ≤0.05 mm | Indicator during reversal | Proposed |
| TOL-012 | Wire tension variation | HTC-010 | ±10% of selected tension | Force gauge under representative operation | Proposed; nominal tension TBD |
| TOL-013 | Motor temperature | HTC-003 | TBD per manufacturer and measurement location | Temperature instrument | Specification pending |
| TOL-014 | Driver temperature | HTC-003 | TBD per manufacturer | Temperature instrument | Specification pending |
| TOL-015 | Restart after emergency stop | HTC-006/011 | No automatic restart | Independent safety test | Mandatory functional requirement |
| TOL-016 | Wire placement | HTC-009/011 | Candidate ±10% of insulated wire diameter | Measure actual winding geometry | Experimental; validate against coil requirements |
| TOL-017 | Winding resistance/isolation | HTC-002 | TBD per motor specifications | Ohmmeter; appropriate insulation test if specified | Specification pending |
| TOL-018 | Switch and home repeatability | HTC-004/006 | TBD | Repeated input and position measurements | Functional and engineering limits pending |
| TOL-019 | Safety stopping and guarding | HTC-006/011 | TBD by hazard assessment; no unsafe access | Qualified safety verification | Mandatory; not inferred from motor tests |
| TOL-020 | Synchronization and cumulative drift | HTC-009 | TBD by winding geometry | Independent displacement and spindle position measurement | Engineering calculation pending |
| TOL-021 | Final coil geometry | HTC-011 | TBD by coil design | Measure finished coil | Functional requirements pending |

All actual results are pending. Link individual HT/MT/PMT test IDs and applicable requirement IDs in detailed procedures before execution. See [HardwareTestConfigurations.md](HardwareTestConfigurations.md), [HardwareTestPlan.md](HardwareTestPlan.md), [HardwareDiagnosticSoftwarePlan.md](HardwareDiagnosticSoftwarePlan.md) and [Requirements.md](Requirements.md).

## 3. Validation
Record nominal value, limits, instrument identification, calibration, resolution and uncertainty, environmental conditions, speed/load, sample count, raw results, maximum error and repeatability. For initial traverse characterization, command 10 mm and return ten times where safe; measure both directions and repeat across representative speeds, positions and loads. Define repeatability reference and measurement protocol before acceptance. Microstep resolution is not positioning accuracy. Use instruments with uncertainty sufficiently smaller than the tolerance; consider a 4:1 tolerance-to-uncertainty ratio where practical and document decision rules. Results near limits may be inconclusive pending better measurements. Verify wire placement candidate against actual coil quality and smallest intended wire diameter.

## 4. Status and record
TBD, Proposed, Specified, Experimental, Validated, Approved. Record tolerance ID, requirement IDs, test IDs, nominal and limits, basis/source, method, instrument accuracy, measured results, uncertainty, status, reviewer and date. Approval of this register does not approve provisional numerical limits. No tests performed.

## 5. Revision history
- 0.1: Initial register and provisional targets; additional pending entries cover all eleven configurations.
