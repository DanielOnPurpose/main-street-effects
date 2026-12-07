# 3D parallax

One photo, split into a back layer and a front layer. The two layers slide at different speeds as the visitor moves the mouse or scrolls, so a flat photo feels deep.

Working code: `assets/demo/parallax-3d.html`

## Use it when

- There is one strong photo with a clear subject in front and a place behind it: the owner in the shop, a product on the counter, the sign in front of the building.

## Do not use it when

- The photo has no clear front and back, like a flat wall or a group shot.
- The subject cannot be cut out cleanly. A ragged edge ruins it.

## What the student gives you

Two files of the same size, both in `images/` and listed in `content.md`:

1. The back: the place with nothing in front. The best way is two photos from the same spot, one empty and one with the subject.
2. The front: the subject cut out, with a clear background, saved as a PNG. It sits in the same place it had in the photo.

AI may clear the background of the real photo to make the front. If there is only one photo, AI may remove the subject from a copy to make the back. `AGENTS.md` allows a background to be extended or swapped. Tell the student that is what you are doing. AI may not draw the subject.

## Add it

1. Put the `EFFECT HTML` block where the photo goes.
2. The back photo is the `<img>`. Write alt text that describes the whole picture, the subject included.
3. The front photo's path goes in `styles.css`, in `background` on `.px-front`.
4. Set `aspect-ratio` on `.px` to the shape of the two files.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| How far the whole photo leans | `--px-tilt` on `.px` | `5deg` |
| How far the back slides | `--px-back` on `.px` | `1.6%` |
| How far the front slides | `--px-front` on `.px` | `2.4%` |
| Extra size so the edges never show | `scale(1.08)` on both layers | `1.08` |

If you raise the slide numbers, raise the scale too, or a gap shows at the edge.

## How it works for each visitor

- Mouse: the layers follow the pointer and the photo leans a little.
- Finger: the layers shift as the photo scrolls up the screen. That is all a phone needs.
- No JavaScript: the photo sits flat. Both layers show.
- Less motion: the photo sits flat and still.

## Check before you say it is done

- At rest, the subject sits where it belongs. Feet on the floor, hands on the counter.
- Move the mouse to each corner. No gap shows at any edge.
- The edge of the cutout is clean. No halo, no missing fingers.
- On a phone, scroll it up and down. The shift is small and smooth.
