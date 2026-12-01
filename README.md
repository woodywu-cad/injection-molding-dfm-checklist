# Injection Molding DFM Checklist

A practical design-for-manufacturability checklist for plastic injection-molded parts, based on 20+ years of mechanical design and tooling experience in consumer and industrial electronics.

Use this before you release a 3D model to a mold maker. Every item here has been learned the expensive way - on real tooling.

> Tip: work through the sections in order. Fixing wall thickness first often solves half of your downstream problems.

## 1. Wall thickness

- [ ] Nominal wall thickness is appropriate for the material (e.g. 2.0-3.0 mm for ABS/PC, 1.2-2.0 mm for small parts).
- [ ] Walls are uniform. Thickness variation is within +/- 10% of nominal.
- [ ] Thick sections are cored out or hollowed - no solid blocks of plastic.
- [ ] Transitions between thick and thin sections are gradual, with radiused steps.
- [ ] No abrupt thickness changes that would create flow restrictions or sink marks.
- [ ] Wall thickness supports the part's structural load case (drop, squeeze, bending).

## 2. Draft angles

- [ ] All walls parallel to the mold opening direction have draft (typically 0.5-1.5 degrees).
- [ ] Textured surfaces have extra draft (add roughly 1 degree per 0.025 mm of texture depth).
- [ ] Deep ribs, bosses, and walls have draft checked at their base and top.
- [ ] Draft direction is consistent with the parting line and mold opening.
- [ ] Cosmetic surfaces have draft verified with the mold maker before texturing.

## 3. Ribs, bosses and gussets

- [ ] Rib thickness is 0.5-0.6 x adjacent wall thickness (never equal to the wall).
- [ ] Rib height is no more than 3 x rib thickness - taller ribs cause filling and ejection issues.
- [ ] Rib spacing is at least 2 x nominal wall thickness.
- [ ] Rib bases have a radius (about 0.25 x wall thickness) to avoid stress concentration.
- [ ] Boss outer diameter is roughly 2-2.5 x screw diameter; boss wall is 0.5-0.6 x nominal wall.
- [ ] Bosses are connected to walls with gussets instead of standing as isolated thick columns.
- [ ] Bosses are cored out where possible; no solid massive boss with a small hole.
- [ ] Self-tapping screw bosses follow the screw supplier's recommended hole size.

## 4. Snap fits and assembling features

- [ ] Cantilever snap strain is within the material limit (check the datasheet - not a guessed number).
- [ ] Snap beam root has a generous fillet radius - sharp corners are the number one cause of cracking.
- [ ] Assembly force and insertion travel are estimated and realistic for a human or an automated line.
- [ ] Snap fit is tolerant of molding variation (worst-case stack-up checked).
- [ ] A disassembly path exists if the product needs repair or service.
- [ ] Snap features will not deform permanently during shipping vibration or drop.

## 5. Gates, flow and weld lines

- [ ] Gate is located at the thickest section so packing is effective.
- [ ] Flow length-to-thickness ratio is reasonable for the material.
- [ ] Weld lines are moved away from high-stress and cosmetic areas.
- [ ] Air traps and vent locations are identified with the mold maker.
- [ ] Gate mark location is acceptable for cosmetic requirements.
- [ ] Runner system and gate type (edge, pin, hot runner) are agreed with the molder.
- [ ] Fill pattern is reviewed by mold flow analysis for large or high-risk parts.

## 6. Sink marks, warpage and appearance

- [ ] No thick section behind a cosmetic surface (classic sink mark generator).
- [ ] Symmetric geometry where possible to reduce warpage.
- [ ] Cooling channels can reach deep cores - no un-coolable hot spots.
- [ ] Cosmetic surfaces are identified on the drawing with a clear finish callout.
- [ ] Parting line and ejector pin marks are located on non-cosmetic faces.
- [ ] Texture or surface finish is compatible with the draft angles listed in section 2.

## 7. Parting line, undercuts and side actions

- [ ] Parting line is on a natural edge and hidden from the main view where possible.
- [ ] No undercuts in the mold opening direction, unless slides or lifters are planned and costed.
- [ ] Shut-off surfaces are designed with adequate angle and strength (no knife-edge steel).
- [ ] Side action space is checked against the mold base and machine size.
- [ ] The part can be ejected reliably - ejector pins land on strong, stiff features.

## 8. Tolerances and drawings

- [ ] Tolerances are assigned only to functional features - not copied across the whole drawing.
- [ ] A clear datum scheme is defined (datum features are real, measurable surfaces).
- [ ] GD&T is used where fit or assembly matters; default tolerances are stated in the title block.
- [ ] Molding shrinkage is accounted for by the mold maker; critical dimensions are called out.
- [ ] Assembly tolerance stack-up is checked across mating parts (worst case, not nominal).
- [ ] Inspection method is defined for every critical-to-quality dimension.

## 9. Material and processing

- [ ] Material is selected for the actual environment: temperature, UV, chemicals, impact.
- [ ] Hygroscopic materials (PC, nylon, ABS blends) have a drying requirement in the spec.
- [ ] Flame-retardant grade is specified if the product is connected to power.
- [ ] Color, texture and finish are defined on the drawing, not left to the molder.
- [ ] Material supplier and grade are confirmed before tooling - substitutions change shrinkage.

## 10. Prototype and validation

- [ ] Function is tested on a prototype (CNC or SLA) before committing to steel.
- [ ] Assembly sequence is validated with real fasteners, cables and mating parts.
- [ ] Drop, vibration and ingress (IP rating) requirements are checked against the enclosure design.
- [ ] A first-article inspection is planned for the first mold trial samples.
- [ ] Lessons from the mold trial are fed back into the model before production release.

---

## About the author

I'm Woody, a mechanical design engineer with 20+ years in injection-molded product development - rugged handhelds, scanners, and industrial electronics, from first sketch to mass production in China.

- DFM review portfolio: https://pro.fiverr.com/s/Zoddodl
- DFM review service: https://pro.fiverr.com/s/43bb3Xl
- 3D CAD & drawing service: https://pro.fiverr.com/s/2pAApAV

If this checklist saved you a tooling revision, feel free to star the repo.
