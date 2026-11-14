This map connects current interface responsibilities to the components we should evaluate during the redesign. It is a starting inventory, not a promise that every row needs a new component or that existing files should be renamed.

[Analysis](Redesign-Analysis) · [Baseline](UI-Baseline) · [Decision log](Redesign-Decisions)

**Status:** Proposed mapping, 14 November 2026. Source references use the baseline checkout. Final design references remain pending.

## How to read the images

Each entry below includes a rendered example beside its implementation and proposed treatment. Click an image to inspect it at full resolution. Individual controls are captured tightly; composed patterns retain enough surrounding interface to show their role.

**Image provenance:** supplementary element screenshots were taken from the live app on 14 November 2026, in light theme. Most use a 1440 × 900 viewport; the mobile navigation and form-action examples use 390 × 844. They supplement the original baseline rather than replace it. They are real browser screenshots, not generated mockups. The deployed commit remains unverified.

Captions distinguish actual components from **context examples**. Colors, spacing, page composition, and behavior cannot be fully represented by one component image. Existing redactions are retained for private content. These examples show selected default states; they do not establish full variant, theme, keyboard, or responsive coverage.

## Foundations and controls

### Color and theme

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/surface-card.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/surface-card.png" alt="surface card" width="640"></a>

Context example: light-theme surfaces, text and accent colors in Appearance settings. Tokens themselves are abstract values, not one rendered component.


**Current implementation:** [src/index.css](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/index.css); [src/context/ThemeContext.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/context/ThemeContext.tsx)

**Proposed treatment:** Retain semantic roles; map approved new values to them

**Examples to verify:** Light/dark, surfaces, text, destructive and chart roles

### Typography and hierarchy

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/typography.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/typography.png" alt="typography" width="84"></a>

Rendered Home heading using AppHeading and the heading font.


<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/section-header.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/section-header.png" alt="section header" width="77"></a>

Rendered Up Next section heading. This illustrates the hierarchy, not every type size.


**Current implementation:** [src/components/design/Typography.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/design/Typography.tsx); global heading rules

**Proposed treatment:** Agree a type scale and semantic heading levels

**Examples to verify:** Long titles, section headings, metadata, narrow screens

### Spacing and elevation

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/surface-card.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/surface-card.png" alt="surface card" width="640"></a>

Context example: panel padding, field rows, borders and rounded corners. This is not an isolated spacing token or a complete shadow comparison.


**Current implementation:** Tokens in `index.css`, Tailwind classes in components/pages

**Proposed treatment:** Set a compact set of rules by page family

**Examples to verify:** Dense library, relaxed detail, modal elevation

### Actions

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/button-primary.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/button-primary.png" alt="button primary" width="89"></a>

Primary Button: Add Book.


<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/button-secondary.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/button-secondary.png" alt="button secondary" width="72"></a>

Outline Button: Cancel.


<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/button-disabled.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/button-disabled.png" alt="button disabled" width="70"></a>

Disabled lookup Button. Other variants and interaction states remain to be captured.


**Current implementation:** [src/components/ui/button.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/ui/button.tsx)

**Proposed treatment:** Restyle existing variants; define primary/secondary/destructive intent

**Examples to verify:** Default, hover, focus, disabled, pending, icon-only

### Inputs and selection

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/input-field.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/input-field.png" alt="input field" width="640"></a>

Label and text input in the blank Add Book form.


<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/search-tabs.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/search-tabs.png" alt="search tabs" width="640"></a>

ISBN / Book title tabs. This example is the Tabs control; author and genre selectors have additional behavior.


<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/page-picker.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/page-picker.png" alt="Progress page wheel picker" width="380"></a>

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/time-pickers.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/time-pickers.png" alt="Progress hour and minute wheel pickers" width="380"></a>

ScrollWheelPicker examples from the progress dialog. These are scrollable numeric controls, not the ordinary Select primitive. Their input and accessibility behavior still needs review.

**Current implementation:** `src/components/ui/` plus author/genre selectors

**Proposed treatment:** Reuse primitives and define consistent field composition

**Examples to verify:** Required labels, help, invalid input, long selected values

### Surfaces

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/surface-card.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/surface-card.png" alt="surface card" width="640"></a>

Card surface used by the Appearance settings section. Default, elevated and interactive variants are not all shown here.


