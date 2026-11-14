This pilot records the current interface before the redesign, using real account data from the live app. It covers Home, book details and the initial Add Book dialog in three viewport sizes.

## Capture conditions

Captured: 2026-11-14T15:41:30+00:00 · Chrome via Playwright MCP · light theme · CSS pixel screenshots · desktop browser resized to three viewports (no touch or mobile user-agent emulation).

Source: https://my-reading-journal.vercel.app · deployed commit unverified. Local source reference: 74f1c841eb7aacf764142fa40c0512429b13a47e; component references describe this checkout and may differ from deployment.

| Viewport | Width × height in CSS pixels |
| --- | --- |
| Phone | 390 × 844 |
| Tablet | 834 × 1194 |
| Desktop | 1440 × 900 |

Viewport screenshots preserve the initial visible screen. Full-page captures supplement them for content below the fold. Click an image to see it at full size.

## HOME-01 · Home

**Route / entry point:** /

**State:** One Up Next book and three recently finished books. No currently reading or paused shelf is present in this account snapshot.

**Interactions and observations:** Opened The Final Empire from its card. Wider navigation uses a top menu and left icon rail; phone uses bottom navigation. Sparse Up Next content leaves substantial empty space on desktop.

**Source components:** [src/pages/Dashboard.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/pages/Dashboard.tsx); [src/components/BookCard.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/BookCard.tsx); [src/components/reading-journal/PageHeader.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/reading-journal/PageHeader.tsx)

**Redesign mapping:** Pending — preserve task and data meaning; evaluate hierarchy, spacing and responsive behavior during redesign analysis.

### Phone · 390 × 844

[![Home, phone viewport](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/home-phone.png)](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/home-phone.png)

<details><summary>Full-page capture</summary>

!<details><summary>Full-page capture</summary>

![Full-page capture](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/home-phone-full.png)

</details>

</details>

### Tablet · 834 × 1194

[![Home, tablet viewport](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/home-tablet.png)](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/home-tablet.png)

<details><summary>Full-page capture</summary>

!<details><summary>Full-page capture</summary>

![Full-page capture](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/home-tablet-full.png)

</details>

</details>

### Desktop · 1440 × 900

[![Home, desktop viewport](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/home-desktop.png)](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/home-desktop.png)

<details><summary>Full-page capture</summary>

!<details><summary>Full-page capture</summary>

![Full-page capture](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/home-desktop-full.png)

</details>

</details>

## BOOK-01 · Book details — The Final Empire

**Route / entry point:** /books/22f20dcd-c4ee-45f7-b3b1-1b0eadf12a5b

**State:** Up Next; 0 / 647 pages; cover and description present; no reading sessions or journal entries.

**Interactions and observations:** Opened from Home. On phone, the large cover and metadata place Start Reading below the initial viewport. Start Reading, favorite, rating and status controls were not activated because they can change data.

**Source components:** [src/pages/BookDetails.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/pages/BookDetails.tsx); [src/components/design/AboutSection.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/design/AboutSection.tsx); [src/components/DetailActionsMenu.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/DetailActionsMenu.tsx)

**Redesign mapping:** Pending — preserve task and data meaning; evaluate hierarchy, spacing and responsive behavior during redesign analysis.

### Phone · 390 × 844

[![Book details — The Final Empire, phone viewport](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/book-details-phone.png)](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/book-details-phone.png)

<details><summary>Full-page capture</summary>

!<details><summary>Full-page capture</summary>

![Full-page capture](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/book-details-phone-full.png)

</details>

</details>

### Tablet · 834 × 1194

[![Book details — The Final Empire, tablet viewport](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/book-details-tablet.png)](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/book-details-tablet.png)

<details><summary>Full-page capture</summary>

!<details><summary>Full-page capture</summary>

![Full-page capture](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/book-details-tablet-full.png)

</details>

</details>

### Desktop · 1440 × 900

[![Book details — The Final Empire, desktop viewport](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/book-details-desktop.png)](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/book-details-desktop.png)

<details><summary>Full-page capture</summary>

!<details><summary>Full-page capture</summary>

![Full-page capture](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/book-details-desktop-full.png)

</details>

</details>

## DIALOG-01 · Add Book — initial ISBN state

**Route / entry point:** Global Add → Book, over book details

**State:** Blank form; ISBN tab selected; no authors or genres; To Read status.

**Interactions and observations:** Opened Add → Book and dismissed with Cancel without entering or submitting data. Phone stacks the cover above fields; wider layouts place it beside fields. The footer remains visible while additional fields require scrolling. Barcode scanning and lookup were not activated.

**Source components:** [src/components/AppLayout.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/AppLayout.tsx); [src/components/AddBookDialog.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/AddBookDialog.tsx); [src/components/ui/dialog.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/ui/dialog.tsx)

**Redesign mapping:** Pending — preserve task and data meaning; evaluate hierarchy, spacing and responsive behavior during redesign analysis.

### Phone · 390 × 844

[![Add Book — initial ISBN state, phone viewport](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/add-book-phone.png)](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/add-book-phone.png)

### Tablet · 834 × 1194

[![Add Book — initial ISBN state, tablet viewport](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/add-book-tablet.png)](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/add-book-tablet.png)

### Desktop · 1440 × 900

[![Add Book — initial ISBN state, desktop viewport](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/add-book-desktop.png)](https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/baseline-2026-11-14/add-book-desktop.png)

## Coverage and follow-up

Completed: nine initial viewport captures and six supplemental full-page captures. Captures were taken after a 700ms resize settling pause; fonts and book-detail images were awaited for initial page capture. Full-page images document below-fold content but do not represent one visible viewport.

The reading-progress dialog was replaced by Add Book because this account had no currently reading book. Source inspection confirmed that Start Reading changes status before opening progress. This historical pilot gap is now covered by the [active-reading supplement](UI-Baseline-Reading-Progress), after the user changed The Final Empire to Reading.

Not covered: dark mode, open navigation, secondary Add Book fields, dialog scroll positions, title lookup, validation, missing covers, loading/error states, keyboard and touch behavior, or breakpoint boundary checks. These remain catalogue tasks, not verified behavior.

Observed browser warning when opening Add Book: missing dialog description / aria-describedby. Record for accessibility review; no application changes were made.

Suggested next catalogue groups: app navigation; library and wishlist; book workflows; authors/series/genres; journals; analytics and wrap-ups; community; settings and authentication. Use stable screen IDs, routes, states, component references, captures, observations and redesign mappings for each entry.
