# PRD: AI Meeting Notes Summarizer for PMs

**Author**: Kartikeya
**Date**: 2026-07-05
**Status**: Draft
**OKR Alignment**: Supports "Build a standout AI PM portfolio project that proves end-to-end product thinking" — KR1 (ship 1 complete, portfolio-ready PRD for an AI PM tool)

---

## 1. Problem Statement

Product managers, TPMs, and early-stage founders spend a large share of their week in meetings, and the value of those meetings leaks away in the hours after they end.

- **Who** is affected? PMs, TPMs, and founders who run or attend many meetings (customer calls, standups, planning sessions, 1:1s) and are expected to turn them into decisions, follow-ups, and product artifacts.
- **What** is the problem? Notes are scattered across calls, Slack, and docs. Decisions, blockers, customer insights, and action items get lost or forgotten. Turning raw notes into a PRD section, a stakeholder update, or a clean action list is manual, slow, and inconsistent from meeting to meeting.
- **Why** does it matter now? As AI note-taking tools proliferate (Granola, Otter, Fireflies, Fathom), the raw transcription problem is solved — but none of them are built for the specific outputs a PM needs. There's a gap between "here's a transcript" and "here's what a PM actually does with it."

## 2. Background and Context

- **Customer feedback or research findings**: Informal but consistent pattern reported by PMs — action items get typed into a task tool by hand after every meeting; decisions live in someone's memory or a Slack thread that's hard to find later; PRDs are written weeks after the meetings that generated the key inputs, requiring re-reading old notes.
- **Metrics that highlight the problem**: No internal usage data yet (v1, pre-launch) — success will be measured against self-reported time savings and adoption (see Section 3).
- **Previous attempts to solve this**: General-purpose meeting summarizers (Otter.ai, Fireflies.ai, Fathom, Notion AI, ChatGPT) solve transcription and generic summarization, but output generic minutes, not PM-specific artifacts.
- **Market or competitive context**: Granola, Otter.ai, Fireflies.ai, Fathom, and Notion AI all compete on capturing and summarizing meetings. None are purpose-built to convert notes directly into PM artifacts (PRD input sections, roadmap-ready decisions, stakeholder-update-ready language). That gap is this product's wedge.

## 3. Goals and Success Metrics

### Goals
- Primary goal: Let a PM turn raw meeting notes into a structured, trustworthy summary (decisions, action items, risks, open questions, customer insights) in under a minute.
- Secondary goal: Make that summary immediately usable as an input to downstream PM artifacts (PRD sections, stakeholder updates) rather than a dead-end recap.

### Success Metrics

| Metric | Baseline | Target | Measurement Method |
|--------|----------|--------|--------------------|
| Time to structured summary | N/A (manual process today, ~15-20 min/meeting) | Under 1 minute per meeting | Time from input submission to rendered output |
| % of useful action items captured | N/A | ≥ 90% of action items a human reviewer would also flag | Manual spot-check against a labeled test set of meeting transcripts |
| User satisfaction (self-reported) | N/A | ≥ 4/5 average rating | Post-summary thumbs up/down + optional 1-5 rating |
| Repeat usage | N/A | ≥ 60% of users use it again within 7 days | Usage logs (return rate) |

### Non-Goals
- Live meeting recording or transcription (v1 assumes notes/transcript already exist as text).
- Calendar or Slack integration.
- Automatic task creation in Jira/Linear.
- Multi-user collaboration on a single summary.

## 4. User Stories

### Story 1: Paste notes and get a structured summary

**As a** PM, **I want to** paste raw or messy meeting notes and get a structured summary **so that** I don't have to manually organize decisions, action items, and follow-ups myself.

**Acceptance Criteria:**
```gherkin
Scenario: PM pastes meeting notes
  Given a PM has raw meeting notes copied to their clipboard
  When they paste the notes into the input field and submit
  Then the system returns a structured summary containing decisions, action items, risks, open questions, and customer insights within 60 seconds
  And each section is clearly labeled and rendered as editable Markdown
```

### Story 2: Upload a transcript file

**As a** PM, **I want to** upload a transcript file instead of pasting text **so that** I can process longer or exported meeting transcripts without reformatting them first.

**Acceptance Criteria:**
```gherkin
Scenario: PM uploads a transcript
  Given a PM has a transcript exported as a plain text or .txt/.md file
  When they upload the file
  Then the system parses the file contents and produces the same structured summary as the paste flow
  And the original filename is retained in the output for reference
```

### Story 3: Avoid fabricated decisions

**As a** PM, **I want to** trust that the summary never invents decisions that weren't actually made **so that** I can rely on the output without re-reading the entire transcript to fact-check it.

**Acceptance Criteria:**
```gherkin
Scenario: Notes contain ambiguous or unresolved discussion
  Given the meeting notes contain a discussion that did not reach a clear decision
  When the summary is generated
  Then the item appears under "Open Questions" rather than "Decisions"
  And the system does not assert a decision that is not explicitly supported by the notes

Scenario: Notes are too sparse to summarize confidently
  Given the input notes are very short or ambiguous
  When the summary is generated
  Then the system flags low-confidence sections explicitly (e.g., "Uncertain — notes did not clearly state an owner")
  And does not silently guess at missing details
```

