The Final Empire now appears under Currently Reading on Home. This supplement fills the original capture gap for the quick reading action and progress dialog while preserving the earlier Up Next captures.

[Baseline index](UI-Baseline) · [Component map](Redesign-Component-Map#quick-reading-action) · [Analysis](Redesign-Analysis)

**Captured:** 14 November 2026, after the user changed the book to Reading. **Recorded progress:** 0 / 647 pages. **Theme:** light. **Viewport sizes:** phone 390 × 844, tablet 834 × 1194, desktop 1440 × 900 CSS pixels. Capture times are recorded with each state below. The deployed commit remains unverified.

## What is now covered

- Home with the Currently Reading shelf and its Update Progress shortcut.
- Book details in Reading status.
- The default progress dialog, its optional finished-time field, and its expanded blank journal-entry composer.
- Actual CurrentlyReadingBookCard, BookProgress, Reading status badge, quick-action Button, and page/time picker examples.

Opening Update Progress from Home opened the dialog without navigating to book details. Cancel dismissed the default form. Escape dismissed the expanded forms. The book remained Reading at 0 / 647 pages after capture. No page/time values were selected manually, text entered, or Save buttons activated.

**Draft values are not recorded progress:** the dialog initially highlights page 1, while the saved book remains at page 0. The page picker offers the next page by default. Optional reading time starts at 0h / 00m. Neither display proves that a reading log was saved.

**Still untested:** saving a session, completing the book, validation errors, request failures, keyboard/touch behavior, and the persistence/cancellation outcome after saving a nested journal entry. The captured Add Entry form is blank.

## Home with a currently reading book

**Capture time:** 2026-11-14T16:32:35.831Z

**Source reference:** [src/pages/Dashboard.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/pages/Dashboard.tsx)

The previous Up Next card is now a CurrentlyReadingBookCard. It adds a progress bar, percentage, and Update Progress action. The desktop/tablet card also shows page counts; the compact phone card hides that count at this width.

| Phone · 390 × 844 | Tablet · 834 × 1194 | Desktop · 1440 × 900 |
| --- | --- | --- |
| <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/home-reading-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/home-reading-phone.png" alt="home-reading phone" width="220"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/home-reading-tablet.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/home-reading-tablet.png" alt="home-reading tablet" width="220"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/home-reading-desktop.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/home-reading-desktop.png" alt="home-reading desktop" width="220"></a> |

<details><summary>Phone full page</summary>

Capture 1 of 1

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/home-reading-phone-full.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/home-reading-phone-full.png" alt="home-reading phone content 1" width="390"></a>

</details>

<details><summary>Tablet full page</summary>

Capture 1 of 1

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/home-reading-tablet-full.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/home-reading-tablet-full.png" alt="home-reading tablet content 1" width="640"></a>

</details>

<details><summary>Desktop full page</summary>

Capture 1 of 1

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/home-reading-desktop-full.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/home-reading-desktop-full.png" alt="home-reading desktop content 1" width="640"></a>

</details>

## Book details — Reading

**Capture time:** 2026-11-14T16:32:39.813Z

**Source reference:** [src/pages/BookDetails.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/pages/BookDetails.tsx)

The status selector displays Reading and the primary action is Update Progress. The phone hero still places that action below the initial viewport; Home provides a direct shortcut.

| Phone · 390 × 844 | Tablet · 834 × 1194 | Desktop · 1440 × 900 |
| --- | --- | --- |
| <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-reading-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-reading-phone.png" alt="book-reading phone" width="220"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-reading-tablet.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-reading-tablet.png" alt="book-reading tablet" width="220"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-reading-desktop.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-reading-desktop.png" alt="book-reading desktop" width="220"></a> |

<details><summary>Phone full page</summary>

Capture 1 of 1

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-reading-phone-full.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-reading-phone-full.png" alt="book-reading phone content 1" width="390"></a>

</details>

<details><summary>Tablet full page</summary>

Capture 1 of 1

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-reading-tablet-full.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-reading-tablet-full.png" alt="book-reading tablet content 1" width="640"></a>

</details>

<details><summary>Desktop full page</summary>

Capture 1 of 1

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-reading-desktop-full.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-reading-desktop-full.png" alt="book-reading desktop content 1" width="640"></a>

</details>

## Update progress — default

**Capture time:** 2026-11-14T16:33:11.189Z

**Source reference:** [src/components/ReadingProgressDialog.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/ReadingProgressDialog.tsx)

The default dialog contains page and optional time pickers, Change Finished Time, Add Entry, Cancel and Save. All content fits in the captured dialog at these three sizes.

| Phone · 390 × 844 | Tablet · 834 × 1194 | Desktop · 1440 × 900 |
| --- | --- | --- |
| <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-phone.png" alt="progress-default phone" width="220"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-tablet.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-tablet.png" alt="progress-default tablet" width="220"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-desktop.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-desktop.png" alt="progress-default desktop" width="220"></a> |

<details><summary>Phone dialog and scroll captures</summary>

Capture 1 of 1

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-phone-dialog.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-phone-dialog.png" alt="progress-default phone content 1" width="358"></a>

</details>

<details><summary>Tablet dialog and scroll captures</summary>

Capture 1 of 1

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-tablet-dialog.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-tablet-dialog.png" alt="progress-default tablet content 1" width="448"></a>

</details>

<details><summary>Desktop dialog and scroll captures</summary>

Capture 1 of 1

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-desktop-dialog.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-default-desktop-dialog.png" alt="progress-default desktop content 1" width="448"></a>

</details>

## Update progress — time

**Capture time:** 2026-11-14T16:33:15.400Z

**Source reference:** [src/components/ReadingProgressDialog.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/ReadingProgressDialog.tsx)

Change Finished Time reveals a datetime field. No value was edited and no progress was saved.

| Phone · 390 × 844 | Tablet · 834 × 1194 | Desktop · 1440 × 900 |
| --- | --- | --- |
| <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-time-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-time-phone.png" alt="progress-time phone" width="220"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-time-tablet.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-time-tablet.png" alt="progress-time tablet" width="220"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-time-desktop.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-time-desktop.png" alt="progress-time desktop" width="220"></a> |

<details><summary>Phone dialog and scroll captures</summary>

Capture 1 of 1

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-time-phone-dialog.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-time-phone-dialog.png" alt="progress-time phone content 1" width="358"></a>

</details>

<details><summary>Tablet dialog and scroll captures</summary>

Capture 1 of 1

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-time-tablet-dialog.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-time-tablet-dialog.png" alt="progress-time tablet content 1" width="448"></a>

</details>

<details><summary>Desktop dialog and scroll captures</summary>

Capture 1 of 1

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-time-desktop-dialog.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-time-desktop-dialog.png" alt="progress-time desktop content 1" width="448"></a>

</details>

## Update progress — entry

**Capture time:** 2026-11-14T16:33:19.509Z

**Source reference:** [src/components/ReadingProgressDialog.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/ReadingProgressDialog.tsx)

Add Entry expands the dialog and reveals a blank journal-entry editor. All three sizes need an outer-dialog scroll capture. The embedded journal form and the progress form each show Save/Cancel controls; in the phone scroll capture the journal action bar crosses the editor area. Picker option lists are internal controls, not additional page content, and were not scrolled to change selection.

| Phone · 390 × 844 | Tablet · 834 × 1194 | Desktop · 1440 × 900 |
| --- | --- | --- |
| <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-phone.png" alt="progress-entry phone" width="220"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-tablet.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-tablet.png" alt="progress-entry tablet" width="220"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-desktop.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-desktop.png" alt="progress-entry desktop" width="220"></a> |

<details><summary>Phone dialog and scroll captures</summary>

Capture 1 of 2

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-phone-dialog.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-phone-dialog.png" alt="progress-entry phone content 1" width="358"></a>

Capture 2 of 2

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-phone-scroll-1.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-phone-scroll-1.png" alt="progress-entry phone content 2" width="390"></a>

</details>

<details><summary>Tablet dialog and scroll captures</summary>

Capture 1 of 2

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-tablet-dialog.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-tablet-dialog.png" alt="progress-entry tablet content 1" width="640"></a>

Capture 2 of 2

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-tablet-scroll-1.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-tablet-scroll-1.png" alt="progress-entry tablet content 2" width="640"></a>

</details>

<details><summary>Desktop dialog and scroll captures</summary>

Capture 1 of 2

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-desktop-dialog.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-desktop-dialog.png" alt="progress-entry desktop content 1" width="640"></a>

Capture 2 of 2

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-desktop-scroll-1.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/progress-entry-desktop-scroll-1.png" alt="progress-entry desktop content 2" width="640"></a>

</details>

## Focused reading components

These are actual rendered components from the live Home card, with no fabricated state. The 0% progress bar is intentionally unfilled.

### CurrentlyReadingBookCard

| Phone | Tablet | Desktop |
| --- | --- | --- |
| <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-card-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-card-phone.png" alt="CurrentlyReadingBookCard phone" width="169"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-card-tablet.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-card-tablet.png" alt="CurrentlyReadingBookCard tablet" width="166"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-card-desktop.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-card-desktop.png" alt="CurrentlyReadingBookCard desktop" width="260"></a> |

### BookProgress

| Phone | Tablet | Desktop |
| --- | --- | --- |
| <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-progress-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-progress-phone.png" alt="BookProgress phone" width="169"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-progress-tablet.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-progress-tablet.png" alt="BookProgress tablet" width="166"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-progress-desktop.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/book-progress-desktop.png" alt="BookProgress desktop" width="260"></a> |

### Update Progress Button

| Phone | Tablet | Desktop |
| --- | --- | --- |
| <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/quick-action-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/quick-action-phone.png" alt="Update Progress Button phone" width="124"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/quick-action-tablet.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/quick-action-tablet.png" alt="Update Progress Button tablet" width="104"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/quick-action-desktop.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/quick-action-desktop.png" alt="Update Progress Button desktop" width="103"></a> |

### Reading BookStatus badge

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-badge.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/reading-badge.png" alt="Reading BookStatus badge" width="59"></a>

### Page picker with next-page draft selection

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/page-picker.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/page-picker.png" alt="Page picker with next-page draft selection" width="380"></a>

### Optional reading-time pickers

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/time-pickers.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/reading-progress-2026-11-14/time-pickers.png" alt="Optional reading-time pickers" width="380"></a>
