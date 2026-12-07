# Venom button

A button with goo in it. When the mouse comes near, the goo stretches out toward the pointer. When the mouse moves away, it lets go and snaps back.

Working code: `assets/demo/venom-button.html`

## Use it when

- The page has one main button, like Call now or Order ahead, and the brand is bold or playful.

## Do not use it when

- The business is quiet or formal. Say so and keep a plain button.
- There would be two of them on one page. One venom button, on the one thing that matters most.

## What the student gives you

- The words on the button. They say exactly what happens, like `Call (956) 555-0100`.
- Where the button goes: a `tel:` link, a maps link or a page.

## Add it

1. Put the `EFFECT HTML` block where the button goes. It has two parts: the `<span class="venom">` and a small `<svg>` with the filter in it. Keep both. The `<svg>` goes on the page one time.
2. The real link or button stays. It is the `venom-btn` inside. Change its words and its `href`.
3. Set `--venom-color` and `--venom-text` from `style-guide.md`. The words must be easy to read on the button color.
4. On a laptop, leave about 150 pixels of clear space around the button. The goo reaches that far and should not cover words.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| How close the mouse must be, in pixels | `REACH` in the script | `150` |
| How far the tip of the goo can go | `STRETCH` in the script | `115` |
| How snappy it is | `SPRING` in the script | `0.16` |
| How fast it settles | `DRAG` in the script | `0.74` |
| Room kept around the button for the goo | `--venom-room` on `.venom` | `170px` |

Keep `--venom-room` at least 45 pixels bigger than `STRETCH`, or the goo stops short. On phones and narrow windows the stylesheet sets the room to almost nothing, so there is no goo there and the page cannot scroll sideways.

## How it works for each visitor

- Mouse: the goo reaches for the pointer.
- Finger: there is no pointer to chase, so the button squishes when it is pressed. It is a normal button.
- Keyboard: Tab puts a ring on it. Enter uses it.
- No JavaScript: a normal button.
- Less motion: a normal button. No goo and no squish.

## Check before you say it is done

- The button still does its job. A phone number still taps to call.
- The goo never covers the headline or other words.
- The page does not scroll sideways. If it does, the button is too close to the right edge. Move it, or make `--venom-room` and `STRETCH` smaller.
- The button has a ring when you reach it with the Tab key.
- Look at it in Safari or on an iPhone too. If the goo does not show there, it must still be a normal button.
