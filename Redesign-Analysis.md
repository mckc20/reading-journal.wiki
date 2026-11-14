The redesign can build on the existing design system. The main opportunities are to improve page composition, action placement, form behavior, and responsive transitions while preserving the app's reading and journal workflows.

**Status:** First analysis, 14 November 2026. Recommendations are proposed, not approved design decisions. Evidence comes from the [59-state baseline](UI-Baseline) and source checkout `74f1c841eb7aacf764142fa40c0512429b13a47e`. The deployed commit was not verified. Screenshot findings describe captured states; implementation findings describe this checkout.

## Working documents

- [Baseline catalogue](UI-Baseline): the captured interface and its coverage limits.
- [Component map](Redesign-Component-Map): current building blocks and proposed responsibilities in the redesign.
- [Decision log](Redesign-Decisions): questions, tradeoffs, and acceptance checks to resolve before implementation.

## What is already working as a foundation

Semantic CSS tokens define colors, fonts, corners, shadows, and light/dark values. Local shadcn-based controls wrap Radix behavior. App-specific components own book covers, statuses, progress, ratings, headings, and empty states. These layers give the redesign a practical route for incremental changes. See [docs/design-system.md](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/docs/design-system.md) and [src/index.css](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/index.css).

Component names alone do not establish duplication. For example, `LibraryBookCard` re-exports `BookCard`, and the currently-reading card reuses `BookCardContent`. Preserve that sharing when changing the visual design. See [src/pages/library/LibraryBookCard.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/pages/library/LibraryBookCard.tsx) and [src/components/CurrentlyReadingBookCard.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/CurrentlyReadingBookCard.tsx).

The current reading identity is also coherent: book-cover imagery, serif headings, restrained surfaces, and sage accents. Whether to retain that identity depends on the new design; this analysis does not select a new palette or typography.

## Findings and proposed responses

### F01 Put the daily reading action in the phone hierarchy

