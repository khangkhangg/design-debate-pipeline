# Cross-check briefs (two agents)

## A. Numbers across families
WORKSPACE = `<path>`. Read `FACTS*.md` and `RULINGS.md`. Open every board in `build\project\`. For every figure (money, counts, totals, percentages, times, dates, names, rooms or items, roles of people, statuses), check it against the facts and against the same figure on every other family's boards. Fix each mismatch on the boards (the facts win; rulings win over facts). Log `WORKSPACE\crosscheck\numbers.md`: figure, where found, expected, fix. List mismatches you could not settle as questions. Report counts and the ten worst.

## B. Shells and tokens
WORKSPACE = `<path>`. Read the shell specs, `COMPONENTS.md`, the design system and token files. Across every board in `build\project\` check: the same sidebar, header, tabs, rail and bottom bar per role and width, with the menu items per role as the shell spec says; the same spacing, radii, type sizes and weights, colours (status colours never from the brand), icon set, and component markup; no per-board CSS that drifts from the component sheet. Fix drift on the boards. Log `WORKSPACE\crosscheck\shell-tokens.md`: board, drift, fix. List spec conflicts as questions. Report counts and the ten worst.

## After both
The lead takes full-page screenshots personally (see the skill's Phase 8) and sends faults back. The cross-checkers' reports are claims, not proof.
