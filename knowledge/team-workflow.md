# Team Workflow

This project is run solo for practice, but it's modeled on how it would work with a real team. This doc describes that team-ready version.

## Roles

| Role | Responsibility |
|------|-----------------|
| **PM** | Owns problem definition, PRDs, prioritization, roadmap, and stakeholder communication |
| **Engineering Lead** | Owns technical feasibility, architecture input, and delivery estimates |
| **Designer** | Owns UX flows, wireframes, and usability of proposed solutions |
| **Data Analyst** | Owns metrics definitions, baselines, and post-launch measurement |
| **QA** | Owns test planning and release quality checks |
| **Stakeholders** (C-suite/VP, Sales, Customer Success, Marketing) | Provide input on priorities, market context, and go-to-market needs; consume status updates and launch comms |

## Meeting Cadence

| Meeting | Purpose | Attendees | When |
|---------|---------|-----------|------|
| **Discovery Review** | Review problem framing and early research before writing a PRD | PM, Designer, Data Analyst | Before PRD kickoff |
| **PRD Review** | Walk through the draft PRD, pressure-test scope and acceptance criteria | PM, Engineering Lead, Designer, QA | After first PRD draft, before roadmap |
| **Roadmap Review** | Align on Now / Next / Later sequencing and tradeoffs | PM, Engineering Lead, Stakeholders | Start of each planning cycle |
| **Launch Readiness** | Confirm the feature is ready to ship (QA passed, monitoring in place, comms drafted) | PM, Engineering Lead, QA, Stakeholders | Before each launch |

## How it flows together

1. PM drafts initial problem framing → **Discovery Review** with Design and Data.
2. PM writes the PRD (`/write-prd`), refines it (`/refine-spec`) → **PRD Review** with Engineering, Design, QA.
3. PM builds the roadmap (`/roadmap-builder`) from the approved PRD → **Roadmap Review** with Engineering and Stakeholders.
4. PM builds the launch plan (`/launch-plan`) → **Launch Readiness** with Engineering, QA, Stakeholders.
5. Decisions made at any of these meetings get logged in `knowledge/decisions/` (see the decision log template).
