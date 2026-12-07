# ASCII animation

A short video drawn with letters and symbols. It plays one time when the visitor gets to it, then stops. Pointing at it, tapping it or pressing its button plays it again.

Working code: `assets/demo/ascii-animation.html`

## Use it when

- There is one clear movement that says what the business does: a tortilla press, a mixer, scissors, a spinning sign.
- The brand is playful, techy or a little retro.

## Do not use it when

- The picture has to carry information. The letters are for looks. Anything the visitor needs to know stays in real text.
- There is no video. A photo still works in the dot maker, but then it is a still picture made of letters, and nothing plays. Tell the student that before you build it.

## What the student gives you

- One video, 2 to 4 seconds, of one movement, with the camera held still and strong light and dark.
- One still photo of the same thing, in `images/` and listed in `content.md`. It is what shows without the script.
- The data file `ascii-data.js`, made from the video with the dot maker. Read [dot-maker.md](dot-maker.md).

## Add it

1. Make the data file first. In the dot maker, pick ASCII animation and choose the video.
2. Put the `EFFECT HTML` block where it goes. The real `<img>` stays, with alt text that says what the video shows.
3. Keep the Play it again button. It is how a keyboard user plays it, and how anyone plays it when motion is turned off.
4. Load the data file before `effects.js`.
5. Set `--asc-ink` and `--asc-bg` from `style-guide.md`. Light letters on a dark background if the dot maker's box was not ticked.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| The letters, from dimmest to brightest | `RAMP` in the script | `" .:-=+*#%@"` |
| Pictures each second | `SPEED` in the script | `12` |
| How many times it runs before it stops | `TIMES` in the script | `2` |

Keep one run under five seconds. The number of pictures, times `TIMES`, divided by `SPEED`, is how many seconds it plays.

## How it works for each visitor

- Everyone: it plays one time when it comes on screen, then rests on the first picture.
- Mouse: pointing at it plays it again.
- Finger: tapping it plays it again.
- Keyboard: the button plays it again.
- No JavaScript, or no data file: the real photo.
- Less motion: it does not play by itself. The button still plays it.

## Check before you say it is done

- The subject can be recognized in the first picture, before anything moves.
- At 390 pixels wide the letters shrink to fit. If they are too small to read as a picture, remake the file with less detail.
- It stops by itself. It never loops forever.
- Take the data file away for a moment. The real photo shows.
