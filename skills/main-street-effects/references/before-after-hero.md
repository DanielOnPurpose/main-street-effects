# Before and after hero

One photo box with a line down the middle. The visitor drags the line to see the same job before and after.

Working code: `assets/demo/before-after-hero.html`

## Use it when

- The business changes how something looks: lawn care, detailing, cleaning, painting, hair, repair.
- The owner has two real photos of the same job, taken from the same spot.

## Do not use it when

- There is only one photo, or the two photos show different jobs or different angles. Say so, and offer one plain photo instead.
- The after photo would have to be made or changed by AI. Both photos are real. AI may fix the light and crop both to the same shape. It may not change the work the photo shows.

## What the student gives you

- Two photos in `images/`, both listed in `content.md`. Name them so it is clear which is which, like `yard-before.jpg` and `yard-after.jpg`.
- One short caption that says what the job was. Use the owner's words from `content.md` when you can.

## Add it

1. Put the `EFFECT HTML` block where the hero photo goes. Keep the headline and the main button outside the photo box, as real text.
2. The after photo comes first in the HTML. The before photo comes second and has the class `ba-before`. Swap in the two real paths.
3. Write alt text for both photos. Say what is different between them.
4. Crop both photos to the same shape. Set `aspect-ratio` on `.ba` to that shape.
5. Set the colors of the tags and the focus ring from `style-guide.md`.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| Shape of the photo box | `aspect-ratio` on `.ba` | `16 / 10` |
| Where the line starts | `value` on the `<input>` | `50` |
| How far one arrow key moves the line | `step` on the `<input>` | `2` |
| Words on the two tags | the two `.ba-tag` spans | Before, After |

## How it works for each visitor

- Finger: drag left or right on the photo to move the line. Drag up or down and the page scrolls like normal. That comes from `touch-action: pan-y`. Keep it.
- Mouse: click or drag anywhere on the photo.
- Keyboard: Tab to the round handle, then the left and right arrow keys. That is the hidden `<input type="range">`. Keep it.
- No JavaScript: the box shows half of each photo. Nothing is broken.
- Less motion: nothing here moves on its own, so there is nothing to turn off.

## Check before you say it is done

- The two photos line up. A wall or a fence that is in both photos sits in the same place in both.
- The Before tag fades out when the line is far left. The After tag fades out when the line is far right.
- On a phone, a finger that starts on the photo can still scroll the page.
- The caption says what the job was, and it is true.