**Observed:** At 390 × 844, the Up Next detail page devotes most of the initial viewport to the cover and metadata. Start Reading sits below it. [Evidence: Book details — Up Next](UI-Baseline-Reading#book-details--up-next).

**Interpretation:** The current hierarchy favors browsing and book identity. It may add scrolling for a user who opens the page to begin or record reading. This is an action-placement concern, not a requirement to remove all page scrolling.

**Proposed:** Compare a smaller phone cover/header with a prominent in-flow action against a persistent reading action. Avoid adding another fixed bar until its relationship with bottom navigation is designed. Validate using Up Next, Reading, Paused, and Finished examples; the original baseline lacked Reading, but the [active-reading supplement](UI-Baseline-Reading-Progress) now captures it. Update Progress is also below the initial phone detail viewport, while Home exposes it directly on the card. **Priority:** Early design review.

### F02 Give tablet an explicit layout contract

**Implemented:** Navigation changes at 768px. Library filters remain in a dialog until 1024px. At the captured 834px tablet width, users therefore get wider navigation with compact filter behavior. This is intentional code behavior, not evidence of a defect. See [src/components/AppLayout.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/AppLayout.tsx), [src/components/LibraryFiltersDialog.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/LibraryFiltersDialog.tsx), and the [filter captures](UI-Baseline-Dialogs#library-filters-and-sorting).

**Proposed:** Define content-driven transitions for shell, filters, detail columns, and dialogs. Record the combined tablet behavior. Verify around each chosen transition, rather than relying only on three device presets. **Priority:** Before page templates are approved.

### F03 Design long forms as a reusable pattern

**Observed:** Add Book needs internal scrolling on phone and on the captured desktop viewport. Save and Cancel stay visible; some fields remain below the fold. The form also groups extra fields under Secondary Information. [Evidence: Add Book](UI-Baseline-Dialogs#add-book-dialog).

**Proposed:** Preserve the visible action area and progressive disclosure. Compare a centered dialog, a full-screen phone form, and a dedicated page for long tasks. Define the scroll owner, error-summary placement, focus handling, and space reserved for actions. Form length alone does not prove a multi-step wizard is needed. **Priority:** Early design review.

### F04 Treat navigation and form bars as one layout problem

**Implemented:** Mobile navigation is fixed at the bottom. `SaveCancelBar` places page actions above it using a fixed offset; dialog actions use a different positioning mode. [Evidence: book edit](UI-Baseline-Reading#book-details--edit-mode), [src/components/SaveCancelBar.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/SaveCancelBar.tsx), and [src/components/AppLayout.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/AppLayout.tsx).

**Proposed:** Define shared rules for bottom navigation, form actions, safe-area spacing, and available content height. Verify final fields and focused inputs with a real mobile keyboard. Screenshots do not establish whether the current layout works with that keyboard. **Priority:** Alongside F03.

### F05 Define page families and purposeful density

**Observed:** Home presents active/recent shelves; Library is a collection overview; All books is a denser exploration view. Sparse Up Next content leaves substantial whitespace on desktop. [Evidence](UI-Baseline-Library).

**Interpretation:** These pages serve different jobs. Making their density identical would erase useful distinctions; sparse-state whitespace alone is not a defect.

**Proposed:** Define templates for overview, exploration, entity detail, journal, report, and settings. Specify header hierarchy, content widths, actions, and dense versus relaxed variants for each. Reuse `PageHeader`, `SectionHeader`, and typography where appropriate rather than forcing every entity hero into one header. **Priority:** Before redesigning pages individually.

### F06 Keep save behavior explicit

**Implemented:** Library filters apply immediately. Appearance theme changes call the settings save function immediately. Book editing and profile editing use explicit Save/Cancel workflows. Changing status or choosing Start Reading can write data before another form is opened. See [src/components/LibraryFiltersDialog.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/LibraryFiltersDialog.tsx), [src/pages/Settings.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/pages/Settings.tsx), and [src/pages/BookDetails.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/pages/BookDetails.tsx).

**Proposed:** Document each action as navigation, a local draft, an immediate change, or a submitted change. Keep the distinction visible through labels and feedback. Decide whether cancelling the progress form after Start Reading should preserve or undo the status change; that behavior must be deliberate. No live write was exercised to validate this flow. **Priority:** Before interaction specifications.

### F07 Make long collections navigable without assuming a performance problem

**Observed:** The populated library journal exceeds 100,000 pixels on phone. It is grouped by date in source. Personal entry content is redacted in the public captures. [Evidence](UI-Baseline-Journals#library-journal) and [src/components/JournalTimeline.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/JournalTimeline.tsx).

**Proposed:** Evaluate date jumping, search/filter entry points, collapsed previews, and return-to-position behavior with controlled content. Measure performance before selecting pagination or virtualization; a long screenshot does not establish a rendering-performance defect. **Priority:** Journal design review.

### F08 Specify discovery of settings sections on phone

**Implemented:** Ten settings destinations are arranged in a horizontally scrollable navigation row, so only part of the row is initially visible on phone. See [settings captures](UI-Baseline-Account-and-Messages) and [src/pages/Settings.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/pages/Settings.tsx).

**Proposed:** Compare that row with a section selector or a settings index. Preserve the selected section and make all destinations discoverable. Some appearance and reading controls are deliberately disabled through `inactiveSettingDisabled`; a redesign must not imply that those features are functional. **Priority:** Settings review.

### F09 Preserve responsive meaning in reports and messages

**Implemented and observed:** Wrap-ups default to list or sliding presentation by width unless a stored choice overrides it. Messages initially show the conversation list on phone and additional conversation content on wider screens. See [wrap-ups](UI-Baseline-Discover-and-Wrap-ups), [messages](UI-Baseline-Account-and-Messages#messages--initial-selected-chat), and [src/pages/WrapUps.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/pages/WrapUps.tsx).

**Proposed:** Specify what survives layout changes: selected month, selected chat, draft text, scroll position, and view preference. Test these as transitions, not just separate screenshots. Message read receipts were intercepted during capture; delivery/read behavior is outside this baseline. **Priority:** Feature-specific interaction review.

### F10 Review component semantics as well as appearance

**Implemented:** Shared controls include focus and disabled styling, and book cards handle keyboard activation. The currently-reading card can combine a card action with a progress button. One Add Book capture produced a missing-dialog-description warning. See [src/components/CurrentlyReadingBookCard.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/CurrentlyReadingBookCard.tsx), [src/components/ui/dialog.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/ui/dialog.tsx), and [pilot coverage](UI-Baseline-Pilot#coverage-and-follow-up).

**Proposed:** Review nested interactive controls, accessible names/descriptions, focus return, error announcements, and destructive actions. Use focused keyboard and screen-reader checks. These observations are review targets, not a completed accessibility audit. **Priority:** Part of each component's acceptance criteria.

### F11 Distinguish entry saving from progress saving

**Observed:** Expanding Add Entry inside Update Progress adds an editor and a second Save/Cancel pair. At the captured phone scroll position, the entry action bar crosses the editor area. [Evidence: expanded progress entry](UI-Baseline-Reading-Progress#update-progress--entry).

**Implemented:** ReadingProgressPanel embeds JournalEntryForm. The journal form has its own persistence path and callbacks; the outer form creates the reading log when its Save action is used. See [ReadingProgressPanel.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/ReadingProgressPanel.tsx) and [AddJournalEntryDialog.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/AddJournalEntryDialog.tsx).

**Proposed:** Give the actions explicit names, such as Save entry and Save progress, and decide whether the entry is an independent save or part of one combined submission. Place actions so they do not obstruct the editor. Specify what cancellation does after an entry has already been saved. Saving, rollback, and failure outcomes were not exercised against the live account. **Priority:** Alongside the long-form and save-contract decisions.

## Order of work

1. Agree on the key tasks and page families. Use one complete flow, Home → book details → reading progress, as the first design slice.
2. Resolve the shell, phone action hierarchy, tablet rules, and long-form pattern together. Prototype both sparse and populated layouts.
3. Define tokens and component variants for that slice. Add controlled examples to a component workshop when implementation begins.
4. Build the slice, verify its interactions and three responsive layouts, then reuse the agreed patterns for library and collection pages.
5. Apply the patterns to journals, analytics, reports, messages, settings, and authentication with their specific exceptions.

## Limits of this analysis

This is a design and implementation review, not user research. It does not establish task frequency, preference, contrast compliance, interaction success, or rendering performance. Dark mode, keyboard/touch behavior, destructive actions, and several loading/error/success states remain outside the visual baseline. Redactions limit judgments about typography within personal journal and message content. Use fictitious but realistic content for those reviews.

The new design has not been supplied. The component map therefore records responsibilities and candidate changes, not a completed mapping to final Figma components or an approved visual direction.