**Current implementation:** [src/components/ui/card.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/ui/card.tsx)

**Proposed treatment:** Preserve meaningful default/elevated/interactive variants

**Examples to verify:** Static panel versus whole-card action

### Dialog behavior

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/dialog.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/dialog.png" alt="dialog" width="640"></a>

Rendered Add Book dialog at desktop width. Internal scrolling and dismissal behavior require the linked baseline and interaction review.


**Current implementation:** [src/components/ui/dialog.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/ui/dialog.tsx)

**Proposed treatment:** Preserve underlying behavior; decide presentation by task length and width

**Examples to verify:** Open/close, focus return, long content, keyboard

### Form actions

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/form-actions.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/form-actions.png" alt="form actions" width="282"></a>

SaveCancelBar action group in the phone Add Book dialog. The element capture shows the buttons; the full-screen baseline shows its fixed placement.


**Current implementation:** [src/components/SaveCancelBar.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/SaveCancelBar.tsx)

**Proposed treatment:** Shared contract for page/dialog actions and navigation offsets

**Examples to verify:** Clean/dirty, saving, error, last field visible

## Reading and collection components

### Cover presentation

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/book-cover.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/book-cover.png" alt="book cover" width="219"></a>

BookCover in the Home shelf, including its Up Next badge. Fallback, failed image and paused variants remain separate examples.


**Current implementation:** [src/components/reading-journal/BookCover.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/reading-journal/BookCover.tsx)

**Proposed treatment:** Retain one owner for ratio, fallback, paused/favorite treatment

**Examples to verify:** Loaded/missing/failed cover, favorite, paused, long fallback title

### Status meaning

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/book-status.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/book-status.png" alt="book status" width="55"></a>

BookStatus rendered inside the cover: Up Next. This is one of the seven statuses, not the book-details status selector.

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-badge.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-badge.png" alt="Reading status badge" width="59"></a>

Additional live example: Reading, captured after the user changed the book status.


**Current implementation:** [src/components/reading-journal/BookStatus.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/reading-journal/BookStatus.tsx)

**Proposed treatment:** Map all seven statuses consistently; review detail-page exceptions

**Examples to verify:** Wishlist, To Read, Up Next, Reading, Paused, Finished, DNF

### Rating and progress

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/book-rating.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/book-rating.png" alt="book rating" width="82"></a>

Read-only BookRating stars in a monthly report.


<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/detail-progress.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/detail-progress.png" alt="detail progress" width="640"></a>

Context example: book-details progress composition. This uses the Progress primitive; it is not an isolated rendering of the BookProgress wrapper.

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-progress-desktop.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-progress-desktop.png" alt="Actual BookProgress at zero percent" width="275"></a>

Actual BookProgress from the currently-reading Home card. At 0%, it is a thin unfilled track. See the complete card above its quick action for label context.


**Current implementation:** `BookRating` and `BookProgress` in `components/reading-journal/`

**Proposed treatment:** Preserve domain meaning while redesigning presentation

**Examples to verify:** Unrated, rated, unknown/zero total, normal and over-total progress

### Book summary

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/book-card.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/book-card.png" alt="book card" width="219"></a>

Complete BookCard on Home, including BookCardContent and BookCover.


**Current implementation:** [src/components/BookCard.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/BookCard.tsx); [src/components/BookCardContent.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/BookCardContent.tsx)

**Proposed treatment:** Use intentional grid/shelf/compact variants

**Examples to verify:** Title wrapping, author display, selection, navigation

### Quick reading action

**Gap filled:** The Final Empire is now Reading at 0 / 647 pages. These are actual Home-card and progress-dialog captures, not substitutes. [All three responsive sizes and optional sections](UI-Baseline-Reading-Progress).

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-card-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-card-phone.png" alt="CurrentlyReadingBookCard on phone" width="169"></a>

CurrentlyReadingBookCard on phone, including its BookProgress bar and Update Progress Button.

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-card-desktop.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-card-desktop.png" alt="CurrentlyReadingBookCard on desktop" width="275"></a>

The wider card also shows 0 / 647 pages.

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-phone-dialog.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-phone-dialog.png" alt="Default reading progress dialog" width="358"></a>

