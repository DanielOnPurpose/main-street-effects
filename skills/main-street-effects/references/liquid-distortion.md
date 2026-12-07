# Liquid distortion

A photo that ripples like water where the visitor points. A fast move makes a bigger ripple. Take the pointer away and the photo goes still.

Working code: `assets/demo/liquid-distortion.html`

## Use it when

- There is one strong hero photo that should feel alive: food, flowers, water, fabric, fresh paint, a shiny car.

## Do not use it when

- The photo is a close-up of a face. A bent face looks wrong. Use the 3D parallax or a plain photo.
- The photo has words in it, like a menu board. Bent words cannot be read.

## What the student gives you

- One photo in `images/`, listed in `content.md`.

## Add it

1. Put the `EFFECT HTML` block where the photo goes. It has two parts: the `<figure>` and a small `<svg>` with the filter in it. Keep both. The `<svg>` goes on the page one time.
2. The photo path goes in two places and both must be the same photo: `src` on the `<img>`, and `background-image` on `.liq-wet` in `styles.css`.
3. Write alt text on the `<img>`.
4. Set `aspect-ratio` on `.liq` to the shape of the photo.

## Settings

These are at the top of the script.

| What | Name | Starts at |
| --- | --- | --- |
| Size of the wet spot, in pixels | `SPOT` | `160` |
| How much it bends when the pointer is still | `REST` | `26` |
| The most it ever bends | `MOST` | `95` |
| How tight the ripples are | `WAVE` | `0.011` and `0.017` |

Smaller `WAVE` numbers make wide, slow ripples. Bigger numbers make tight ones.

## How it works for each visitor

- Mouse: the wet spot follows the pointer. It fades when the pointer leaves.
- Finger: one tap makes one ripple at that spot, then the photo goes still. A finger can still scroll the page.
- Keyboard: there is nothing to operate. It is a photo.
- No JavaScript: a normal photo.
- Less motion: a normal photo. The bending copy is turned off.

## Check before you say it is done

- With nobody touching it, the photo is sharp and still.
- Bring the pointer in slowly. If you see a doubled edge, the two photo paths or the two fits do not match.
- Look at it in Safari or on an iPhone, not only in Chrome. If it does not ripple there, it must still show as a normal photo.
- It does not make the page feel slow on a phone. If it does, make `SPOT` smaller.
