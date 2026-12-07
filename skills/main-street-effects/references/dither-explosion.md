# Dither explosion

A picture drawn with tiny squares, like an old computer screen. When the visitor points at it or taps it, the squares burst away from that spot and fall back into place.

Working code: `assets/demo/dither-explosion.html`

## Use it when

- There is one bold, simple picture: a sign, a product, a flower, a logo shape.
- The section is dark. Light squares on a dark background look best.

## Do not use it when

- The picture is a face. Dither makes faces hard to read. Use the particle portrait.
- The picture has small details that matter, like a menu.

## What the student gives you

- One photo in `images/`, listed in `content.md`, with strong light and dark.
- The data file `dither-data.js`, made from that photo with the dot maker. Read [dot-maker.md](dot-maker.md).

## Add it

1. Make the data file first. In the dot maker, pick Dither explosion.
2. Put the `EFFECT HTML` block where the picture goes. The real `<img>` stays. It is what shows if the script or the data file is missing, and its alt text is what a screen reader reads.
3. Load the data file before `effects.js`.
4. Set `--dx-dot` and `--dx-bg` from `style-guide.md`. Match them to the dot maker's box: light squares on a dark background if the box was not ticked.

## Settings

These are in `LOOK` at the top of the script.

| What | Name | Starts at |
| --- | --- | --- |
| How wide one burst is, in pixels | `reach` | `120` |
| How hard a burst throws the squares | `blast` | `17` |
| How hard the pointer keeps pushing | `push` | `3.2` |
| How fast a square goes home | `spring` | `0.034` |
| How soon it settles | `drag` | `0.87` |

## How it works for each visitor

- Mouse: one burst when the pointer comes in. It keeps pushing while it moves, and can burst again after a short rest. A click is a burst too.
- Finger: one tap is one burst. A finger can still scroll the page.
- No JavaScript, or no data file: the real photo.
- Less motion: the squares are drawn once and sit still.

## Check before you say it is done

- With nobody touching it, the picture is easy to recognize.
- After a burst, every square comes back. None are left floating.
- On a phone, the burst is smooth. If it is not, remake the file with less detail.
- Take the data file away for a moment. The real photo shows.
