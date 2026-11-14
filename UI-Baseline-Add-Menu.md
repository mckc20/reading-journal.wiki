The global Add launcher is distinct from the Add Book, Add Author, and Add Series dialogs it opens. This supplement records the previously uncaptured open-menu state.

[Baseline](UI-Baseline) · [Component map](Redesign-Component-Map#add-action-menu) · [Destination dialogs](UI-Baseline-Dialogs)

**Captured:** 14 November 2026. One additional UI state, shown in light and dark styles at phone 390 × 844, tablet 834 × 1194, and desktop 1440 × 900 CSS pixels. Theme variants are not counted as separate catalogue states.

## Implementation and behavior

**Source reference:** [AppLayout.tsx](https://github.com/mckc20/reading-journal/blob/74f1c841eb7aacf764142fa40c0512429b13a47e/src/components/AppLayout.tsx). `AddMenuPanel` defines the shared Book / Author / Series choices. `DesktopAddButtonMenu` and `MobileBottomNav` position the panel and trigger. This is a custom action popover made from buttons and layout elements, not a separate Dialog or a Radix DropdownMenu component.

- Phone: menu opens above the Add action in bottom navigation.
- Tablet and desktop: menu opens below the circular Add action in the header; the shell changes at 768px in the referenced source.
- The trigger declares expanded state and a menu popup. Source supports clicking, mouse hover, outside dismissal, and Escape; the capture exercised opening and Escape dismissal.
- The choices launch the corresponding creation dialogs. Those forms have separate baseline entries; no choice or save action was activated in this capture pass.
- Keyboard arrow navigation, menu semantics, focus return across dialog launches, and touch behavior remain review tasks. An open-menu screenshot does not establish those behaviors.

**Capture method:** animations were allowed to settle. Dark-theme CSS was applied temporarily in the browser for these examples; the original document styling was restored and the stored theme preference was confirmed unchanged. This covers the Add menu in dark style, not the whole app dark-theme audit.

## Light menu examples

Focused captures include both the trigger and the open panel. Click an image for full resolution.

| Phone | Tablet | Desktop |
| --- | --- | --- |
| <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-phone-component.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-phone-component.png" alt="light Add menu phone" width="222"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-tablet-component.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-tablet-component.png" alt="light Add menu tablet" width="220"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-desktop-component.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-desktop-component.png" alt="light Add menu desktop" width="220"></a> |

<details><summary>Phone full viewport · 390 × 844</summary>

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-phone.png" alt="light Add menu phone viewport" width="390"></a>

Captured 2026-11-14T16:38:31.366Z; panel above bottom-navigation trigger.

</details>

<details><summary>Tablet full viewport · 834 × 1194</summary>

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-tablet.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-tablet.png" alt="light Add menu tablet viewport" width="640"></a>

Captured 2026-11-14T16:38:33.165Z; panel below header trigger.

</details>

<details><summary>Desktop full viewport · 1440 × 900</summary>

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-desktop.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-light-desktop.png" alt="light Add menu desktop viewport" width="640"></a>

Captured 2026-11-14T16:38:34.981Z; panel below header trigger.

</details>

## Dark menu examples

Focused captures include both the trigger and the open panel. Click an image for full resolution.

| Phone | Tablet | Desktop |
| --- | --- | --- |
| <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-phone-component.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-phone-component.png" alt="dark Add menu phone" width="222"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-tablet-component.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-tablet-component.png" alt="dark Add menu tablet" width="220"></a> | <a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-desktop-component.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-desktop-component.png" alt="dark Add menu desktop" width="220"></a> |

<details><summary>Phone full viewport · 390 × 844</summary>

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-phone.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-phone.png" alt="dark Add menu phone viewport" width="390"></a>

Captured 2026-11-14T16:38:36.773Z; panel above bottom-navigation trigger.

</details>

<details><summary>Tablet full viewport · 834 × 1194</summary>

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-tablet.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-tablet.png" alt="dark Add menu tablet viewport" width="640"></a>

Captured 2026-11-14T16:38:38.581Z; panel below header trigger.

</details>

<details><summary>Desktop full viewport · 1440 × 900</summary>

<a href="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-desktop.png"><img src="https://raw.githubusercontent.com/wiki/mckc20/reading-journal/assets/add-menu-2026-11-14/add-menu-dark-desktop.png" alt="dark Add menu desktop viewport" width="640"></a>

Captured 2026-11-14T16:38:40.381Z; panel below header trigger.

</details>

## Redesign mapping

Keep the launcher, trigger state, panel, icons and destination dialogs as linked responsibilities. Decide its placement with the shell: the same choices need to remain discoverable on phone and wider layouts. Preserve clear labels, dismissibility and keyboard access when changing its appearance.
