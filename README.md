# design-debate-pipeline

An agent skill for Claude Code. It designs and mocks up a whole app, an area of an app or a new feature with parallel AI agents. Designer agents write specs, critic agents attack them, and the owner rules on open disputes. Builders then make the boards, separate reviewers check them, and the lead looks at the screenshots before anything is published. It works in any project, because it first finds the project's own design system, personas and app.

## When to use it

Use it when you ask to design, redesign, mock up or critically review many screens, a whole app or a new feature area. It also starts from phrases such as "design debate", "designer and critic", "mockup pipeline" and "do it like last time for every screen".

## How the process runs

Roles:

- Lead: the main session. It owns the workspace, the rulings, the facts and the final screenshot review.
- Designer: one per section. It studies the live app, researches competitors and writes specs.
- Critic: one per section, a different agent from the designer. It attacks every spec line with evidence.
- Builder: one per board family. It builds boards from the final specs only.
- Reviewer: one per family, never the builder. It checks and fixes the boards.
- Cross-checkers: two agents. One checks numbers across families. The other checks shells, tokens and components.
- Implementers: build the approved boards for real, test first, in parallel worktrees.
- Owner: you. The lead sends you any dispute it cannot settle from evidence.

Phases:

1. Phase 0: the lead sets up the workspace and reads the project's design system, personas and components.
2. Phase 1: designers write specs, one per screen.
3. Phase 2: critics object to every spec line.
4. Phase 3: designers answer each objection with ACCEPT, REJECT or COUNTER, for 2 or sometimes 3 rounds.
5. Phase 4: the lead rules on open disputes and a reconciliation agent rebuilds the facts so numbers agree.
6. Phase 5: builders build every board and state board.
7. Phase 6: reviewers check the boards and fix faults.
8. Phase 7: the two cross-checkers compare numbers, shells and tokens.
9. Phase 8: the lead takes and reads screenshots of the boards. This step is never skipped.
10. Phase 9: the lead writes an implementation plan, and implementers build the approved boards.

The templates for each agent brief are in `references/`.

## Install in Claude Code

Option 1, from the zip:

1. Download `design-debate-pipeline.zip` from this repository.
2. Unzip it into `~/.claude/skills/`, so that `~/.claude/skills/design-debate-pipeline/SKILL.md` exists.

Option 2, with git:

```
git clone https://github.com/khangkhangg/design-debate-pipeline ~/.claude/skills/design-debate-pipeline
```
