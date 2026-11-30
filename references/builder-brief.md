# Board builder brief (template)

---
Build every board for the family `<family>`. WORKSPACE = `<path>`. Write ONLY to `WORKSPACE\build\project\` (create it). Never touch the repo, old boards or any published canvas. Publish nothing.

Read first, in order: your specs `specs\<names>`, `specs\FACTS-<area>.md`, `FACTS.md`, `RULINGS.md` (binding), `specs\_cross-<area>.md`, the shell specs (`specs\Shell-*.md`), `COMPONENTS.md` and the component sheet (copy markup, sizes and colours; invent no controls), the design system and rules `<paths>`.

Build every board and state board each spec lists, one self-contained file `<Name>.<ext>` each (default, panel open, empty, loading, error, no access, offline, phone 390, tablet 744, long text, RTL where listed). Same skeleton as the existing boards `<describe or point at one>`. Inline styles, no external assets except the font link. Phone boards are fixed 390 px frames; desktop boards fluid at 1280. Each board's preview height is its measured rendered height. Identical shell on every desktop board per role as the shell spec says.

Rules: first screenful is the role's one decision; one primary button; records are rows; forms and details only in a 480 px side panel on their own board with the clicked row visible; no invented controls; use only the type sizes, weights and radii of the design system; real words from the spec; numbers exactly from the facts; label every value you must invent "sample".

Then: render each board (headless browser or the preview tools, a free port that is not the owner's), look at the screenshots, fix faults, check no sideways scroll and no clipped text. Stop only servers you started, by process.

Report in plain short words: files written, boards, which you looked at and which you only measured, what you could not build, numbers that disagree between spec and facts, every invented value.