### Story 4: Get PRD-ready input suggestions

**As a** PM, **I want to** receive suggested PRD input snippets drawn from the meeting **so that** I can carry insights and decisions forward into a PRD without starting from a blank page.

**Acceptance Criteria:**
```gherkin
Scenario: Meeting includes product-relevant discussion
  Given the meeting notes include a discussion relevant to a product decision or requirement
  When the summary is generated
  Then the output includes a "Suggested PRD Inputs" section mapping relevant notes to PRD sections (e.g., Problem Statement, Success Metrics)
  And each suggestion references which part of the notes it was drawn from
```

### Story 5: Edit and export the summary

**As a** PM, **I want to** edit the generated summary before using it **so that** I can correct or refine anything before sharing it with my team.

**Acceptance Criteria:**
```gherkin
Scenario: PM edits the output
  Given a summary has been generated
  When the PM edits any section of the Markdown output
  Then the edits are preserved in the session
  And the PM can copy or export the final Markdown
```

### Story 6: Flag risks and blockers separately from action items

**As a** PM, **I want to** see risks and blockers called out separately from action items **so that** I can escalate them instead of treating them as routine follow-ups.

**Acceptance Criteria:**
```gherkin
Scenario: Notes mention a blocker or risk
  Given the meeting notes describe something blocking progress or a risk to a deadline
  When the summary is generated
  Then the item appears under a distinct "Risks" section, not mixed into "Action Items"
```

## 5. Technical Considerations

### Existing Infrastructure
- No codebase available for analysis — this is a greenfield spec written in a personal portfolio repo with no existing implementation to reuse.

### New Components Required
- Text/file input handling (paste + upload for plain text/.txt/.md transcripts).
- LLM-based extraction pipeline producing structured sections (decisions, action items, risks, open questions, customer insights, PRD input suggestions).
- Confidence/uncertainty flagging logic to avoid fabricated decisions (see Story 3).
- Editable Markdown rendering and export/copy functionality.

### Architecture Notes
- v1 should be stateless per-session (no persistence requirement) unless usage tracking for the "repeat usage" metric requires lightweight session/user identification.
- Prompt design must explicitly instruct the model to abstain or flag uncertainty rather than infer unstated decisions — this is a core trust requirement, not a nice-to-have.
- No live integrations (calendar, Slack, Jira/Linear) in v1 — keep the input/output surface minimal.

### Data Model Changes
- TBD: depends on whether summaries need to be saved/retrieved across sessions for the "repeat usage" metric, or whether that can be measured via anonymous/session-based analytics instead.

## 6. Dependencies

### Internal Dependencies
| Dependency | Team/Owner | Status | Risk Level |
|------------|-----------|--------|------------|
| None — solo/portfolio project | Kartikeya | N/A | Low |

### External Dependencies
| Dependency | Provider | Status | Risk Level |
|------------|----------|--------|------------|
| LLM API for summarization | TBD (e.g., Anthropic API) | Not yet selected | Medium |

## 7. Launch Plan

### Rollout Strategy
- [ ] **Phase 1**: Personal dogfooding — use it on real or sample meeting notes to validate output quality and iterate on prompt design.
- [ ] **Phase 2**: Share with a small group of PM peers for feedback (beta).
- [ ] **Phase 3**: Publish as a public portfolio demo (e.g., hosted app or shareable artifact) with sample transcripts for visitors to try.

### Feature Flags
- None planned for v1 — scope is small enough to ship as a single version.

### Monitoring
- Track summary generation time, thumbs up/down feedback rate, and repeat usage if a lightweight analytics layer is added.

### Rollback Plan
- Since this is a portfolio project with no production users, "rollback" simply means reverting to the previous deployed version of the demo if a change degrades output quality.

## 8. Open Questions

| # | Question | Owner | Due Date | Resolution |
|---|----------|-------|----------|------------|
| 1 | Which LLM/API will power the summarization, and what are the cost implications for a public demo? | Kartikeya | TBD | Pending |
| 2 | Should summaries be persisted (to support the "repeat usage" metric) or is this purely stateless per session for v1? | Kartikeya | TBD | Pending |
| 3 | What does the "labeled test set of meeting transcripts" for measuring action-item recall actually consist of — do sample transcripts need to be created or sourced? | Kartikeya | TBD | Pending |
| 4 | Is there a target file size/length limit for uploaded transcripts (e.g., very long multi-hour call transcripts)? | Kartikeya | TBD | Pending |
| 5 | How will this be hosted/distributed for the portfolio case study — a live demo app, a Claude Code skill, or both? | Kartikeya | TBD | Pending |

## 9. Appendix

### Wireframes / Mockups
- None yet — TBD: consider sketching a simple input/output layout before implementation.

### Research References
- Competitive context: Granola, Otter.ai, Fireflies.ai, Fathom, Notion AI, ChatGPT meeting summarization (see Section 2).

### Revision History

| Date | Author | Changes |
|------|--------|---------|
| 2026-07-05 | Kartikeya | Initial draft |
