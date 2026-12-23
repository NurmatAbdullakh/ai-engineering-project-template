---
id: TASK-AIWS-009
title: Art Director agent, art-directed design skill and workflow
feature: agent-operating-model
status: IN_REVIEW
priority: MEDIUM
assignee: TEAM_LEAD
sprint: SPRINT-001
estimate: 1
start_date: 2026-12-23
due_date:
depends_on: []
labels: [agents, skills, workflow, design]
---

## Objective
Add a reusable Art Director role for products that sell how something looks. It covers concept, original art, build and a scored screenshot self-critique, with a token budget. The role comes from the Astron Digital Invitations botanical v2 template, which the PO approved after the plain first pass was rejected.

## Acceptance criteria
- [x] `.github/agents/art-director.agent.md`: role, boundaries, handback.
- [x] `.github/skills/design/art-directed-visual-design/SKILL.md`: steps, rubric, token budget, screenshot command, rules.
- [x] `docs/workflows/ART-DIRECTED-DESIGN.md`: when to use it, flow with PO gates, token economy, brief template.
- [x] Agent index, skills index, AGENT_ROLES and AGENT_SKILL_MATRIX updated.

## Handoff
- Owner: Team Lead → Product Owner.
- Evidence: `npm run -s validate`.
- Next step: PO review and merge.
