This log records choices needed to turn the current-interface analysis into an implementable redesign. All entries below are **open**. Proposals are starting points for discussion, not approved changes.

[Analysis](Redesign-Analysis) · [Component map](Redesign-Component-Map) · [Baseline](UI-Baseline)

## Open decisions

| ID | Decision | Starting proposal and tradeoff | Related finding | Acceptance check |
| --- | --- | --- | --- | --- |
| D01 | What should the new design optimize first? | Validate daily reading/progress as the first flow; a browsing-first goal may justify a different hierarchy | F01, F05 | Agree primary tasks and one representative user journey |
| D02 | What visual identity should be retained? | Keep semantic token roles; decide palette, fonts, density and imagery against the supplied new design | Foundations | Review an actual design reference and one populated/sparse screen |
| D03 | Which navigation model should each width use? | Specify shell and tablet composition together; preserve access to secondary destinations | F02, F04 | Find primary/secondary destinations at narrow, tablet and wide widths |
| D04 | How should phone book details prioritize reading? | Compare a compact hero with in-flow action against a persistent action; persistent actions consume space and interact with navigation | F01, F04 | Find Start/Update/Resume promptly without hiding final page content |
| D05 | Where should long editing tasks live? | Compare existing modal, full-screen phone form, and page; keep short confirmations lightweight | F03, F04 | Reach all fields, focus errors and save/cancel with a mobile keyboard |
| D06 | What is the save and cancel contract? | Distinguish immediate settings/filter changes from drafts; explicitly decide the Start Reading → cancel progress outcome | F06 | Specify before/after state for save, cancel, pending and failed requests, including separate entry/progress saves (F11) |
| D07 | How should long journals and settings navigation work? | Prototype date/filter navigation for journals and section discovery for settings before adding complexity | F07, F08 | Locate an older entry and a hidden settings section with controlled data |
| D08 | What must survive responsive view changes? | Preserve selected month/chat and define draft/scroll behavior; defaults may differ without discarding task context | F02, F09 | Resize during a report or unsaved draft and verify the documented result |
| D09 | Should Storybook be part of implementation? | Start with the first slice's shared components; accept setup/mock maintenance in exchange for explicit, repeatable examples | Component map | Render real components with controlled data without production writes |

## Recording an agreed decision

When a decision is made, record its date, selected option, reason, affected components, and acceptance checks. Keep unresolved alternatives only when they explain a tradeoff. Link the corresponding design reference once supplied. Create implementation issues after scope and acceptance criteria are concrete.

## Suggested review sequence

Start with D01 and D02: establish the primary tasks and inspect the intended new design. Then resolve D03–D06 using Home → book details → progress as one complete flow. D07 and D08 can be resolved during feature-specific design. Decide D09 when starting component implementation.

No database, auth, analytics-calculation, or persistence changes are implied by the visual redesign. Any behavior change selected through this log needs its own explicit specification and verification.

## Active reading evidence update

The [active-reading supplement](UI-Baseline-Reading-Progress) fills the Home-card and progress-dialog capture gap. Cancelling the existing Reading book's default form left it Reading at page 0. This does not settle D06: Start Reading followed by cancel, saving an embedded entry, and save/failure outcomes remain untested. D05 and D06 should also address the two Save/Cancel pairs and the phone editor action-bar overlap recorded in F11.
