# kaimosavat.com — personal site

A single self-contained page. No build step, no dependencies, no framework. Open
`index.html` in a browser to see it; edit it in any text editor.

## Structure

Everything lives in `index.html`:

- `<style>` block at the top — all CSS, with design tokens (`:root`) at the very top
- `.masthead` — a small wordmark link plus the nav. Sticky, and **full-bleed rather than the
  centred shell**, so it sits in the actual corner of the window instead of indented to the
  reading column. `.top__head` and `.top__in` are full-bleed for the same reason, so the name and
  the caption line up under it.
- `.top__head` — the name (the page's only `h1`) and the title line, in the top-left of the front
  page. The masthead wordmark is a plain `<a>`, not a second heading, so there is exactly one
  `h1` on the page.
- `.top` — the front page: the net, one line explaining it, and the scroll cue. Sized to exactly
  one screen.
- `<main>` — then `#intro`, About, Work, School, Skiing, Elsewhere, Contact
- `<script>` at the bottom — three parts: the footer year, the masthead-height measurement, and
  the net

The front page is deliberately just the net. The name is the small wordmark in the corner rather
than a big headline in the hero, so there is only one `h1` on the page and it stays visible as you
scroll.

## Design notes

The page is deliberately built to read as typeset rather than templated, because the generic
"AI-generated portfolio" look has become recognisable. Specifically, it avoids:

- **Inter / JetBrains Mono / Instrument Serif**, the default trio those tools reach for. This uses
  **Source Serif 4** for everything and **IBM Plex Mono** only for dates, the scroll cue and the
  net labels.
- numbered section headers (`01 — About`), uppercase micro-labels with wide letter-spacing,
  accent-bordered cards, pill-shaped tags, big-number stat grids, and Problem/Method/Result
  scaffolding inside project write-ups
- scroll-triggered fade-up animations and a nav underline that follows the scroll position. There
  is no scroll-driven JavaScript at all.

Instead the layout is a CV convention: **dates hang in the left margin**, content sits in a single
measured column, and project descriptions are prose paragraphs rather than bullet scaffolding.
Keep that in mind before adding a card grid back.

Two details do a lot of the work and are easy to delete by accident:

- **Paper grain.** A repeating 200px tile of fractal noise over the whole page (`body::after`).
  The `feColorMatrix` drives the turbulence into the ALPHA channel and pins RGB to near-white, so
  the tile is transparent with pale speckles. This matters on a near-black page: an `overlay` or
  `soft-light` blend compresses its variance against the dark base and effectively vanishes
  (measured: ±0.8 luma). Speckles carrying their own alpha give an 18-luma range instead, which is
  actual tooth.
- **Bowed filaments.** Every edge in the net curves slightly instead of running straight, so the
  mesh looks drawn rather than plotted.

## The copy

The prose avoids the giveaways of machine-written text. There are no em-dashes in the running copy
(the eight in the file are all date ranges like `Nov 2025 — present`), no aphoristic one-line
paragraph closers, no "not X, but Y" constructions, and none of the usual hype vocabulary.

It still has to sound like a person who is genuinely lit up by this stuff, so the energy comes from
specific detail and dry humour rather than adjectives: "I'm still a little amazed it worked",
"which I have not entirely stopped mentioning", "I have no idea whether the videos still exist, and
I hope not". If you edit the text, that's the register to match. Enthusiasm through concrete
detail, never through words like *passionate* or *incredible*.

## The net

A rotating 3D net on a plain `<canvas>`, written from scratch. No three.js, no d3, no
dependencies. The pulse behaviour is modelled on the graph at
[cs198.stanford.edu/web](https://cs198.stanford.edu/web), which uses three.js with custom shaders.

How it works:

- **380 nodes scattered through a volume**, not across a surface. Positions come from a gaussian
  (Box-Muller) with a wider x than y, so the cloud is dense in the middle and thins outward, plus
  14 deliberate outliers on long tethers. A shell layout (an even sphere) reads as a hollow
  geodesic outline instead of a cloud, which is the thing to avoid here.
- the cloud is scaled by the **90th percentile** of the node radii, not the maximum. This matters
  more than any of the size multipliers: scaling by the max lets the 14 far outliers set the
  scale, which squashes the dense core into a fraction of the canvas and is what made earlier
  versions look small. Pinning p90 lets the body fill the frame and the outliers clip at the
  edges, which is what the reference does. Raising `0.80` in `normalise()` enlarges the net;
  lowering it shrinks it.
- each node links to its **3 nearest neighbours**, giving 762 edges at average degree 4.0. Those
  crossings are what make it a net.
- a **union-find pass stitches any disconnected pieces** back to the main component. A k-nearest
  graph can come out in fragments, and a pulse would then only ever light the fragment it started
  in. With the current seed it happens to come out in one piece already, but the pass is cheap
  insurance if you change `N`, `K` or `SIGMA`.
- a **seeded PRNG**, so the cloud is identical on every load. Change `seed` for a different one.
- perspective projection; nodes vary in size and are tinted across rose, deep pink, salmon and
  pale cream so the cloud is mottled rather than one flat tone.
- every few seconds a pulse fires from a random node and spreads breadth-first while the rest
  dims. The mesh is ~17 hops across at 2.6 hops/s, so a full sweep takes about 6.5s; the pulse
  window is 9s to cover it.
- **every node carries an idea and a topic.** `TOPICS` holds 15 subjects with 434 ideas between
  them, which is more than the 380 nodes, so no idea repeats. The pool is shuffled with the same
  seeded PRNG before assignment, so subjects are scattered through the cloud rather than sitting
  in blocks, and the smaller 240-node phone build still samples every subject.
- **the topic sets the colour.** Warm pinks and golds for the maths and CS subjects, cooler
  violets and blues for physics, chemistry, skiing and sailing. All 15 pass AA against the
  background (lowest 6.46:1).
- **click a node to light up its subject.** Everything in that topic brightens and grows,
  everything else drops to 7%, and the **branch network linking the topic's members is drawn in
  the topic colour**, revealing outward over 0.9s. The topic name appears under the caption;
  empty space clears it.

  Finding those branches is less obvious than it sounds. Topics are deliberately shuffled through
  the cloud, so two nodes of the same subject are almost never neighbours — highlighting "edges
  whose two ends share a topic" lights up essentially nothing, which is exactly what the first
  version did. Instead `buildTopicPaths()` runs a BFS out from one member across the whole mesh,
  then walks every other member back along its parent pointers. The union of those walks is a
  tree through the graph that physically connects every element of the category. Verified across
  all 15 topics: every member connected, none unreachable, 83–130 of the 761 edges per topic.
  Built once per selection, never per frame.
- **the wandering pulse only runs when nothing is selected.** With a topic active the pulse is
  stopped, its wavefront cleared and the per-node dimming released, so the only thing lit is the
  category's own branch network.
- **hover reads out the idea and its topic** in a two-line tooltip.
- **scroll to zoom**, clamped to 0.55–3×. The wheel handler only calls `preventDefault` while the
  zoom is actually changing; once it bottoms out the event passes through and the page scrolls
  normally. Without that the front page would trap the reader's wheel forever.
- **drag to turn it.** The net follows the pointer while the button is down and keeps a little
  spin after release, decaying back to the slow idle drift. It does not track the mouse when you
  aren't dragging, which was the earlier behaviour.
- **it bursts out to full size on load.** `introScale` runs 0 → 1 over 2.6s on an easeOutBack
  curve that peaks at 1.036, so it overshoots 3.6% and settles, with a little extra spin while
  it expands. Skipped entirely under `prefers-reduced-motion`.
- **nodes are drawn additively** (`globalCompositeOperation = 'lighter'`), a wide faint halo plus
  a small bright core each, so overlapping glows accumulate into a bloom through the dense middle
  instead of flatly painting over each other. This is what makes it look lit rather than printed.
- on a phone the cloud is stretched vertically (`ystretch`), because it is wider than it is tall
  and would otherwise sit as a squat band with dead space above and below on a portrait screen.

The canvas is `pointer-events: auto` and sits at `z-index: 0`, under the caption at `z-index: 2`.
That is what lets you grab empty space to rotate while the caption, scroll cue and nav still take
their own clicks. `touch-action: pan-y` leaves vertical scrolling to the browser on a phone and
keeps horizontal drags for the net.

Node count drops to 240 on small screens. That's decided once at load from
`window.innerWidth/innerHeight`, so it does not change if you resize a desktop window down.

Performance and accessibility details worth knowing if you edit it:

- the canvas is `pointer-events: none` and hover is tracked on the header block instead, so text
  stays selectable
- the loop stops when the header scrolls out of view (`IntersectionObserver`) and when the tab is
  hidden (`visibilitychange`), so it doesn't burn battery in a background tab
- **anything animated by `step()` needs a fallback for when the loop isn't running.** The branch
  reveal is advanced there, so under `prefers-reduced-motion` — where the loop never starts — it
  sat at 0 forever and clicking a topic dimmed the net but drew no branches at all.
  `buildTopicPaths()` now sets the reveal straight to 1 when the loop is stopped.
- `prefers-reduced-motion` renders one static frame and never starts the loop
- a `ResizeObserver` on the header handles resizing; resizing a canvas clears its bitmap, so it
  repaints immediately afterwards
- `aria-hidden="true"`, since it's decorative and screen readers should skip it
- **the filaments are batched.** Stroking 762 curves individually was the single biggest cost per
  frame, so resting edges are bucketed by quantised alpha (14 steps) and width (4 steps) and each
  bucket is stroked as one path — about 30 stroke calls instead of 762. Only the handful lit by a
  pulse are drawn individually. The bucket arrays are allocated once and reused, so the draw loop
  allocates nothing. If you add per-edge visual variation, keep it quantisable or you lose this.
- halos are skipped for nodes below 0.26 alpha, since wide translucent fills are the
  fill-rate-hungry part. **Gate on brightness, not radius** — an earlier `rr > 0.85` test also
  stripped the glow off the phone build, where every node is scaled down.

**A warning about measuring any of this.** 2D canvas commands are recorded and flushed
asynchronously, so timing a redraw without forcing a readback measures almost nothing. Timing the
same redraw five different ways here produced 0.69, 4.66, 19.8, 29.7 and 31.5 ms, including a
figure that got *worse* after an optimisation that strictly removed work. Forcing a flush with
`getImageData` helps but still includes a full canvas reallocation, which never happens on a real
frame. If you need a real number, measure `requestAnimationFrame` gaps in a foregrounded tab and
ignore everything else.

To change what the nodes say, edit `TOPICS` — each entry is a subject, a colour and its ideas.
**Keep the total idea count at or above `N` or ideas will start repeating across nodes.** To
change the cloud, edit `N` (node count), `K` (neighbours each), `SIGMA` (the shape) and
`OUTLIERS`. To change how prominent it is, the levers are `base` and `lw` in `draw()`, and
`rad`/`cx`/`cy` in `project()`.

Not implemented: pinch-to-zoom on touch. `touch-action: pan-y` gives vertical scrolling to the
browser and horizontal drags to the net, and the wheel handler doesn't fire for touch, so phones
get rotate, tap-to-select and scroll but not zoom.

## Sizing the front page, and the scroll resistance

`.top` is `calc(100svh - var(--mast))`, so the net, the caption and the scroll cue land in exactly
one screen. `--mast` is the masthead's real height, measured in JS and republished on resize and
after the fonts settle. It is done that way because the masthead is 51px on desktop and 83px on a
phone (two rows there), and hardcoding either value in `rem` overshoots the viewport on the other.

The homescreen resistance is scroll snapping. The snap points are CSS; the snap *type* is toggled
by a small IntersectionObserver:

```css
html { scroll-padding-top: var(--mast); }
.top, #intro { scroll-snap-align: start; }
.top       { scroll-snap-stop: always; }
```

`y mandatory` while the front page is at least 5% on screen, `none` past that. Three things here
were each necessary, and each was wrong at some point:

- **`proximity` is not enough.** It reads well in the spec but the browser only snaps within a
  small threshold, so any real scroll escapes it and there is no perceptible resistance at all.
  `mandatory` is what actually holds.
- **`mandatory` cannot be left on globally**, or the long sections below pull the reader back to
  the nearest snap point. Hence the observer switching it off once the front page is gone.
- **The observer's threshold has to be low (0.05), not high.** Switching snapping off while a snap
  is still in flight aborts it and strands the reader part-way down. At `0.5` a decisive scroll
  landed 56px short of `#intro` every time.

Measured behaviour: a 120px or 300px nudge returns to 0; a 700px push lands exactly on `#intro`;
with snapping off, scrolling is free. All of it sits inside a `prefers-reduced-motion:
no-preference` guard along with `scroll-behavior: smooth`.

One related trap: **do not add `scroll-margin-top` to sections.** `scroll-padding-top` on `<html>`
already clears the sticky masthead, and the two stack, which pushed the snap position 56px short
and left a sliver of the front page on screen.

## Things to fill in before publishing

Search `index.html` for `EDIT:`

1. **The rest of the transcript.** The coursework lists are built only from what was in your
   notes: the eight APs, precalculus and Calculus I at Berkeley City College, AP Calculus BC
   through UC Scout, and the two Stanford summer courses. I never had the actual transcript, so
   your regular Berkeley High courses and year-by-year grades are not there. Paste the transcript
   and it can go in.
2. **One missing grade** — Intro to Computer Programming at BCC shows a dash.
3. **GitHub** — a commented-out link row is ready in the Contact section. Uncomment and add your
   username if you want it.
4. **Paper link** — once the paper is public, add a link in the Work entry.

The contact email is set to `kaimos09@stanford.edu`. Worth knowing: that's a Stanford Summer
Session address, so it may stop working once the program ends. Swap in a permanent address before
this is somewhere people will find it years from now.

## Changing the look

The site is **dark only**. Every color is a variable at the top of the `<style>` block:

```css
--bg:       #0a0a0e;   /* near-black, very slightly cool */
--ink:      #f3f1f6;   /* body text */
--ink-soft: #c8c3d2;   /* prose */
--muted:    #938ea1;   /* dates, labels, secondary text */
--accent:   #ff6b81;   /* rose */
--accent-2: #ff9a76;   /* salmon, currently unused in CSS */
```

Changing `--accent` does **not** recolor the net, because canvas can't read CSS variables and the
drawing code uses literal values. If you change it, search the `<script>` for `198,142,158`
(resting filaments), `255,216,222` (lit filaments), `255,107,129` (rose nodes, glow, tooltip
border), `232,110,140`, `255,154,118` and `255,226,224` (the other node tints).

One CSS gotcha if you restyle the entries: `.item__body p` is more specific than `.item__sub` or
`.item__note` on their own, so those two are written as `.item__body .item__sub` and
`.item__body .item__note`. Drop the prefix and their colors silently stop applying.

## Previewing locally

Double-clicking `index.html` works. If you'd rather serve it (closer to production):

```bash
python -m http.server 4321
```

Then open `http://localhost:4321`. (`.claude/launch.json` just wires that same command into
Claude Code's preview pane, and is harmless to delete.)

## Deploying

**GitHub Pages** (free, easiest)

```bash
git init && git add . && git commit -m "personal site"
```

Then create a repo named `<username>.github.io`, push to it, and it's live at
`https://<username>.github.io`. For a custom domain, add a `CNAME` file containing your domain and
point a DNS `CNAME` record at `<username>.github.io`.

**Netlify or Cloudflare Pages** — drag the folder onto their dashboard. Both give you a free
subdomain and free HTTPS on a custom domain.

## Notes

- The page prints cleanly (Cmd/Ctrl+P → Save as PDF) if you want a handout version. The net, the
  grain and the masthead are hidden in print and the palette inverts to black on white.
- Fonts load from Google Fonts; if that's blocked it falls back to Charter, then Georgia.
- Respects `prefers-reduced-motion`; nav is keyboard-navigable with a skip link.
- All text/background pairs pass WCAG AA (4.5:1), including the worst case where the brightest
  grain speckle lifts the background to `rgb(28,28,32)`. Lowest passing pair is 5.37:1. If you
  change `--accent`, `--muted` or the grain opacity, re-check contrast.

## Facts to double-check before this goes public

Written from your notes and `paper_draft_v0.3.md`, with a few judgment calls worth confirming:

- **The Work entry was rewritten against the paper and it was badly wrong before.** The earlier
  copy said you distilled a *reinforcement learning agent's neural network* into a single
  bet-sizing equation that "beats the traditional sizing formulas and most players in
  simulation," and that the paper was "nearly done." None of that is in the paper. The paper is
  symbolic distillation of **CFR solver** output on two toy games, its headline is a
  **retraction** of the v0.1 spurious-input-absorption claim, and the three-variable bet-sizing
  target is recovered 0/15 by gplearn and 1/15 by PySR. The site now says the equation is not
  finished. If anything above misreads the draft, tell me.
- **"Python, C++ and Java"** — C++ from CS106B and Java from AP CSA are safe; Python is inferred
  from the symbolic regression and simulation work. Change it if that's wrong.
- **Net ideas.** 434 of them across 15 topics. They're drawn from your coursework, the paper's own
  vocabulary, and your skiing/sailing/building/teaching notes, but at that volume some are
  plausible-for-your-level rather than things you've provably studied. Worth skimming `TOPICS`
  for anything that overreaches.
- **"Class of 2027"** — inferred from starting Berkeley High in Aug 2023.
- **Berkeley City College courses** — listed as precalculus, Calculus I and intro programming. Your
  notes also mentioned Discrete Math / Differential Equations / Calc 3 in a section that read like
  a suggestion rather than completed coursework, so those are left off. Add them if you took them.
- **The skiing paragraph mentions teammates not being kind** about the cork 7s. It's honest and it
  reflects well on you, but it is a public site, so it's your call whether that stays.
- **"this program already sends athletes to the Games"** — from your note that the team often sends
  athletes to the Olympics. Worth confirming before a coach reads it.
- **Net labels** — the `LABELS` array lists 32 topics. A few ("Monte Carlo", "linear systems",
  "combinatorics", "big-O") are reasonable inferences from your coursework but aren't things your
  notes state directly. Trim any that overreach.
- **Deliberately left out:** GPA and test scores (blank in your notes), the $500 vase, and the
  wallet story.
