# Brand

An open book with unequal leaves. The short leaf is the page as it was set. The tall leaf is the same page set again for this reader, in larger type.

## Palette

| Role | Light ground `#ffffff` | Dark ground `#0d1117` |
|---|---|---|
| Ink | `#111111` (18.88:1) | `#fffff5` (18.81:1) |
| Muted | `#666660` | `#9a9a90` |
| Plum purple (the adapted leaf only) | `#862e9c` (7.28:1) | `#cf9cf5` (8.77:1) |

Flat fills only. Purple marks one leaf in the mark and one in the hero and appears nowhere else. Both purples hold 7:1 on their ground, so the lines cut into the purple leaf stay readable. Badges are ink and muted.

## Mark

`docs/assets/mark-light.svg`, `mark-dark.svg`, `viewBox="0 0 63.5 61.92"`. It carries no letters.

- Two leaves stand either side of a spine gap of 2.5. Their outer edges sit higher than the spine by 0.22 for every 1 across, so the top and bottom edges make a V.
- The short leaf is 25 wide and 34 tall, in ink. The tall leaf is 36 wide and 54 tall, in purple. They share the centre of the spine.
- The lines of text are holes, so the ground shows through. Short leaf: four lines, 2.8 thick. Tall leaf: three lines, 6.4 thick. The last line on each leaf stops halfway.
- In one colour, fill both leaves with ink. The two sizes still tell the leaves apart, so nothing depends on the purple.

## Hero

`docs/assets/hero-light.svg`, `hero-dark.svg`, 900 x 300. One sheet folded into four leaves of the same size (196 x 216, slope 0.16, 8 between leaves). Neighbours meet in the mark's V.

- Left to right the leaves carry 12, 8, 6 and 4 lines, 6, 9, 13 and 19 thick. The last line on each leaf stops halfway.
- The first three leaves are ink. The fourth is purple. It is also the last one and the one with the thickest lines, so the colour repeats what position and size already say.
- The four leaves stand for the four type sizes in `src/hooks/useAccessibilitySettings.ts`. Line counts and thicknesses are drawing, not data: the real steps are 100, 115, 140 and 160 percent.

## Accessibility

- The mark in the README header has an empty `alt`, because the name is real text right beside it. The hero has a full sentence.
- Each flowchart in the README has a numbered step list next to it and carries `accTitle` and `accDescr`.
- No drawing holds text, and nothing is told by colour alone.

No build step. Mark and hero are static files; edit the paths to change them.