ReadingProgressDialog opened directly from Home. Page 1 is a draft suggestion; the saved page remains 0.

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-phone-scroll-1.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-phone-scroll-1.png" alt="Expanded progress journal entry scroll capture" width="260"></a>

Expanded journal-entry form and both Save/Cancel action areas. Their responsibilities need clear labels and layout; neither Save action was activated.

**Current implementation:** [src/components/CurrentlyReadingBookCard.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/CurrentlyReadingBookCard.tsx); `ReadingProgressDialog`

**Proposed treatment:** Keep progress task distinct from opening details; review interaction nesting

**Observed:** Home shortcut opens the dialog; Cancel closes the default form; Escape closes expanded forms; the recorded page remains 0.

**Examples still to verify:** Saved session, completed-book transition, validation/error handling, nested-entry persistence, keyboard and touch.

### Author and series summaries

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/author-card.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/author-card.png" alt="author card" width="272"></a>

AuthorCard in the author exploration view.


<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/series-card.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/series-card.png" alt="series card" width="140"></a>

SeriesStackCard in the series grid. Its visible stack depends on the available books.


**Current implementation:** `AuthorCard`, `SeriesStackCard`, library shelves

**Proposed treatment:** Share patterns where responsibilities match; retain entity differences

**Examples to verify:** Portrait/cover fallback, counts, long names

### Page and section headers

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/page-header.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/page-header.png" alt="page header" width="640"></a>

PageHeader on Home. Its container spans the content width.


<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/section-header.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/section-header.png" alt="section header" width="77"></a>

SectionHeader for Up Next.


**Current implementation:** `PageHeader`, `SectionHeader`, `AppHeading`

**Proposed treatment:** Define overview, collection and detail-header compositions

**Examples to verify:** Title, description, back, primary action, overflow menu

### Empty and recovery states

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/empty-journal.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/empty-journal.png" alt="empty journal" width="640"></a>

Context example: the JournalTimeline empty variant for a book with no entries. This is not an isolated rendering of the shared EmptyState component.


**Current implementation:** `EmptyState`, `CollectionEmptyState`, `LoadingIndicator`

**Proposed treatment:** Map legitimate variants before consolidating

**Examples to verify:** First use, no results, empty journal, retryable error, pending

`LibraryBookCard` is an alias of `BookCard`. `CurrentlyReadingBookCard` shares the content implementation but owns extra behavior. Neither relationship justifies a wholesale card rewrite.

## Composed patterns

### App navigation

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/desktop-navigation.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/desktop-navigation.png" alt="desktop navigation" width="640"></a>

Composed desktop header, including primary navigation and actions.


<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/phone-navigation.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/phone-navigation.png" alt="phone navigation" width="390"></a>

Composed phone bottom navigation. The drawer is a separate state.


**Current owners:** `AppLayout` header, drawer, bottom navigation

**Redesign question:** Which destinations and actions are primary at each width?

**Baseline evidence:** [Library](UI-Baseline-Library)

### Add action menu

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-desktop-component.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-desktop-component.png" alt="Dark desktop Add menu and trigger" width="220"></a>

Header Add trigger and its open Book / Author / Series panel, in dark style.

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-phone-component.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-phone-component.png" alt="Light phone Add drop-up and trigger" width="222"></a>

Phone Add trigger and panel above bottom navigation. [Light/dark examples at all three sizes](UI-Baseline-Add-Menu).

**Current implementation:** [AppLayout.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/AppLayout.tsx): `AddMenuPanel`, `DesktopAddButtonMenu`, and `MobileBottomNav`. This custom composed control launches the separately documented creation dialogs.

**Proposed treatment:** Design its trigger, panel, placement and dismissal together with app navigation; retain clear destination labels.

**Examples to verify:** Click and hover opening, Escape/outside dismissal, keyboard navigation, focus across dialog launches, touch, and light/dark presentation. Capture covered opening and Escape dismissal; other interaction outcomes remain unverified.

### Exploration toolbar

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/library-toolbar.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/library-toolbar.png" alt="library toolbar" width="640"></a>

Composed All books heading, actions and inline filters at desktop width. The filter-dialog baseline shows its phone counterpart.


**Current owners:** `ExploreLibrary`, `LibraryControls`, filter dialog and chips

**Redesign question:** How do filtering, sorting, views and bulk selection fit together?

**Baseline evidence:** [Library](UI-Baseline-Library), [dialogs](UI-Baseline-Dialogs)

