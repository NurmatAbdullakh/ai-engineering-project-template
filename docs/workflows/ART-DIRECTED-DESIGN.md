# Art-directed design workflow

**Status:** Proposed workflow  
**Owner:** Art Director ([profile](../../.github/agents/art-director.agent.md)); skill: [art-directed-visual-design](../../.github/skills/design/art-directed-visual-design/SKILL.md)  
**Related task:** [TASK-AIWS-009](../tracking/tasks/TASK-AIWS-009-art-director-agent.md)

## When to use
Use this workflow when the product sells **how something looks**: templates, landing pages, campaign pages. Use it whenever a clean, token-driven UI pass is judged «too simple». For flows, forms and design systems, use the UI/UX Designer and [FIGMA_TO_FRONTEND](./FIGMA_TO_FRONTEND.md).

## Flow: one piece per run

| Step | Who | Output | Gate |
|---|---|---|---|
| 1. Choose the piece, audience and feeling; optional references | Product Owner | Short brief | — |
| 2. Licence check, only if outside assets are used | Team Lead | Asset licence register entry | No entry, no use |
| 3. Concept → art → build → self-critique (≤ 3 rounds, every score ≥ 8) | Art Director | Local commit, 2 screenshots, short report | Rubric in the skill |
| 4. Running stand | Team Lead | Stand with the new build | — |
| 5. Review | Product Owner | Approve or give feedback | **PO approval** |
| 6. PR | Team Lead | PR, CI green | **PO merges** |

Add QA or a separate design-critic pass only when the PO asks for it.

After the first piece is approved, treat it as the **reference implementation**. The brief for every later piece points to it, so agents copy its patterns instead of exploring the repository.

## Token economy
- One piece per run, starting from the reference implementation.
- Screenshots at 1x, viewport-sized, JPEG. Desktop only in the final round.
- At most 3 critique rounds. Short reports.
- Expensive reasoning for the concept and the scoring; mechanical fixes may run on a cheaper model.

## Brief template
```
Act as the Art Director (.github/agents/art-director.agent.md) using the skill
.github/skills/design/art-directed-visual-design/SKILL.md.
Piece: <what> — audience: <who> — feeling: <one line>. Data available: <fields>.
Reference implementation: <files or "none">. References (optional): <links>.
Branch: <branch>. Follow the skill's steps, rubric and token budget. Commit locally; do not push.
```
