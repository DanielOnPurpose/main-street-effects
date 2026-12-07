# mAIn Street effects

A Codex skill with ten website effects for small business sites.

It is plain HTML and CSS with a little JavaScript. No libraries. No installs. No programs to run. No links to other websites.

It was made for the students of mAIn Street Academy in Elsa, Texas. Each student builds a real website for a local business.

## The ten effects

| Effect | What it does | Good for |
| --- | --- | --- |
| Exploded view | Scroll, and one product pulls apart into named parts | A torta, a raspa, a gift basket |
| Before and after hero | Drag a line across two photos of the same job | Lawn care, detailing, cleaning, hair |
| Liquid distortion | The photo ripples like water where you point or tap | Food, flowers, fresh paint |
| Venom button | Goo stretches from the button toward the mouse | The one main button on a bold site |
| Spiral gallery | Small photos spiral around the headline and turn as you scroll | Flowers, cakes, nails, plants |
| Particle portrait | A photo made of dots that scatter and come back | The owner, or one product |
| Image accordion | Tap one photo and the others squeeze to make room | 3 to 6 services or menu groups |
| ASCII animation | A short video drawn with letters | One clear movement, like a tortilla press |
| 3D parallax | A flat photo feels deep as you move or scroll | One photo with a clear front and back |
| Dither explosion | A photo made of tiny squares that burst when you touch it | A sign, a product, a flower |

Each one has something for a finger, since a phone has no mouse. Each one still shows everything with JavaScript turned off and with motion turned off on the device.

They were tested in Chrome. Look at the liquid distortion and the venom button in Safari or on an iPhone before you rely on them.

## Add it to Codex

1. Copy this link:

   `https://github.com/DanielOnPurpose/main-street-effects/tree/main/skills/main-street-effects`

2. Check it before you install it. Paste the link into Codex and ask it to read every file and tell you what the skill does, who made it, and whether it runs anything. Students: use the prompt called "Check a skill before I install it" in your guide.
3. If the check comes back safe, ask Codex to install it:

   `Install this skill so I can use it in Codex: [PASTE THE LINK]`

4. If the skill does not show up, close Codex and open it again.

## Use it

Ask for one effect by name and say which photos to use. For example:

- `Use the main-street-effects skill. Add a before and after hero to my site. My photos are images/yard-before.jpg and images/yard-after.jpg.`
- `Use the main-street-effects skill. Turn my services section into an image accordion.`

The skill tells Codex to:

- add one effect to a page, not ten
- check that the effect fits the business first
- use only real photos that are already in your project
- follow your project's `AGENTS.md` if the two do not agree

## The dot maker

Three effects (particle portrait, dither explosion and ASCII animation) need a small data file made from your photo or video. The dot maker page makes it: `skills/main-street-effects/assets/tools/dot-maker.html`. It runs in your browser. Your photo never leaves your computer.

## See the demos

Download this repo, then open `skills/main-street-effects/assets/demo/index.html`. A double-click is enough.

The art in the demos is sample art, and the businesses and phone numbers are made up. Do not use them on a real site.

## What is in here

- `skills/main-street-effects/SKILL.md`: the instructions Codex reads.
- `skills/main-street-effects/references/`: one recipe for each effect, and one for the dot maker.
- `skills/main-street-effects/assets/demo/`: a working demo page for each effect, plus the sample art and sample data.
- `skills/main-street-effects/assets/tools/`: the dot maker page.

## Credits

- The ten effect names come from Charles Liu's video "10 website effects AI won't add unless you NAME them".
- The scroll method in the exploded view follows the approach described in the `scroll-scrubbed-visual-sequence` skill in MengTo/Skills, MIT License.
- All code and sample art here were made for mAIn Street Academy.
