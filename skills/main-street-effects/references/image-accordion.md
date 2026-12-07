# Image accordion

A row of photos. One is open and wide. The visitor points at or taps another one, and it opens while the rest squeeze to make room. On a phone the photos stack and the open one gets tall.

Working code: `assets/demo/image-accordion.html`

This one has no JavaScript at all.

## Use it when

- The business has 3 to 6 things to show side by side: services, menu groups, rooms, kinds of work.
- There is one good photo for each.

## Do not use it when

- There are more than 6. Use a plain grid.
- The photos are only for looks and there is nothing to say about each one.

## What the student gives you

- One photo for each panel, in `images/` and listed in `content.md`.
- For each panel: a name of one or two words, and one sentence from `content.md`.

## Add it

1. Put the `EFFECT HTML` block where the services or menu section goes. Keep a normal heading above it and point `aria-labelledby` at that heading's `id`.
2. Make one `<label class="acc-panel">` for each item. Each one holds a radio button, a photo, a name and one sentence.
3. Give every radio button in this accordion the same `name`. Put `checked` on the one that should start open.
4. Write alt text for each photo.
5. If the wrong part of a photo shows, change `object-position` on `.acc-panel img`.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| How much wider the open panel is | `--acc-open` on `.acc` | `5` |
| Speed | `--acc-speed` on `.acc` | `.55s` |
| Height on a laptop | `height` on `.acc`, inside the wide screen block | `min(68vh, 540px)` |
| Height of a closed row on a phone | `height` on `.acc-panel` | `64px` |
| Height of the open row on a phone | `height` on the checked panel | `300px` |
| Part of the photo that stays in view | `object-position` on `.acc-panel img` | `50% 85%` |

## How it works for each visitor

- Finger: tap a row and it opens. The names of the closed rows stay readable.
- Mouse: the panel under the pointer opens. A click keeps it open after the pointer leaves.
- Keyboard: Tab to the photos, then the arrow keys move from one to the next. That is how radio buttons work. Keep them.
- Less motion: the panels change size with no slide.
- Very old browsers: every panel shows open, stacked, with its sentence. Nothing is hidden.

## Check before you say it is done

- Every closed panel still shows its name.
- The sentence on the open panel is easy to read over the photo. If it is not, make the dark fade at the bottom stronger.
- At 390 pixels wide the rows stack, and each closed row is tall enough for a thumb.
- The names and sentences match `content.md`.
