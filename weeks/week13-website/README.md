# Week 13: Live Demo

**Group 1 (Will Jedrzejczak, Cole Walther, Dilpreet Gill).**

A walkthrough of the attack and the defense in twelve steps. The first ten tell the story. The last two
are experiments the reader can change, drawn from the paper's own result files.

Built page: **`index.html` at the repository root**, served by GitHub Pages.

## What is here

| File | What it is |
|---|---|
| `template.html` | The demo: markup, styles, SVG stage and animation, with a `/*__DATA__*/null` placeholder |
| `build_site.py` | Reads the result CSVs, injects them as JSON, writes `index.html` at the repo root |
| `assets/` | Icons, fonts, the link preview image, and the licenses for the icons and fonts |
| `cn0_distribution.json` | CN0 histogram, precomputed from the raw dataset (kept for reuse; the current demo does not draw it) |
| `dev_screenshot.py` | Dev-only helper: drives a real, persistent headless Chrome over the DevTools protocol and waits in true wall-clock time before capturing a screenshot. See the tooling lesson below for why this exists. |

## Rebuilding

```bash
python weeks/week13-website/build_site.py
```

Run it after any experiment rerun. The outcome figures come from the exported CSVs, so the demo
cannot drift from the results. Needs `pandas` (in the repo's `requirements.txt`).

The builder refuses to emit a broken page. It fails on a missing data placeholder, on any duplicate
element `id`, on any `id` the script reaches for that does not exist, and on any icon the page names
that is not in its sprite. The `id` guards exist because
a duplicated `id="fleet"` on both a `<section>` and the grid inside it silently destroyed a whole
section during development: `querySelector` returned the section, and writing into it wiped the
heading, controls and metrics with no console error.

## Controls

- **Next / Back**: go at your own pace. Arrow keys work too.
- **Progress bar**: click any segment to jump to that step. Adding `#8` to the address opens step 8.
- **Play**: advances every six seconds and stops where the experiments begin.
- **Start over**: back to the opening screen.

The narrative runs: the fleet, local training, updates going up, merging, two drones revealed as
compromised, what those two actually do, the backdoor landing, the coordinator switching to its own
exam, the two liars failing it, and their influence going to zero. Then the reader can hijack more
drones, or make the drones' data differ until the defense stops working.

## Round 10: black theme, drawn drones, and the paper's numbers

- **The paper's numbers.** The page showed the July run from week 11. It now reads the week 14 run,
  which is the one the paper reports, so the figures match Table I to the last digit.
- **Two experiments.** Step 11 varies the number of hijacked drones (Figure 2 of the paper). Step 12
  varies how different the drones' data is (Figure 3), which is where the defense stops catching
  them. Showing where it fails is the point.
- **Drones drawn in code.** The photographs came from the web, so they are gone. `craftSVG()` draws
  each aircraft, with spinning rotors and a red version for the hijacked ones.
- **The coordinator is a radar scope.** Its sweep speeds up and turns amber during the exam, and its
  color and wording follow the story.
- **Black, with color only where it means something.** Red is the attacker, amber is the exam, green
  is a clean model. Everything else is black, white or gray.
- **Wires you can follow.** Lines to the back row used to pass behind the front row. They now run
  down the gaps between drones, and updates travel along them.
- **An opening screen, a link to the paper, and a preview image** for when the link is shared.

One bug fixed on the way: timers from a step kept running after you left it, because the `alive`
flag that was meant to stop them was set back to true on the same tick. Clicking quickly could drop
a FLAGGED label onto the wrong step. Timers now belong to the step that set them.

The sections below are the record of earlier rounds, so some of what they describe is gone.

## Round 9: real airframes, and a mobile layout that is not just a squeezed desktop

The drones were line-art glyphs. They are now photographs, which also carries the story's turning
point: an intact white airframe becomes a visibly different black one the moment a drone is revealed
as compromised. A border colour change said the same thing, but this reads from the back of a room.

- **Embedded, not linked.** `build_site.py` crops each source photo to its opaque bounds, downscales
  it to 320px (they render at ~150px at most, so the originals were roughly five times the bytes for
  no visible gain) and inlines it as a WebP data URI. The built page stays a single self-contained
  file that works from `file://`; the two photos add about 42KB.
- **One geometry table.** Card, image, label, bar, hub and badge measurements for both layouts now
  live in a single `LAYOUT` object rather than being scattered as literals through `build()`. The
  links, the flying packets and the annotation badges anchor to card and hub *edges* computed from
  that table, so resizing a card no longer leaves them pointing at where the card used to be.
- **Phones stack instead of overlaying.** The readouts and the caption used to float on top of the
  stage, which forced the portrait viewBox to reserve a large blank band at top and bottom for them.
  That reserved space was the single biggest source of dead margin on a phone, and it was where
  every caption/stage collision fixed in earlier rounds came from. `main` is now a flex column on
  phones: readouts, stage, caption. The stage simply takes what is left, and overlap is structurally
  impossible rather than merely tested for.
- **The readouts sit above the stage, not below it.** They are empty on eight of the ten steps, and
  the row is deliberately always reserved so the layout cannot jump when the numbers arrive (the
  same reasoning as the caption height and the `#src` width). Placed under the stage that reserved
  row read as a hole in the middle of the page; under the header it reads as breathing room.
- **Portrait viewBox matched to its real box.** 588x778 is close to the aspect a 390px phone
  actually leaves for the stage, so almost nothing is lost to letterboxing. The previous portrait
  box was far enough off that the fleet floated in wide empty margins.

### Two bugs this surfaced

Making `.cap` a static flex item on phones silently broke the caption measurement from Round 2. The
offscreen probe had been getting its width from `.cap`'s own `width:min(720px,92vw)` rule; with that
rule gone on phones, an absolutely positioned probe fell back to shrink-to-fit, laid every caption
out on one line, and measured 61px for text that needs 98px. Nothing looked wrong only because the
leftover `min-height:100px` floor happened to cover it. The probe now copies the real card's
rendered width instead of depending on a CSS rule that only one of the two layouts sets.

The portrait rows were also packed tighter than a badge is tall, so `FLAGGED` landed on the row
above, and the coordinator's exam badge had nowhere to go in the 14 units between the hub and the
first row. Rows were re-derived with a 32 unit gap, and the hub badge takes a signed per-layout
offset so it hangs below the hub on a desktop and sits above it on a phone. Both were caught by
adding pairwise badge-versus-card overlap and a caption-clipping check to the QA harness; neither
was visible in a casual look at the page.

## Colours and icons

Black background, `#FAFAFA` text, grays for everything secondary, and three signal colors: red
`#FF4D4D`, amber `#FFB224` and green `#3DD68C`. The CSS variables at the top of `template.html` and
the `TONE` table in the script hold them.

Icons are [Phosphor](https://phosphoricons.com) and the typeface is
[Geist](https://github.com/vercel/geist-font), cut down to the characters the page uses. The builder
inlines both, so the page stays one file with no outside requests. To add an icon, drop its SVG in
`assets/icons` and use it by file name.

## Layout

- **1080px and wider:** the fleet on the left, the story and controls on the right.
- **Narrower:** the story moves under the fleet. The fleet keeps one height for every step, and only
  the text scrolls if a small screen runs out of room.
- **Phones:** the fleet is drawn at close to phone size (`LAYOUT.compact`), so its labels stay
  readable. A phone on its side keeps the side panel.

The layout re-checks itself on every render as well as on resize, because some embedded viewers
change size without firing a resize event.

## Round 2: reported issues, branding, and motion

Three things reported after the first QA pass, plus one nice-to-have.

- **The caption card could shift.** It used `min-height`, a guess that happened
  to cover every caption at the widths first tested. At other widths a longer
  sentence can wrap to a third line and the box grows past its floor: a real,
  if narrow, bug. Replaced the guess with a measurement: an offscreen probe
  carrying the same `.cap` class (so it inherits the exact width and
  breakpoint rules) is laid out with every step's text, the tallest result
  becomes a true fixed height, and it is remeasured on resize. Verified
  constant across all ten steps at 1280, 1000, 900, 770, and 390px.
- **The readouts popped in instead of fading.** They were toggled with
  `display:none -> flex`, which is instant by definition. Replaced with a
  CSS opacity and transform transition. (An earlier round had deliberately
  avoided this because a *JS-driven* rAF fade stalled under the tool used to
  QA the page, i.e. a hidden or virtual-time-budget browser pane does not
  composite frames; a plain CSS transition does not have that dependency and
  was confirmed to fade in smoothly under real wall-clock conditions.)
- **Branding.** The header now carries a "JMU Capstone" tag, the paper's full
  title, and all three names (Will Jedrzejczak, Cole Walther, Dilpreet Gill).
  Mobile drops the long formal title and keeps the tag and names.
- **Restrained motion.** Each drone idles with a small desynced vertical
  float (a few px, staggered per drone so the fleet does not bob in
  lockstep); the sending drone gets a brief pulse when its packet launches;
  the coordinator carries a soft breathing halo while it is actively running
  its exam. All of it is skipped under `prefers-reduced-motion: reduce`.

### A layout bug the fixes exposed

Adding the branding row made the header taller, which shrank `main`'s
available height. At one specific window size (1000x640) that was enough to
close a 2px gap between the bottom drone row and the caption card that had
never been a problem before. Fixed by shifting the whole landscape fleet
layout up inside the viewBox, which buys back clearance regardless of
exactly how the SVG ends up scaled, and reverified across the full width
range.

### A second collision, found only by sweeping the width range methodically

At intermediate window widths (roughly 761 to 1080px) the SVG stage renders
at a scale where the landscape fleet's left column can sit close enough to
the left edge to collide with the spacious left-column HUD; the HUD is fixed
CSS pixels while the stage scales continuously with width, so a single
breakpoint could not keep them apart everywhere. Fixed by giving the HUD its
own, wider breakpoint (1080px) for switching to the same compact top-row
style already used on phones, independent of the fleet's own portrait or
landscape breakpoint (760px). Confirmed clear at 1280, 1120, 1000, 900, 770,
and 390px.

### A tooling lesson worth recording

Headless Chrome's `--virtual-time-budget` and this tool's hidden preview pane
both freeze CSS transition and animation timelines at their starting value,
which made the HUD fade look permanently broken in-tool even though the CSS
was correct. Confirmed the CSS was right (inline `style="opacity:1"` was
also being ignored, and `getAnimations()` showed the transition stuck at
`playState: "running"` without progressing) and re-verified with a small
script that drives a real, persistent headless Chrome over the DevTools
protocol and waits in true wall-clock time before capturing: the fade
completes normally. Screenshots taken through a frozen timeline cannot be
trusted to show whether an animation finishes; only a live, composited
session can.

## Rounds 3-7: small, individually-verified polish passes

After Round 2 shipped, further requests came as one open-ended instruction: keep improving the
visuals in small steps rather than batching everything into one large change. Each round below was
its own commit, re-verified against the QA checklist below at 1280px and 390px before moving on.

- **Round 3.** Buttons scale down slightly on `:active`, and the whole page fades in on load instead
  of snapping straight to full contrast. Both are pure CSS and respect `prefers-reduced-motion`.
- **Round 4.** A thin gold underline sits under the purple header, echoing the "JMU Capstone" tag's
  gold instead of leaving the header a single flat color. Collapsed two overlapping `button`
  transition rules into one explicit-property rule (the second, all-encompassing shorthand had been
  silently discarding the first). Step captions now dip and fade back in on every step change instead
  of swapping text instantly, using the same fade language as the HUD.
- **Round 5.** The annotation pills ("Poisoned data - Amplified update - False accuracy", "FLAGGED")
  used to appear fully opaque the instant they were drawn, the one place left that still popped
  rather than faded. Gave them the same CSS-transition-driven opacity fade as the HUD and caption,
  which (per the tooling lesson above) survives a backgrounded tab where a rAF-driven fade would not.
- **Round 6.** The travelling update "packets" fade in over the first ~12% of their flight and fade
  out over the last ~20%, instead of popping into existence and being deleted outright on arrival.
  Reuses the same per-frame loop that already drives their position, with an added opacity term.
- **Round 7.** The drone and coordinator cards on the stage were the last flat-looking element on the
  page: the HUD and caption already carry a soft shadow, so the stage cards got a matching
  purple-tinted `drop-shadow` filter.

Every CSS-transition-based change in this list was spot-checked with `dev_screenshot.py` in addition
to the structural QA pass, since a `getComputedStyle` check run through this session's own tooling
cannot be trusted to show whether a transition actually completes (see the tooling lesson above).

## QA

The demo was checked by driving all ten steps at 1280px, 390px and 360px and asserting, at each
step: no horizontal overflow, no page scroll, no overlap between the caption card and anything on
the stage, no overlap between the readouts and the stage, a caption card of constant height, no
lowercase on-stage labels, and no em dashes anywhere. Things that pass are not interesting; these
are the ones that did not, and what they turned out to be:

- The caption card shifted a couple of pixels between steps whose text wrapped to two lines. Fixed
  with a fixed minimum height and centred content.
- The annotation pills collided with the caption on two steps, and the readout panel overlapped the
  leftmost drone. Both were real overlaps, found by the automated check rather than by eye.
- The readouts and the annotation pills faded in through `requestAnimationFrame`, which is paused
  whenever the tab is not painting, leaving them stuck invisible. Both now render opaque.
- The headline could overflow on a narrow screen depending on which font the device substitutes, so
  small screens get a shorter headline that cannot overflow at all.

One caveat on the screenshots used during review: headless Chrome substitutes a wider fallback font
than the real system stack, so captures exaggerate text width and show clipping that a live browser
does not. Geometry was therefore verified by measuring elements in a real browser rather than by
trusting the images.

## What is measured and what is not

The three results are **measured**, read from `week14-conference-paper/results/baseline_comparison.csv`
(mean over seeds 42, 7, 123), the same run as Table I of the paper. The per-drone influence bars come
from `client_flagging_table.csv`, and the two experiments from `attacker_count.csv` and
`noniid_dirichlet.csv`, all in the same folder.

The **stage sequence is choreography, not data.** We did not export a per-round trace, so the ten
stages narrate the mechanism and reveal the measured end-of-training outcome at the two points where
it matters: stage 7 (undefended) and stage 10 (defended). No intermediate values are invented.

Two honesty details are built into the display:

- The raw "triggered signals waved through" rate is shown next to **an honest model's own rate
  (63.7%)**. Without that, 61% under the defense looks alarming, when in fact it is the unattacked
  baseline: the trigger value sits inside the ordinary safe range by design, so even a clean model
  misses many of these. The attacker's *gain* is the meaningful number, which is why it is the
  largest one on screen.
- Trust bars show an equal 0.100 share whenever the trust layer is inactive, because that is what
  plain averaging actually does, rather than implying the coordinator scored anyone.

## Publishing

`index.html` sits at the repository root. Enable GitHub Pages (Settings → Pages → Source: deploy
from branch, `main`, `/root`). `README.md` still renders on the repository landing page; the two do
not conflict.
