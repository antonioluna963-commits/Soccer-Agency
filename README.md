# CS4680 Prompt Engineering: Soccer Marketing Agency

## Project overview

This project uses role-specific AI agents to plan and produce a local marketing campaign for Pickup FC. Pickup FC is a website that helps people find, create, and join local pickup soccer games. The campaign focuses on attracting players in Monrovia, California.

The project includes a baseline campaign written as a single-agent approach and a researched, written, reviewed, and revised campaign built through a multi-agent workflow.

## Purpose

The project demonstrates how prompt engineering and defined agent roles can organize a multi-step writing task. It also compares the resulting campaign documents to consider what research, review, and revision add to a first draft. The comparison is about document quality; it does not measure actual marketing performance.

## Technologies

- **Codex:** AI assistant used to work with project instructions and shared project files.
- **Herdr:** Separate sessions were used for the agents. The agents were manually coordinated through separate Herdr sessions, with task files and deliverables serving as the handoff points.
- **Markdown:** Used for agent instructions, task assignments, research, campaign drafts, reviews, the comparison, and this README.

## Agent roles

There are four roles in the project:

1. **Coordinator** — Turns the project request into task files, tracks statuses, and manages handoffs between the researcher, writer, and reviewer.
2. **Researcher** — Identifies likely audiences and suitable marketing strategies, then saves findings for the writer.
3. **Writer** — Uses the research and campaign requirements to create the campaign and make revisions based on reviewer feedback.
4. **Reviewer** — Checks that the campaign follows the request and research, gives actionable feedback, and reviews the revision for approval.

## Shared-file communication

Agents communicate through files in the project folders rather than relying on the user to copy content between sessions. Task files in `tasks/` state the assignment, inputs, expected output, status, and handoff notes. Agents save research, campaign drafts, and reviews in `output/`, then refer to those paths in their task updates. The Coordinator uses those updates to direct the next handoff.

The agents were manually coordinated through separate Herdr sessions. The shared Markdown files kept each session aligned on the same request and made the work reviewable.

## Research, writing, review, and revision process

1. The Coordinator created a research task for the Monrovia campaign.
2. The Researcher identified likely player and organizer audiences, suggested ways to reach them, and noted assumptions and venue-permission cautions in `output/campaign-research.md`.
3. The Writer used that research to create the initial campaign in `output/pickup-fc-campaign.md`.
4. The Reviewer assessed the initial draft and saved actionable feedback in `output/campaign-review.md`.
5. The Writer addressed the feedback in a separate file, `output/pickup-fc-campaign-revised.md`, preserving the original draft for comparison.
6. The Reviewer completed a final check and approved the revision in `output/campaign-final-review.md`.

The revision made the local audience clearer in a social post, gave the invitations a more welcoming tone, and added channel attribution guidance suitable for a small first-week test. The approved campaign is the revised file.

## Project folder structure

```text
.
├── README.md
├── agents/
│   ├── coordinator.md
│   ├── researcher.md
│   ├── reviewer.md
│   └── writer.md
├── baseline/
│   └── single-agent-campaign.md
├── tasks/
│   ├── campaign-task.md
│   ├── research-task.md
│   └── review-task.md
└── output/
    ├── campaign-final-review.md
    ├── campaign-research.md
    ├── campaign-review.md
    ├── comparison.md
    ├── final-summary.md
    ├── pickup-fc-campaign-revised.md
    └── pickup-fc-campaign.md
```

## Instructions for running the project

This is a file-based workflow, not a program with a build command or automated runner. To repeat or adapt it:

1. Open the project folder and read the relevant role instructions in `agents/`.
2. Write the project request and constraints into task files in `tasks/`, with clear input paths, output paths, and statuses.
3. Use separate Herdr sessions for the Coordinator, Researcher, Writer, and Reviewer. Manually give each session its role instructions and assigned task file.
4. Have each agent read its task and linked shared files before working. Ask it to save deliverables in `output/` and update its task file with the status and next handoff.
5. Follow the file handoffs in order: research, initial draft, review feedback, writer revision, and final review.
6. Compare the baseline and revised campaign using `output/comparison.md`, or update that comparison if the project changes.

No campaign should be considered approved until the Reviewer has checked the revision and recorded the result in the shared files.

## Single-agent and multi-agent comparison

`baseline/single-agent-campaign.md` is the baseline campaign. `output/pickup-fc-campaign-revised.md` is the approved multi-agent campaign. The written comparison in `output/comparison.md` scores both documents across six criteria:

| Criterion | Single-agent baseline | Multi-agent revised campaign |
|---|---:|---:|
| Accuracy | 9/10 | 9/10 |
| Creativity | 7/10 | 7/10 |
| Clarity | 8/10 | 9/10 |
| Target audience relevance | 8/10 | 9/10 |
| Completeness | 8/10 | 10/10 |
| Practicality | 8/10 | 9/10 |
| **Total** | **48/60** | **53/60** |

In this document comparison, the multi-agent campaign scored higher mainly for completeness, practical detail, and audience fit. The baseline was shorter and requires less preparation. These scores represent one written comparison, not a controlled experiment or proof that the multi-agent campaign will attract more players.

## Limitations and conclusion

The audience groups and channel choices are hypotheses; the project includes no local user research or live campaign results. The campaign still needs a working Pickup FC link, confirmed game listings, and any required venue and outreach permissions before publication. Its one-week schedule is a plan, not evidence that the campaign ran or met an acquisition goal. The comparison scores are subjective assessments of two documents and do not establish customer response.

Overall, the project shows how role instructions, shared task files, and a review-and-revision cycle can produce a more complete campaign document. The result is ready for practical preparation, but its real-world effectiveness can only be assessed after it is launched and measured.
