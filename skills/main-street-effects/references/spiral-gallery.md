# Spiral gallery

Small round photos sit in a spiral around the headline. They open out from the middle one time. Then they turn as the visitor scrolls. On a laptop they also lean toward the mouse.

Working code: `assets/demo/spiral-gallery.html`

## Use it when

- The business makes many small things that look good: flowers, cakes, nails, plants, jewelry, piñatas.
- It goes at the very top of the page, as the hero.

## Do not use it when

- There are fewer than 8 good photos.
- The photos need to be seen big to make sense. Round and small hides detail.
- The headline is long. The words in the middle must stay short.

## What the student gives you

- 8 to 14 real photos, cropped square, with the subject in the middle. All listed in `content.md`.
- Give them the same treatment so they look like one set. Keep each file small, about 400 pixels wide.
- A headline of about six words, one short line under it and one button.

## Add it

1. Put the `EFFECT HTML` block at the top of the page as the hero.
2. Keep the words first in the HTML and the list of photos second. A screen reader then reads the headline before the photos.
3. Make one `<li>` for each photo. The stylesheet numbers them by their order, up to fourteen.
4. Set `--sg-n` on `.sg` to the number of photos.
5. Write alt text for each photo.
6. Set `--sg-bg` to the hero color from `style-guide.md`. The section and the soft patch behind the words both use it.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| Number of photos | `--sg-n` | `12` |
| Turn between one photo and the next | `--sg-step` | `47deg` |
| Photo size on a phone | `--sg-size` | `15vw` |
| Side to side: where the spiral starts, and how far it grows | `--sg-rx0`, `--sg-rxg` | `39vw`, `9vw` |
| Up and down: the same two numbers | `--sg-ry0`, `--sg-ryg` | `29svh`, `12svh` |
| How much it turns with the scroll | the `0.16` in the script | `0.16` |
| How much it leans toward the mouse | the `34` in the script | `34` |

The wide screen block sets its own size and spread. Change both places if you change one.

## How it works for each visitor

- Finger: the photos turn as the page scrolls. They do not catch taps, so the button always works.
- Mouse: they turn with the scroll and lean toward the pointer.
- No JavaScript: the spiral sits still. Everything shows.
- Less motion: no opening move and no turning. The spiral sits still.

## Check before you say it is done

- No photo sits on top of the headline or the button at 390 pixels wide, and none at laptop size.
- Scroll slowly through the hero. The words stay easy to read the whole time.
- The button still taps and clicks.
- The photos look like one set: same light, same crop, same style.
