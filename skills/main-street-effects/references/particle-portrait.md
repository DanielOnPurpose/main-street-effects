# Particle portrait

A photo drawn with round dots. The dots fly in and make the picture one time. When the visitor moves through them, they scatter and come back.

Working code: `assets/demo/particle-portrait.html`

## Use it when

- The page introduces one person, usually the owner, or shows one product with a clear shape.

## Do not use it when

- It is a group photo or the background is busy. Nobody will be able to tell who it is.
- `content.md` does not say the owner is OK with their photo on the site.
- The page needs to show what the person really looks like. Dots are a style. Keep a normal photo for that.

## What the student gives you

- One photo in `images/`, listed in `content.md`. A plain background helps a lot.
- The data file `portrait-data.js`, made from that photo with the dot maker. Read [dot-maker.md](dot-maker.md).

## Add it

1. Make the data file first. In the dot maker, pick Particle portrait.
2. Put the `EFFECT HTML` block where the photo goes. The real `<img>` stays. It is what shows if the script or the data file is missing, and its alt text is what a screen reader reads.
3. Load the data file before `effects.js`.
4. Set `--pp-dot` and `--pp-bg` from `style-guide.md`. Match them to the dot maker's box: dark dots on a light background if the box was ticked, light dots on a dark background if it was not.

## Settings

These are in `LOOK` at the top of the script.

| What | Name | Starts at |
| --- | --- | --- |
| Cells weaker than this get no dot | `floor` | `0.12` |
| How close the pointer has to be, in pixels | `reach` | `80` |
| How hard the pointer pushes | `push` | `2.4` |
| How fast a dot goes home | `spring` | `0.06` |
| How soon it settles | `drag` | `0.82` |
| Dots fly in the first time | `gather` | `true` |

## How it works for each visitor

- Everyone: the dots fly in one time, when the picture comes on screen.
- Mouse: the dots move away from the pointer and come back.
- Finger: a tap or a sideways drag pushes the dots. A finger can still scroll the page.
- No JavaScript, or no data file: the real photo.
- Less motion: the dots are drawn once and sit still.

## Check before you say it is done

- Hold the phone at arm's length. Can you tell who or what it is? If not, remake the file with a simpler photo or more contrast, or use a normal photo.
- The picture is not a film negative. See the box in the dot maker.
- On a phone, the dots move smoothly. If they do not, remake the file with less detail.
- Take the data file away for a moment. The real photo shows.
