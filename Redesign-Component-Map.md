This map connects current interface responsibilities to the components we should evaluate during the redesign. It is a starting inventory, not a promise that every row needs a new component or that existing files should be renamed.

[Analysis](Redesign-Analysis) · [Baseline](UI-Baseline) · [Decision log](Redesign-Decisions)

**Status:** Proposed mapping, 14 November 2026. Source references use the baseline checkout. Final design references remain pending.

## Foundations and controls

| Responsibility | Current implementation | Proposed treatment | Examples to verify |
| --- | --- | --- | --- |
| Color and theme | [src/index.css](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/index.css); [src/context/ThemeContext.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/context/ThemeContext.tsx) | Retain semantic roles; map approved new values to them | Light/dark, surfaces, text, destructive and chart roles |
| Typography and hierarchy | [src/components/design/Typography.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/design/Typography.tsx); global heading rules | Agree a type scale and semantic heading levels | Long titles, section headings, metadata, narrow screens |
| Spacing and elevation | Tokens in `index.css`, Tailwind classes in components/pages | Set a compact set of rules by page family | Dense library, relaxed detail, modal elevation |
| Actions | [src/components/ui/button.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/ui/button.tsx) | Restyle existing variants; define primary/secondary/destructive intent | Default, hover, focus, disabled, pending, icon-only |
| Inputs and selection | `src/components/ui/` plus author/genre selectors | Reuse primitives and define consistent field composition | Required labels, help, invalid input, long selected values |
| Surfaces | [src/components/ui/card.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/ui/card.tsx) | Preserve meaningful default/elevated/interactive variants | Static panel versus whole-card action |
| Dialog behavior | [src/components/ui/dialog.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/ui/dialog.tsx) | Preserve underlying behavior; decide presentation by task length and width | Open/close, focus return, long content, keyboard |
| Form actions | [src/components/SaveCancelBar.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/SaveCancelBar.tsx) | Shared contract for page/dialog actions and navigation offsets | Clean/dirty, saving, error, last field visible |

## Reading and collection components

| Responsibility | Current implementation | Proposed treatment | Examples to verify |
| --- | --- | --- | --- |
| Cover presentation | [src/components/reading-journal/BookCover.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/reading-journal/BookCover.tsx) | Retain one owner for ratio, fallback, paused/favorite treatment | Loaded/missing/failed cover, favorite, paused, long fallback title |
| Status meaning | [src/components/reading-journal/BookStatus.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/reading-journal/BookStatus.tsx) | Map all seven statuses consistently; review detail-page exceptions | Wishlist, To Read, Up Next, Reading, Paused, Finished, DNF |
| Rating and progress | `BookRating` and `BookProgress` in `components/reading-journal/` | Preserve domain meaning while redesigning presentation | Unrated, rated, unknown/zero total, normal and over-total progress |
| Book summary | [src/components/BookCard.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/BookCard.tsx); [src/components/BookCardContent.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/BookCardContent.tsx) | Use intentional grid/shelf/compact variants | Title wrapping, author display, selection, navigation |
| Quick reading action | [src/components/CurrentlyReadingBookCard.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/CurrentlyReadingBookCard.tsx); `ReadingProgressDialog` | Keep progress task distinct from opening details; review interaction nesting | Navigation versus update, save, cancel, finish transition |
| Author and series summaries | `AuthorCard`, `SeriesStackCard`, library shelves | Share patterns where responsibilities match; retain entity differences | Portrait/cover fallback, counts, long names |
| Page and section headers | `PageHeader`, `SectionHeader`, `AppHeading` | Define overview, collection and detail-header compositions | Title, description, back, primary action, overflow menu |
| Empty and recovery states | `EmptyState`, `CollectionEmptyState`, `LoadingIndicator` | Map legitimate variants before consolidating | First use, no results, empty journal, retryable error, pending |

`LibraryBookCard` is an alias of `BookCard`. `CurrentlyReadingBookCard` shares the content implementation but owns extra behavior. Neither relationship justifies a wholesale card rewrite.

## Composed patterns

| Pattern | Current owners | Redesign question | Baseline evidence |
| --- | --- | --- | --- |
| App navigation | `AppLayout` header, drawer, bottom navigation | Which destinations and actions are primary at each width? | [Library](UI-Baseline-Library) |
| Exploration toolbar | `ExploreLibrary`, `LibraryControls`, filter dialog and chips | How do filtering, sorting, views and bulk selection fit together? | [Library](UI-Baseline-Library), [dialogs](UI-Baseline-Dialogs) |
| Entity detail | `BookDetails`, `AuthorDetails`, `SeriesDetails`, `AboutSection` | Which hierarchy is shared; which metadata/actions differ? | [Reading](UI-Baseline-Reading), [collections](UI-Baseline-Collections) |
| Long forms | Add Book, edit book, profile settings | Dialog, full-screen form, or page; what scrolls and what stays visible? | [Dialogs](UI-Baseline-Dialogs), [account](UI-Baseline-Account-and-Messages) |
| Journal timeline and editor | `JournalTimeline`, `JournalEntryMediaContent`, Tiptap editors | How are navigation, entry preview, composition and entry actions distinguished? | [Journals](UI-Baseline-Journals) |
| Metrics and charts | `StatCard`, `BookAnalyticsPanel`, shared charts, report components | Which summaries can share visual rules while preserving units and missing-data meaning? | [Reading](UI-Baseline-Reading), [wrap-ups](UI-Baseline-Discover-and-Wrap-ups) |
| Reports | Wrap-up list, monthly detail and sliding views | How do month, view and position survive transitions? | [Wrap-ups](UI-Baseline-Discover-and-Wrap-ups) |
| Conversations | `GroupsManager`, chat list, conversation and attachments | How does the list-to-conversation task work on phone? | [Messages](UI-Baseline-Account-and-Messages) |
| Settings navigation | `SettingsTabs`, sections and rows | How are sections discovered and save behavior communicated? | [Account](UI-Baseline-Account-and-Messages) |

## Component workshop proposal

If Storybook is adopted, start with controlled examples for the first implementation slice: tokens and typography, Button/Input, BookCover/BookStatus/BookProgress, BookCard, then the detail header and progress form. Include light/dark and narrow/wide layouts, long content, missing data, and actionable states.

The workshop should render the real app components with sample data rather than maintain a second implementation. Components tied to live context may need small adapters or mocked providers. That work should be scoped when setting up the workshop, not assumed to be free. Full-page navigation and persistence still need app-level verification.
