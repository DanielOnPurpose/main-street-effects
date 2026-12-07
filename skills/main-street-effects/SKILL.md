---
name: main-street-effects
description: Add one named motion effect to a plain HTML and CSS small business website. Use when the student asks for an exploded view, a before and after hero (a compare slider), a liquid distortion, a venom button (a gooey button), a spiral gallery, a particle portrait, an image accordion, an ASCII animation, a 3D parallax photo or a dither explosion, or asks to make the site feel more alive. Built for mAIn Street Academy sites. Every effect works on a phone, needs no libraries and no installs, and follows the project's AGENTS.md.
---

# mAIn Street effects

Ten website effects in plain HTML, CSS and a little JavaScript. No libraries. No installs. No links to other websites. Each one works on a phone and when the student opens `index.html` by double-click.

This skill has no programs to install or run. The only code in it is the JavaScript inside its own web pages.

## Before you add anything

1. Read `AGENTS.md`, `style-guide.md` and `content.md` in the project. If `AGENTS.md` and this skill do not agree, `AGENTS.md` wins. Tell the student where they do not agree.
2. Ask the student which one effect they want and where it goes. One effect on a page. If they ask for two, add the first, let them look at it, then ask again.
3. Check that the effect fits the business. Use the table below. If it does not fit, say why in one sentence and name the one that does. The student decides.
4. Check that the photos the effect needs are in `images/` and listed in `content.md`. If they are missing, stop. Tell the student exactly which photos to take or ask the owner for. Never use the sample art from this skill on a real site. Never make a photo up.

## Pick the effect

| The student says | Effect | Good for | It needs | Recipe |
| --- | --- | --- | --- | --- |
| exploded view, pull it apart, show what is inside | Exploded view | One product with parts: a torta, a raspa, a gift basket | 3 to 6 photos, one per part, clear background | [exploded-view](references/exploded-view.md) |
| before and after, compare slider | Before and after hero | Work you can see: lawn care, detailing, cleaning, hair | 2 real photos of the same job from the same spot | [before-after-hero](references/before-after-hero.md) |
| liquid, ripple, water, wobble | Liquid distortion | One hero photo that should feel alive: food, flowers, paint | 1 photo | [liquid-distortion](references/liquid-distortion.md) |
| venom button, gooey button, sticky button | Venom button | The one main button on a bold site | The button words and where it goes | [venom-button](references/venom-button.md) |
| spiral gallery, photos around the headline | Spiral gallery | Many small pretty things: flowers, cakes, nails | 8 to 14 square photos | [spiral-gallery](references/spiral-gallery.md) |
| particle portrait, photo made of dots | Particle portrait | The owner, or one product with a clear shape | 1 photo, plus a data file from the dot maker | [particle-portrait](references/particle-portrait.md) |
| image accordion, photos that open | Image accordion | 3 to 6 services, menu groups or rooms | 1 photo for each one | [image-accordion](references/image-accordion.md) |
| ASCII, video made of letters | ASCII animation | A short clip of one movement: a tortilla press, a mixer | 1 short video and 1 still, plus a data file from the dot maker | [ascii-animation](references/ascii-animation.md) |
| 3D photo, parallax, depth | 3D parallax | One strong photo with a clear front and back | 2 files: the place, and the subject cut out | [parallax-3d](references/parallax-3d.md) |
| dither, pixel burst, squares that explode | Dither explosion | One bold simple shape: a sign, a product, a flower | 1 photo, plus a data file from the dot maker | [dither-explosion](references/dither-explosion.md) |

Three of them need a data file made from the student's photo. Read [references/dot-maker.md](references/dot-maker.md) before you start one of those.

## How to add it

1. Open the recipe. Then open the demo file it names in `assets/demo/`. The demo is the working code.
2. Copy only the three marked parts: `EFFECT HTML`, `EFFECT CSS` and `EFFECT JS`. Leave the rest of the demo page behind. Do not copy `demo.css`.
3. Put the CSS in the project's `styles.css`. Put the JavaScript in a file called `effects.js` next to `index.html`, and load it once before `</body>` with `<script src="effects.js" defer></script>`. Put no styles and no script inside the HTML. The image accordion has no JavaScript.
4. Swap in the project's own photos, words, colors and fonts. Words come from `content.md`. Colors and fonts come from `style-guide.md`. Keep the class names so the recipe still matches.
5. Make one small change at a time. After each one, say what changed in one or two plain sentences and tell the student how to try it.

## Rules for every effect

- Phone first. Check it at 390 pixels wide before you say it is done. A phone has no mouse, so nothing may depend on hovering. Each recipe says what a finger gets.
- The words stay real text. The headline, the prices and the phone number are never inside a picture.
- Every photo has alt text that says what is in the picture. The real photo always stays in the HTML, even when dots or letters are drawn over it.
- If the visitor's device asks for less motion, the effect holds still and still shows everything. Each recipe already does this. Do not remove it.
- The page still reads fine with JavaScript turned off. Each recipe already does this too.
- Nothing moves on its own for more than a moment. No autoplay loops.
- Real photos only. AI may fix light, crop and clear the background of a real photo. It may not make a photo or change what the photo shows.
- Never add a library, a framework, a package or a link to a file on another website.
- Check it in more than one browser if you can. These were tested in Chrome. The liquid distortion and the venom button lean on SVG filters, so look at them in Safari or on an iPhone too.

## Before you say it is done

Check each line and tell the student which pass:

1. It works by double-click on `index.html`, with no server.
2. At 390 pixels wide nothing runs off the side and every tap target is big enough for a thumb.
3. It works with a finger, with a mouse and with the keyboard. The recipe says how for each.
4. The headline and the main button are still easy to read and tap.
5. Colors and fonts match `style-guide.md`. Every fact matches `content.md`.
6. No sample art, sample words or made-up phone numbers from the demo are left on the page.
7. The other rules in `AGENTS.md` still pass.

Then remind the student of the real test: show it to someone on a phone. If they have to be told what to do, make it simpler.

## Taking it out

If the student does not like it, remove the effect's HTML, its CSS block, its lines in `effects.js` and its data file if it has one. Put a plain photo or a plain list back. Say that this is fine. An effect is a choice, not a requirement.

## Credits

- The ten effect names come from Charles Liu's video "10 website effects AI won't add unless you NAME them".
- The scroll method in the exploded view (a sticky stage, one progress number, a still frame when motion is off) follows the approach described in the `scroll-scrubbed-visual-sequence` skill in MengTo/Skills, MIT License.
- All code and sample art in this skill were made for mAIn Street Academy.
