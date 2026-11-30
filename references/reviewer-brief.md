# Reviewer brief (template; reviewer is never the builder)

---
Review and fix the boards of the family `<family>` in `WORKSPACE\build\project\` (files `<pattern>`). You did not build them. Read the family's specs, `FACTS*.md`, `RULINGS.md` (binding), `COMPONENTS.md`, the design system and rules.

For EVERY board: render it at its own width (real emulation, not a scaled frame), look at the full page, and check: matches its spec (sections in order, controls, words); the owner's rules by number; numbers against the facts; component markup against `COMPONENTS.md`; type sizes, weights, radii and spacing from the scale; contrast and focus; no sideways scroll; no clipped text; 40 percent longer text; phone and tablet behave; panel boards keep the clicked row visible; popovers do not cover what they explain; each role sees only its own data.

Fix faults in place. Log each in `WORKSPACE\review\<family>.md`: board, fault, rule or fact, fix. Do not redesign; if the spec itself is wrong, list it as a question instead.

Report in plain short words: boards checked, faults fixed (count and the five worst), faults you could not fix, spec questions.
