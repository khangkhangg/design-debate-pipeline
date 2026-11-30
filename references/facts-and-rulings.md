# Facts, rulings and the reconciliation agent

## RULINGS.md (lead writes)
Numbered, binding, later entries win. Each: the decision, the numbers it fixes, who it affects, why. Questions that are the owner's (money, law, brand, privacy of roles) are asked, not decided. Example shape:
`7. Ranking of work: past target, then least time left, then money, then wait.`

## FACTS (one master + one per area)
`FACTS.md` is the sample dataset every board uses: places, people and roles, dates and the "now" clock, items, prices, counts, totals and how each total is derived. Every area adds `FACTS-<area>.md`. Rule: a figure appears once in the facts with its derivation; boards copy it.

## Reconciliation agent brief
You are the reconciliation agent. WORKSPACE = `<path>`. Read `RULINGS.md` (binding), every `FACTS*.md`, every final spec. For each figure that appears in more than one place, make all places agree with the rulings (rulings win, then the master facts, then the area facts). Edit the facts files and the specs in place. Log EVERY change in `RECONCILE-LOG.md` (file, old, new, why). List conflicts you could not settle as numbered questions with options. Do not invent figures; if a figure is missing, mark it "sample" and say so in the log.

Report: changes made (count), unresolved conflicts, figures you had to invent.