### Entity detail

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/book-details-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/book-details-phone.png" alt="book details phone" width="260"></a>

Context example: the Up Next book hero on phone, from the original baseline. This is a page composition, not one reusable control.


**Current owners:** `BookDetails`, `AuthorDetails`, `SeriesDetails`, `AboutSection`

**Redesign question:** Which hierarchy is shared; which metadata/actions differ?

**Baseline evidence:** [Reading](UI-Baseline-Reading), [collections](UI-Baseline-Collections)

### Long forms

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/dialog.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/dialog.png" alt="dialog" width="640"></a>

Context example: desktop Add Book form and dialog. See the baseline scroll captures for fields below the fold.


**Current owners:** Add Book, edit book, profile settings

**Redesign question:** Dialog, full-screen form, or page; what scrolls and what stays visible?

**Baseline evidence:** [Dialogs](UI-Baseline-Dialogs), [account](UI-Baseline-Account-and-Messages)

### Journal timeline and editor

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/empty-journal.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/empty-journal.png" alt="empty journal" width="640"></a>

Empty timeline example.


<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-catalogue-2026-11-14/journal-compose-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-catalogue-2026-11-14/journal-compose-phone.png" alt="journal compose phone" width="260"></a>

Context example: blank book-journal composer on phone. Existing privacy redactions are retained; a populated entry needs controlled content for a readable component review.


**Current owners:** `JournalTimeline`, `JournalEntryMediaContent`, Tiptap editors

**Redesign question:** How are navigation, entry preview, composition and entry actions distinguished?

**Baseline evidence:** [Journals](UI-Baseline-Journals)

### Metrics and charts

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/stat-card.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/stat-card.png" alt="stat card" width="275"></a>

Shared StatCard rendering Books Finished in statistics.


<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-catalogue-2026-11-14/book-analytics-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-catalogue-2026-11-14/book-analytics-phone.png" alt="book analytics phone" width="260"></a>

Context example: book analytics and progress chart from the baseline. The chart is a composed visualization, not a StatCard variant.


**Current owners:** `StatCard`, `BookAnalyticsPanel`, shared charts, report components

**Redesign question:** Which summaries can share visual rules while preserving units and missing-data meaning?

**Baseline evidence:** [Reading](UI-Baseline-Reading), [wrap-ups](UI-Baseline-Discover-and-Wrap-ups)

### Reports

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-catalogue-2026-11-14/wrap-up-month-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-catalogue-2026-11-14/wrap-up-month-phone.png" alt="wrap up month phone" width="260"></a>

Context example: monthly report at phone width. Report layout combines metrics, books and journal previews.


**Current owners:** Wrap-up list, monthly detail and sliding views

**Redesign question:** How do month, view and position survive transitions?

**Baseline evidence:** [Wrap-ups](UI-Baseline-Discover-and-Wrap-ups)

### Conversations

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-catalogue-2026-11-14/messages-desktop.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-catalogue-2026-11-14/messages-desktop.png" alt="messages desktop" width="640"></a>

Context example: conversation list and selected chat, with personal content redacted in the original capture.


**Current owners:** `GroupsManager`, chat list, conversation and attachments

**Redesign question:** How does the list-to-conversation task work on phone?

**Baseline evidence:** [Messages](UI-Baseline-Account-and-Messages)

### Settings navigation

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/settings-navigation.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/component-map-2026-11-14/settings-navigation.png" alt="settings navigation" width="640"></a>

SettingsTabs navigation at desktop width. All ten destinations are visible; the phone layout scrolls horizontally.


**Current owners:** `SettingsTabs`, sections and rows

**Redesign question:** How are sections discovered and save behavior communicated?

**Baseline evidence:** [Account](UI-Baseline-Account-and-Messages)

## Component workshop proposal

If Storybook is adopted, start with controlled examples for the first implementation slice: tokens and typography, Button/Input, BookCover/BookStatus/BookProgress, BookCard, then the detail header and progress form. Include light/dark and narrow/wide layouts, long content, missing data, and actionable states.

The workshop should render the real app components with sample data rather than maintain a second implementation. Components tied to live context may need small adapters or mocked providers. That work should be scoped when setting up the workshop, not assumed to be free. Full-page navigation and persistence still need app-level verification.
