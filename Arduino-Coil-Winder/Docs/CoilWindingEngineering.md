# ACWM Coil Winding Engineering

Version: 0.2 | Date: 2026-12-11 | Status: Draft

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

## 6. Historical geometry reference: Coil Winding, Chapter 3
Source: user photographs 2868–2877, pages 43–45 and 49–55 (author, edition and year TBD; pages 46–48 not supplied). Figures 40–41 and 47–53.
- Fig. 40: crossing wire paths, nominal 75–80 degrees to coil axis; slight circumferential progression between adjacent reversals supports mechanical stability. Four changes of direction per turn are termed four crossovers.
- Fig. 41: continuous spindle rotation, geared heart-shaped cam and reciprocating shuttle. Example spindle:cam ratio 2:1. Guide rises as coil grows.
- Page 45: linear displacement versus cam angle; nonlinear sinusoidal cams described as unsuitable for self-supporting coils in general, with limited applications.
- Figs. 47–51: needle, combination eye, button, roller, finger and carbide-tip needle; guide exit geometry, parallel and tangential alignment, wear and light contact pressure are critical.
- Figs. 52–53: increasing diameter changes guide tangency; adjustable pivot geometry is required for substantial radial buildup.
- Pages 53–55: insulation, friction, wire roundness, tension, shuttle speed and motor torque affect winding quality. Historical solvent advice is not adopted.
## 7. Derived candidate geometry formulas (not quoted from source)
Define D instantaneous winding diameter (mm), W one-way axial stroke (mm), n one-way traverses per spindle revolution, R cam cycles per spindle revolution, N spindle RPM. For a single-cycle heart cam n=2R; absolute travel per revolution L=nW. The ideal straight-segment unwrapped-cylinder angle to axis is alpha=atan(pi*D/(n*W)). Thus n=pi*D/(W*tan(alpha)). Traverse speed magnitude v=n*W*N/60 mm/s; follower pulse rate v*S2. Reversal frequency n*N/60 Hz. These are idealized away from reversal zones. Use instantaneous diameter to evaluate angle change; do not automatically vary ratio during winding without validating pattern stability.
For spindle turns t and phase phi in cycles, u= fractional_part(R*t+phi); x=x_min+W*(1-abs(2*u-1)). This triangular electronic cam is a geometric reference, not a physically executable instantaneous reversal. Coordinate spindle and traverse acceleration to preserve phase within validated error limits.
For n near integer m, the signed phase shift per spindle revolution relative to the nominal reversal lattice is n-m in units of one reversal interval; actual progressive/retrogressive sign conventions and spacing formulas require further source verification.
## 8. Proposed geometry and guide tests
Compare ideal triangle and acceleration-limited trajectory; measure crossover count, progression, angle, width, guide contact force, tangency, insulation damage and dropped turns at initial and final diameters. Evaluate passive pivot/spring guide before considering a third powered axis. Establish speed limits from actual traverse reversal capability and wire tension. All tests pending.
## 9. Image register
2868: p43 Fig40; 2869: p44 Fig41; 2870: p45 cam discussion; 2871: p49 Fig47; 2872: p50 Figs48–49; 2873: p51 Figs50–51; 2874: p52 Fig52; 2875: p53 Fig53; 2876: p54 insulation/speed; 2877: p55 production setup. Original images supplied in chat; binary copies not yet committed.

## References
Requirements.md; HardwareTestPlan.md; HardwareTestConfigurations.md; EngineeringToleranceRegister.md.

## Revision history
| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-08 | Initial engineering draft |
| 0.2 | 2026-12-11 | Historical geometry, guide design, candidate formulas and image register |
