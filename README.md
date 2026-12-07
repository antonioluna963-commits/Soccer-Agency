# CS4680 Prompt Engineering: Soccer Marketing Agency

## Project overview

This project uses role-based AI agents to plan and improve a marketing campaign for Pickup FC, a website for finding, creating, and joining local pickup soccer games. The campaign aims to attract players in Monrovia, California.

The project compares a single-agent baseline with a final campaign developed through research, writing, review, and revision.

## Purpose

The project demonstrates how clear role prompts and shared task files can organize a multi-step writing project. It also compares the resulting campaign documents. The comparison evaluates the writing and planning in the documents; it does not measure actual marketing performance.

## Technologies and tools

- **Codex and Antigravity in Herdr:** Used in separate agent sessions during the project. Agents were manually activated. They communicated their work through shared task files and Markdown deliverables; the workflow was not fully automated.
- **Markdown:** Used for agent instructions, task assignments, handoff notes, research, campaigns, reviews, comparison results, and project documentation.

## Agent roles

1. **Coordinator** — Creates assignments, tracks task status, and directs the handoffs between the other roles.
2. **Researcher** — Identifies likely audiences and recommends suitable local marketing strategies.
3. **Writer** — Creates the campaign from the research and revises it in response to reviewer feedback.
4. **Reviewer** — Checks the campaign against the brief and research, gives actionable feedback, and reviews revisions for approval.

The role instructions are in `agents/`. Codex was used in the coordination workflow, and Antigravity provided independent review and follow-up approval. Herdr sessions were manually activated; shared files carried the assignments, feedback, and deliverables between sessions.

## Shared-file handoffs and review process

Task files in `tasks/` give each role its inputs, expected output, and handoff information. Deliverables are saved in `output/`, so the next session can read them directly. This creates a reviewable file-based workflow, but does not automatically start agents or move work between sessions.

The campaign process was:

1. The Coordinator assigned audience and strategy research.
2. The Researcher saved findings in `output/campaign-research.md`.
3. The Writer created the initial campaign in `output/pickup-fc-campaign.md`.
4. The Reviewer provided requested changes in `output/campaign-review.md`.
5. The Writer saved the first revision as `output/pickup-fc-campaign-revised.md`; the Reviewer approved it in `output/campaign-final-review.md`.
6. Antigravity independently reviewed that revision in `output/antigravity-review.md` and suggested four non-blocking improvements.
7. The Writer saved a further version as `output/pickup-fc-campaign-final.md`, preserving the earlier campaign versions. Antigravity verified the four changes and approved it in `output/antigravity-final-review.md`.

The final edits clarified that channel tracking links lead to the same landing page, made Post 1 speak to solo players, aligned repeat-attendance tracking across the strategy and schedule, and added a check of the platform's minimum age and youth-oversight policy.

## Project structure

```text
.
├── README.md
├── agents/                         # Role instructions
├── baseline/
│   └── single-agent-campaign.md    # Single-agent comparison baseline
├── tasks/                          # Role assignments and handoffs
└── output/
    ├── antigravity-final-review.md
    ├── antigravity-review.md
    ├── campaign-final-review.md
    ├── campaign-research.md
    ├── campaign-review.md
    ├── comparison.md
    ├── final-summary.md
    ├── pickup-fc-campaign-final.md  # Final approved version
    ├── pickup-fc-campaign-revised.md
    └── pickup-fc-campaign.md        # Original multi-agent draft
```

## How to run or repeat the workflow

This project is a file-based process, not a program with a build command.

1. Read the relevant role prompt in `agents/`.
2. Create a task file in `tasks/` with the request, inputs, output path, and status.
3. Manually activate the appropriate Codex or Antigravity session in Herdr and provide its role prompt and task file.
4. Have the agent read the linked files, save its work in `output/`, and record its handoff in the task file.
5. Manually activate the next agent and point it to the new shared deliverable. Continue through research, draft, review, revision, and final review.
6. Update task statuses only when the corresponding deliverable and handoff are complete.

The file sharing supports collaboration across sessions, but task activation and coordination remain manual.

## Single-agent and multi-agent results

The comparison uses six 1–10 criteria, for a maximum of 60 points. See `output/comparison.md` for the scoring explanations.

| Criterion | Single-agent baseline | Final multi-agent campaign |
|---|---:|---:|
| Accuracy | 9 | 9 |
| Creativity | 7 | 7 |
| Clarity | 8 | 9 |
| Target audience relevance | 8 | 9 |
| Completeness | 8 | 10 |
| Practicality | 8 | 9 |
| **Total** | **48/60** | **53/60** |

In this document-based assessment, the final multi-agent campaign scored higher in clarity, audience relevance, completeness, and practicality. Both versions received the same accuracy and creativity scores. The result is one qualitative comparison, not a controlled experiment or evidence that the final campaign will attract more players.

## Limitations and conclusion

The audience segments and channel ideas are hypotheses. There are no local customer interviews or live campaign results in the project. The campaign still needs a working landing page, confirmed game listings, required venue and outreach permissions, and verification of platform age and youth policies. The campaign link text is a placeholder until a real URL is supplied. The final review also notes that publishers should use the channel-specific tagged link in place of the generic post placeholder.

The one-week schedule is a proposed plan, not proof that the campaign ran or reached an acquisition target. Scores are judgments about two written plans, not user outcomes. The project shows how manual role coordination, shared files, and review cycles can improve completeness and operational clarity while requiring more coordination than a single-agent draft.
