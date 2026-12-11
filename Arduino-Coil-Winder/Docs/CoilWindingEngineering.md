# ACWM Coil Winding Engineering

Version: 0.4 | Date: 2026-12-11 | Status: Draft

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

## 10. Source-transcribed geometry and gear selection (pp. 68–77)
Source: Coil Winding, Chapter 3, sections 16–18, photographs 2883–2892. Author/edition/year TBD. These formulas supersede the unverified progression convention in section 7, but remain subject to physical validation.
- c = axial winding width between centers of outermost wires; d = former diameter (p68 prose calls it circumference, but p71 defines diameter and equations use pi*d); delta = insulated wire diameter; n = nominal crossovers per turn; q = crossovers per nominal winding cycle; s = axial center spacing; N = bends per edge circumference; r = spindle rotations / cam rotations.
- alpha = atan(pi*d/(n*c)); source range 75–86 degrees, preferred initial 78 degrees. n_target = pi*d/(c*tan(78 degrees)) approximately 2*d/(3*c). Select nearest smaller suitable simple fraction and verify angle.
- s = 1.25*delta (historical empirical factor, configurable); N = n*c/s (nominal estimate); turns per nominal cycle = q/n; y = pi*d/n; w = pi*d*q/n (nominal).
- Reduce n/2 to a/b in lowest terms; q=2*a, nominal cycle turns=b.
- Simon gear ratio r = (2/n)*(1 +/- s/(q*c)); plus progressive (bends advance opposite winding direction), minus retrogressive (advance with winding direction), per pp72,77. The source's denominator is q*c as confirmed by expanded equation p71. Require positive r.
- Electronic cam cycles/spindle turn R=1/r; corrected crossovers n_eff=2/r; L=c*n_eff; K=L*S2/S1; traverse speed magnitude L*RPM/60. Use corrected rather than nominal n for executed motion and actual angle checks. Preserve phase across turns and controlled stops; do not round each cycle independently.
- Example d=25.4 mm, c=5 mm, delta=0.2 mm: n_target approximately 3.38, select n=3, q=6, s=0.25 mm. Progressive r=0.6722222222; retrogressive r=0.6611111111. Example is illustrative, not an approved machine setting.
## 11. Surface pattern library (Fig. 71)
| n | q | Nominal turns/cycle |
|---|---|---|
| 6 | 6 | 1 |
| 5 | 10 | 2 |
| 4 | 4 | 1 |
| 3 | 6 | 2 |
| 2 | 2 | 1 |
| 3/2 | 6 | 4 |
| 4/3 | 4 | 3 |
| 1 | 2 | 2 |
| 2/3 | 2 | 3 |
| 1/2 | 2 | 4 |
| 2/5 | 2 | 5 |
| 1/3 | 2 | 6 |
| 1/4 | 2 | 8 |
| 1/5 | 2 | 10 |
| 1/6 | 2 | 12 |
## 12. Wall patterns and production considerations
Fig. 67: woven layer consists of two wire layers. Fig. 70: integral edge bend count gives spokes; nonintegral count gives spirals. N above is nominal; validate actual closure and bend count using corrected trajectory before promising a wall pattern. Source describes n=2 as tighter packing than n=3/2. Source recommends integral edge bend count and total turns an integral multiple of turns per woven layer for repeatable start/end guide positions. Verify actual corrected phase at taps and finish; do not silently change requested turn count. Measure insulated wire diameter using close-wound 100-turn sample length/100 (p74), or suitable calibrated measurement. Check angle at maximum diameter; fixed ratio increases angle as diameter grows. Avoid changing ratio mid-coil without pattern validation.
## 13. Additional image register
2883 p68 Fig66 geometry; 2884 p69 cycles and spacing; 2885 p70 Fig67 double layer; 2886 p71 Fig68 surface geometry and Simon equation; 2887 p72 Fig69 progression; 2888 p73 Fig70 wall patterns; 2889 p74 production and measurement; 2890 p75 Fig71 pattern library; 2891 p76 ratio selection; 2892 p77 Fig72 gear selection. Binary originals remain in chat, not committed.
## 14. Proposed validation additions
Unit-test all 15 rational patterns and q calculation; verify both ratio signs and reciprocal convention; compare phase progression and actual angle with independent calculations; simulate corrected trajectories and wall closure; test wire spacing, guide alignment, repeatable tap/end positions and acceleration-limited reversals. No firmware changes or physical validation performed.

## 15. Historical appendix nomenclature (pp. 92–93)
Source: user photographs of Coil Winding appendix, pp92–93. Historical symbols are case-sensitive; use descriptive firmware names to avoid collisions with section 7 notation.
| Symbol | Meaning |
|---|---|
| a | s/(q*c); also pi-coil spacing |
| b | n*s/(q*pi*d) |
| c | Cam size, inches |
| d | Dowel diameter, inches |
| e | p/(n*c) |
| l | Winding length |
| n | Crossovers per turn |
| p | Winding pitch, 1/t |
| q | Crossovers per winding cycle |
| r | Driven gear teeth / driver gear teeth |
| s | Axial center spacing of parallel wires |
| t | Turns per inch |
| w | Circumferential distance per winding cycle |
| x | Progression or retrogression along edge, fraction of circumference |
| y | Circumferential distance between crossovers |
| z | Gear or rack tooth count |
| N | Spokes or spirals per circumference (symbol at left margin partly obscured; consistent with earlier pages) |
| P | Inherent machine pitch with 1:1 gearing |
| T | Turns per layer |
| V | Turns per multisection coil section |
| W | Total coil turns |
| beta | Cam follower climb angle |
| gamma | Active cam section angle |
| delta | Overall insulated wire diameter, inches |
| pi | 3.1416 in historical reference |
Gear subscripts distinguish universal cam/driver, progressive driven/driver and two idlers; retain original image for exact subscript verification. Do not assume x has identical meaning in every historical equation without checking context.
Abbreviations: AWG American Wire Gauge; deg degree; dia diameter; in. inch; max maximum; min minimum; rpm revolutions per minute; tan tangent; tpi turns per inch; tpl turns per layer.
## 16. Proposed software naming and units
Use coilWidth (c), formerDiameter (d), wireDiameter (delta), crossoversPerTurn (n), crossoversPerCycle (q), windingPitch (p), gearRatio (r), wireSpacing (s), turnsPerLayer (T), turnsPerSection (V), totalTurns (W), wallPatternCount (N), progressionFraction (x). Distinguish nominal from corrected quantities and initial former diameter from instantaneous winding diameter. Use millimeters internally, optional imperial input/display; convert inches by 25.4 and TPI to pitch in mm by 25.4/TPI. Use language/library pi precision rather than rounded historical constant. Proposed names and unit policy are not implemented. Appendix images remain in conversation; no binary upload.

## References
Requirements.md; HardwareTestPlan.md; HardwareTestConfigurations.md; EngineeringToleranceRegister.md.

## Revision history
| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-08 | Initial engineering draft |
| 0.2 | 2026-12-11 | Historical geometry, guide design, candidate formulas and image register |
| 0.3 | 2026-12-11 | Added pp68–77 source formulas, pattern library, progression and wall geometry |
| 0.4 | 2026-12-11 | Added appendix nomenclature, abbreviations and proposed software variable mapping |
