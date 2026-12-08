# Brand

An open book with unequal leaves. The short leaf is the page as it was set. The tall leaf is the same page set again for this reader, in larger type.

## Palette

| Role | Light ground `#ffffff` | Dark ground `#0d1117` |
|---|---|---|
| Ink | `#111111` (18.88:1) | `#fffff5` (18.81:1) |
| Muted (secondary labels) | `#666660` | `#9a9a90` |
| Mass (the hero's pages) | `#ecebe0` | `#212830` |
| Plum purple (the adapted leaf only) | `#862e9c` (7.28:1) | `#cf9cf5` (8.77:1) |

Flat fills only, no background. Large shapes take the mass tone in both themes, and ink or paper is kept for words and labels. Purple marks one leaf in the mark and the words of one page in the hero and appears nowhere else. On the mass tone purple holds 6.08:1 light and 6.89:1 dark. Badges are ink and muted.

## Mark

`docs/assets/mark-light.svg`, `mark-dark.svg`, `viewBox="0 0 63.5 61.92"`. It carries no letters.

- Two leaves stand either side of a spine gap of 2.5. Their outer edges sit higher than the spine by 0.22 for every 1 across, so the top and bottom edges make a V.
- The short leaf is 25 wide and 34 tall, in ink. The tall leaf is 36 wide and 54 tall, in purple. They share the centre of the spine.
- The lines of text are holes, so the ground shows through. Short leaf: four lines, 2.8 thick. Tall leaf: three lines, 6.4 thick. The last line on each leaf stops halfway.
- In one colour, fill both leaves with ink. The two sizes still tell the leaves apart, so nothing depends on the purple.

## Hero

`docs/assets/hero-light.svg`, `hero-dark.svg`, 880 x 312. Four upright pages of the same size (152 x 202, 44 apart, text inset 18) on one top edge, each with its size as a label on one baseline under its left edge.

- Every page sets the same run of words. A word is a bar. At 100% a bar is 7 tall, lines are 15.6 apart, the word space is 5.2 and a word of n letters is 4.6n wide. Each page multiplies all four by its size and breaks lines again, so the drawing is to scale. The first paragraph is 11 words long.
- The sizes are the book font steps in `src/hooks/useAccessibilitySettings.ts`: 100, 115, 140 and 160 percent.
- Pages are mass. Words are ink on the first three pages and purple on the fourth. Labels are outlined Satoshi Medium at 26: three muted, the fourth ink.
- The dark file has the same layout with every bar 10 percent thinner about its own centre line, because light bars on dark read heavier.

## Accessibility

- The mark in the README header has an empty `alt`, because the name is real text right beside it. The hero has a full sentence.
- Each flowchart in the README has a numbered step list next to it and carries `accTitle` and `accDescr`.
- The hero's four labels are outlines, not text, so its alt sentence repeats them. Nothing is told by colour alone.

No build step. Mark and hero are static files; edit the paths to change them.
