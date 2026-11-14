The current interface baseline supports the redesign by recording pages, responsive layouts, forms, and representative states from the live app.

**Captured:** 14 November 2026. **Coverage:** 65 page, tab, form, and menu states (59 original states plus five active-reading states and the open Add menu), each represented at phone, tablet, and desktop widths. This is a first-pass baseline, not an exhaustive interaction or accessibility audit.

## Browse the catalogue

| Feature group | States | Catalogue |
| --- | ---: | --- |
| Library and search | 7 | [Library and search](UI-Baseline-Library) |
| Authors series and genres | 10 | [Authors series and genres](UI-Baseline-Collections) |
| Book details and reading analytics | 8 | [Book details and reading analytics](UI-Baseline-Reading) |
| Journals quotes and composition | 7 | [Journals quotes and composition](UI-Baseline-Journals) |
| Discover and monthly wrap ups | 4 | [Discover and monthly wrap ups](UI-Baseline-Discover-and-Wrap-ups) |
| Account settings and messages | 13 | [Account settings and messages](UI-Baseline-Account-and-Messages) |
| Help authentication and errors | 6 | [Help authentication and errors](UI-Baseline-Help-and-Authentication) |
| Dialogs and responsive forms | 10 | [Dialogs and responsive forms](UI-Baseline-Dialogs) |

[Active-reading supplement](UI-Baseline-Reading-Progress) — Home, Reading book details, and three progress-dialog states. Original Up Next captures remain available for comparison.

[Add-menu supplement](UI-Baseline-Add-Menu) — the global creation launcher in light/dark styles at all three sizes.

## Capture method

- Chrome driven through Playwright MCP, in light theme.
- Phone: 390 × 844; tablet: 834 × 1194; desktop: 1440 × 900 CSS pixels.
- Browser resizing documents responsive CSS. It does not emulate touch, a mobile user agent, a software keyboard, or device safe areas.
- Data and resize transitions were allowed to settle. Quality review found and corrected a loading-state wrap-up capture and incomplete chat-preview redaction.
- The full-page view includes the document scroll area. It does not expand collapsed sections, scroll horizontal shelves, open menus, or reveal hidden dialog content.
- Long pages use overlapping segments; dialogs use explicit internal scroll captures. Full-page captures preserve fixed navigation, which may appear within the long image.
- Personal content is redacted at capture time. Some early catalogue pages contain no sensitive text and need no mask. Account avatars in the global header are retained, as in the original pilot.
- Message read receipts were intercepted locally. No form submissions, book-status changes, chat sends, or API-key creation/revocation were performed.

**Source checkout:** `74f1c841eb7aacf764142fa40c0512429b13a47e`. The deployed commit was not verified; source links describe the local checkout and may differ from deployment.

## Remaining coverage

- Reading-progress save, completion, validation and error states remain untested. Default, finished-time and blank-entry dialog states are now captured in the [active-reading supplement](UI-Baseline-Reading-Progress).
- Full-app dark-theme and breakpoint-boundary checks. The Add-menu supplement includes dark examples for that control only.
- Expanded navigation drawer, notifications, other action menus, search results, sorting selections, bulk selection, and additional tabs or view modes. The global Add menu is now captured.
- Destructive confirmations, duplicate handling, attachment flows, scanner/camera permissions, valid password recovery, and success/error/validation states.
- More populated and empty examples for entity-specific views. Parameterized routes are represented by selected records, not every record.
- Messages mobile conversation view and internal chat scroll positions. Current Messages captures document the initial responsive layout.
- Keyboard focus, hover, touch, and complete accessibility review.

## Route accounting

Redirects and aliases are represented by their destination screens: legacy series/genres/explore/analytics/account/chat routes, book annotations versus journal, and the journal public-ID redirect. Settings base routes and tabs share the Settings page. Report data, selected month, and responsive defaults are recorded as representative states.

## Redesign component workshop

Storybook is a proposed next step for developing and reviewing reusable components with controlled sample data and explicit variants. It is not installed as part of this capture work. Start with foundations, buttons, forms, book cards, and dialogs; retain this catalogue as the reference for full-page composition.

[Original pilot catalogue](UI-Baseline-Pilot)

## Redesign analysis

[Findings and priorities](Redesign-Analysis) · [Component map](Redesign-Component-Map) · [Decision log](Redesign-Decisions)

The analysis is maintained separately so the baseline captures remain a reference for the starting interface.
