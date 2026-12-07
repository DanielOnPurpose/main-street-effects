# Exploded view

One thing sits in the middle of the screen. As the visitor scrolls, it pulls apart into its parts, and each part gets a name.

Working code: `assets/demo/exploded-view.html`

## Use it when

- The business has one product people ask "what is in it?" about: a torta, a raspa, a gift basket, a bouquet, a tool kit.
- The parts stack from top to bottom in real life.

## Do not use it when

- There is no single product with parts. A list of services is not an exploded view. Use the image accordion for that.
- The student cannot get a separate photo of each part.

## What the student gives you

- 3 to 6 photos, one for each part, in order from top to bottom. Each one is listed in `content.md`.
- Each photo has a clear background. The student takes a real photo of each part on a plain surface. AI may clear the background. AI may not draw a part.
- Save every part at the same width, for example 800 pixels wide, so they all scale the same.
- For each part: its name, and up to six words about it from `content.md`.

## Add it

1. Put the `EFFECT HTML` block where the product section goes. Do not put it inside an element that has `overflow` set or a `transform`. The sticky stage stops working there.
2. Make one `<li class="xv-part">` for each part, top part first. The stylesheet numbers them by their order, up to six.
3. Set `--mid` on `.xv-stack` to the number of parts, minus 1, divided by 2. Three parts is `1`. Four is `1.5`. Five is `2`. Six is `2.5`.
4. Write the labels from `content.md`. They are real text, not part of the pictures.
5. Write alt text for each part photo.
6. Use only one exploded view on a page.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| Height of one part when pulled apart | `--row` on `.xv` | `clamp(84px, 15svh, 132px)` |
| How tight the parts sit when closed | `--tight` on `.xv` | one fifth of `--row` |
| How long the scroll lasts | `--xv-scroll` on `.xv` | `150vh` |
| Section color | `background` on `.xv` | set it from the style guide |

With six parts, make `--row` a little smaller so all six fit on a phone screen.

## How it works for each visitor

- Finger, mouse wheel and keyboard: scrolling down opens it, scrolling up closes it. The same scroll spot always shows the same picture.
- The page never traps the visitor. After the last part opens, the page keeps scrolling.
- No JavaScript: the parts sit pulled apart with their labels, as a plain list.
- Less motion: the same plain list. Nothing sticks and nothing moves. The script checks for this. Keep that check.

## Check before you say it is done

- When closed, the parts look like the real product, not like a pile.
- When open, every label is next to its own part and nothing is cut off at 390 pixels wide.
- Scroll down and back up three times. It never jumps.
- The section before it and the section after it are still easy to reach.
