# Phone screenshots

The phone mockups on `index.html` are drawn in CSS/SVG as placeholders.
**To swap one for a real screenshot:** save the PNG here with the name below,
then in `index.html` find the `PHONE SCREEN SLOT` comment and replace the
contents of `<div class="phone-screen">…</div>` with
`<img src="images/screens/<name>.png" alt="(describe the screen)">`
(also remove `role="img"` and `aria-label` from the outer `.phone` div, the `alt` replaces them).

| Slot (comment in index.html) | File name          | Screen                     |
|------------------------------|--------------------|----------------------------|
| `PHONE SCREEN SLOT: map`        | `map.png`          | Map with a walk trail      |
| `PHONE SCREEN SLOT: med-panel`  | `med-panel.png`    | Med Panel for one dog      |

Use iPhone portrait screenshots (for example 1179 × 2556). The frame crops them
with `object-fit: cover`, so the full screen should be visible.
