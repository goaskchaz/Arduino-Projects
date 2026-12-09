# ACWM Coil Winding Engineering

Version: 0.1 | Date: 2026-12-08 | Status: Draft

## 1. Scope
Develop and validate winding mathematics independently of firmware. Modes: single-layer, multilayer, retrogressive universal and progressive universal.
## 2. Variables
S1 = effective spindle steps/rev; S2 = effective traverse steps/mm; L = absolute traverse travel per spindle revolution; K = L*S2/S1 (follower steps per master step). Cylindrical winding uses selected pitch for L. Universal winding uses width times corrected crossovers per revolution, subject to validated definitions.
## 3. Engineering workflow
Specify former diameter, usable width, insulated wire diameter, turns, pitch, tension, crossover pattern and direction. Derive trajectory and reversal behavior; validate units, boundary conditions and feasible acceleration. Use fractional accumulation to avoid cumulative rounding drift.
## 4. Historical research
Review original Simon (1936, 1947) and Watkinson (1961) universal winding articles before transcribing equations. Exact formulas, terminology and empirical spacing factors require source verification; no unverified equations are approved for implementation.
## 5. Validation
Simulate trajectories in Python, compare independent hand calculations, check width and turn count, then wind experimental coils. Measure geometry, placement, crossover pattern and repeatability. Record wire and former specifications and results. All winding algorithms remain unvalidated.

## References
Requirements.md; HardwareTestPlan.md; HardwareTestConfigurations.md; EngineeringToleranceRegister.md.

## Revision history
| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-08 | Initial engineering draft |
