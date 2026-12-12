# Scroll motion on marketing pages

Checked 27 November 2026. Grades: documented, practice, research, vendor, inference.

A landing page may move as the visitor scrolls: a product assembling, a
photograph opening up, a sticky scene that plays across its height, a ground
that changes colour between chapters. Done well it is the part people
remember. Done carelessly it is the generated fade-up on every block, it
delays the largest paint, and it hides words from crawlers. This reference is
how to get the first without the rest.

For product UI (apps, dashboards, settings) none of this applies: motion there
explains state changes only (`states-motion.md` section 4).

## 1. Five guarantees, checked by `render_check.py --motion`

1. **Every word and image is in the HTML.** Motion moves content; it never creates, loads or swaps it. A crawler that does not run scripts, or does not scroll, reads the whole page (documented: Google's lazy-loading guidance says content must not depend on scrolling or clicking, developers.google.com/search/docs/crawling-indexing/javascript/lazy-loading). Split headings keep the full sentence readable as one string (see section 4).
2. **The first screen is complete at the first paint.** Nothing in the first viewport starts at `opacity: 0`, and the hero's heading and image are never behind an animation or a script. Chromium skips elements at opacity 0 when choosing the LCP element (documented: web.dev/articles/lcp), so a fading hero delays LCP until the fade, which has been measured at several seconds (vendor: debugbear.com/blog/opacity-animation-poor-lcp; shopify.dev, "Don't hide the LCP image behind animations"). On load, animate decorative layers (a veil, a gradient, an image's scale from 1.04 to 1), or move text that is already visible.
3. **Visible without the enhancement.** A hidden start state exists only inside `@media (prefers-reduced-motion: no-preference)` and `@supports (animation-timeline: view())`, or in a keyframe's `from`. With scripts off, with reduced motion, in print, in a browser without scroll timelines, and in a tall viewport that never scrolls, everything is visible. Content fully in view is visible once scrolling stops.
4. **Compositor only.** Animate `transform` and `opacity`; `clip-path` and `filter` sparingly and on small areas. Never width, height, top, left, margin or anything that moves layout (layout shift counts toward CLS, poor at 0.1: documented, web.dev/articles/cls). No scroll event handlers doing work on every frame.
5. **No script by default.** CSS scroll-driven animations (`animation-timeline: scroll()` and `view()`) run off the main thread and are Baseline newly available since October 2026: Chrome, Safari and Firefox 159 (documented: web.dev/blog/web-platform-10-2026). Browsers without them get the static page, which is complete. A library (GSAP with ScrollTrigger, Motion) only for a scene CSS cannot express, loaded with `defer` or `type="module"`, never in the critical path, and still obeying 1 to 4.

Native scrolling stays. Smooth-scroll libraries (Lenis, Locomotive, fullPage)
replace the platform's scrolling, cost script and can break keyboard paging,
find-in-page and anchor links; they are a deliberate choice of the owner's, not
a default (`slop_check.py` tell `motion-scroll-hijack`; record
`"smooth-scroll"` under `deliberate` when chosen).

## 2. What makes it feel designed rather than generated

- **Choreograph by role, not by element.** One scene per page carries the story (the `states-motion.md` rule of one orchestrated moment still holds). Around it, quieter entrances. The same fade-up on every block is the tell (`dead-fade-up-everything`).
- **The scene comes from the subject.** Observed on tasteskill.dev (27 November 2026): a warm gradient "sunrise" behind the hero on load, product cards that fan into place as the demo window scrolls in, a tall sticky scene whose live demo plays across its height, and a closing sunrise at the foot. Each motion shows what the product does. For a bakery, a rack of loaves that fills as you scroll; for a log tool, lines streaming past a cursor; for a language app, a phrase whose stressed syllables light up in order. Describe the idea in DESIGN.md under Motion before building.
- **Scrub what tells a story, trigger what only arrives.** A scene tied to scroll position (scrubbed) lets the visitor control it and is legible both ways. A simple entrance runs on entry only.
- **Use the identity's motion character** (`states-motion.md`): one easing, a few durations. For scrubbed effects use `linear` timing over a short `animation-range`; the scroll supplies the easing.
- **Small distances.** Entrances travel 16 to 40px and finish by about a third of the way into view. Parallax moves an image a few percent inside its frame, never the text.
- **Exits count too.** The hero can recede as it leaves (scale down slightly, dim), and a chapter can hand over its ground colour to the next. Fading out content that is leaving is fine; content in view at rest is never faded.

## 3. Recipes

All of these are progressive: without support or with reduced motion, the page is static and complete.

**Entrance below the fold** (never on the first screen):

```css
@keyframes arrive { from { opacity: 0; transform: translateY(28px); } }
@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: view()) {
    .arrive { animation: arrive linear both; animation-timeline: view(); animation-range: entry 0% cover 28%; }
  }
}
```

Only `from` is written: the end state is the element's own style, so nothing can stay hidden. Give siblings slightly different ranges (`cover 22%`, `cover 30%`) for a stagger without a script.

**A sticky scene scrubbed by scroll** (the page's one orchestrated moment):

```css
.scene { view-timeline: --scene block; }
.scene .stage { position: sticky; top: 0; }
@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: view()) {
    .scene { height: 260vh; }               /* the room to scroll through; static pages keep their natural height */
    .scene .stage { height: 100vh; overflow: clip; }
    .scene .piece { animation: assemble linear both; animation-timeline: --scene; animation-range: contain 0% contain 70%; }
  }
}
```

The keyframes end on the finished state, which is also what the static page
shows. Write the scene's text as normal HTML inside the stage.

**Parallax inside a frame** (images only, never text):

```css
.frame { overflow: clip; }
@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: view()) {
    .frame img { scale: 1.12; animation: drift linear both; animation-timeline: view(); }
  }
}
@keyframes drift { from { translate: 0 -5%; } to { translate: 0 5%; } }
```

**A photograph that opens up** (clip-path on one image):

```css
@keyframes open { from { clip-path: inset(18% 22% round 12px); } }
.reveal-photo { animation: open linear both; animation-timeline: view(); animation-range: entry 10% cover 45%; }
```

**Reading progress or a header that settles** use `animation-timeline: scroll(root)` on a `transform: scaleX()` bar or the header's own shadow.

**Hero on load:** animate a decorative layer, not the words.

```css
@media (prefers-reduced-motion: no-preference) {
  .hero-veil { animation: lift 900ms var(--ease-out) both; }   /* a layer over the photograph */
  .hero-photo { animation: settle 1200ms var(--ease-out) both; }
}
@keyframes lift { to { opacity: 0; } }
@keyframes settle { from { scale: 1.04; } }
```

**A living hero: the hero's motion comes from this business.** A hero can
open as a complete still and, once the page has loaded, gain one quiet piece of
motion. What moves is never chosen from a menu of effects and never carried
from one project to the next: it is derived from this brand's identity and
recorded in DESIGN.md under Motion with its reason. Find it by asking, in
this order, and stop at the first answer that is true and specific:

1. **Is there a living detail in the subject's real world?** Something
   photographable that moves and that only this business would show: the
   thing in its name, the material it works with, the place it happens, the
   moment its customer is waiting for. Write the candidate and the reason
   ("the name is a river, so the hero is the river at dawn with the water
   moving"). If the reason would fit a competitor, it is not a reason.
2. **Can the product perform?** For software, the product doing its real job
   in its own window (section 3b) usually beats any footage.
3. **Can the identity itself move?** The brand mark drawing itself once, the
   display type settling into its tracking, the ground colour warming like the
   lighting in the subject's world, a diagram of the real process filling in.
   It moves the identity's own elements, with the identity's easing.
4. **None of these is true?** A still hero with a quiet settle on load (the
   "Hero on load" recipe above), or no motion at all. A still that says
   something beats motion that says nothing; never add stock clips, abstract
   loops, particles or a borrowed creature to fill the gap.

Whatever is chosen passes three tests before it is built: it shows something
about this business; it would look wrong on a competitor's page; it still
reads at a glance when frozen on its first frame.

When the answer is footage (question 1), use the swap pattern: a still is
the first paint, and a short silent loop of the same shot replaces it after
the page has loaded.

```html
<div class="hero-scene">
  <img class="hero-still" src="hero-1440.webp" srcset="hero-800.webp 800w, hero-1440.webp 1440w, hero-2000.webp 2000w"
       sizes="100vw" width="1440" height="928" alt="[what the scene shows, in the subject's words]" fetchpriority="high">
  <video class="hero-loop" data-hero-loop muted loop playsinline preload="none" aria-hidden="true" tabindex="-1">
    <source data-src="hero-loop.webm" type="video/webm">
    <source data-src="hero-loop.mp4" type="video/mp4">
  </video>
</div>
```

```css
.hero-scene { position: relative; }
.hero-loop { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; opacity: 0; transition: opacity 900ms var(--ease-out); }
.hero-loop.is-playing { opacity: 1; }
```

```js
// inline, after the markup; no library
const v = document.querySelector('[data-hero-loop]');
const still = matchMedia('(prefers-reduced-motion: reduce)');
if (v && !navigator.connection?.saveData) {
  let inView = true;
  const sync = () => (still.matches || !inView || document.hidden) ? v.pause() : v.play().catch(() => {});
  const load = () => {
    if (v.dataset.loaded || still.matches) return;
    v.dataset.loaded = '1';
    v.querySelectorAll('source').forEach(s => (s.src = s.dataset.src));
    v.load();
    v.addEventListener('playing', () => v.classList.add('is-playing'), { once: true });
    sync();
  };
  new IntersectionObserver(([e]) => { inView = e.isIntersecting; sync(); }).observe(v);
  still.addEventListener('change', () => { load(); sync(); });
  document.addEventListener('visibilitychange', sync);
  document.readyState === 'complete' ? load() : addEventListener('load', load, { once: true });
}
```

The rules that make it cost nothing:

- **The still is the LCP element**: eager (never `loading="lazy"`),
  `fetchpriority="high"`, sized, with a real `alt`.
- **The loop is the same frame as the still**, cut so its first frame matches
  the photograph, so the swap is invisible apart from the motion starting.
  Fade the video's opacity in only after its `playing` event.
- **Nothing is fetched before `load`**: sources live in `data-src`,
  `preload="none"`. Skip the video for reduced motion and Save-Data, pause it
  when the hero leaves the screen or the tab is hidden.
- **Small and silent**: muted, a seamless loop of 4 to 8 seconds, ideally
  under about 1.5 MB as WebM (VP9 or AV1) with an MP4 fallback, encoded at the
  width it is shown. `aria-hidden` because the still's `alt` already says what
  the scene shows.
- **Text stays legible over every frame**: check the headline's contrast
  against the brightest and darkest frames, not only the still; keep the
  moving part out of the headline's block, or let it pass behind it briefly.
- **Where the footage comes from**: the owner's own shot, a free library with
  video (Pexels and others, `imagery.md`) credited in DESIGN.md, or a
  generated clip only when it is labelled as such to the owner and passes the
  three tests above. A drawn or CSS-animated stand-in for a real creature or
  object is still the `image-drawn-art` tell.
- **Echo it once, if at all**: the closing call to action may reuse the hero's
  still, which ties the page together without a second animation.

**If a script is unavoidable** (a scene CSS cannot express): put the hidden
start state under a class the script adds (`html.motion .x { ... }`), add the
class from a tiny inline script, use IntersectionObserver or the library's
trigger with `once` for entrances, mark listeners `{ passive: true }`, load the
library with `defer`, and keep the no-script page complete.

## 3b. The product performs: motion as a demonstration

Learned from studying well-made product pages (motion read from their
stylesheets, scripts and timed frames, section 5b; described in our own
words). The strongest ones barely move the page: no scroll-linked parallax,
no section fades, a still headline. The motion lives *inside the product
windows*, which act out the product's real work, so the motion is the
explanation rather than decoration. When the product is software, prefer this
to any scroll scene. The beats, chapters and sample data always come from
this product: its real actions, its real steps, its customer's world.

**1. A timeline engine for the hero demo.** The hero window plays one
realistic session as a script of beats, each with a kind and a duration.
The kinds below suit a chat or agent product; for another product they are
its own actions (a file uploading, a filter applied, a chart redrawing, an
order moving to "shipped"). Timings that read well:

| Beat | What the visitor sees | Timing |
| --- | --- | --- |
| user | the prompt types itself into the composer, then sends as a bubble | 260 ms + about 34 ms per character, held 380 ms, then 650 ms before the next beat |
| step | a tool step appears with a shimmer on its label and a spinner, then turns into a tick | its own working time, then 220 ms |
| approve | an approve button appears and presses itself (a 93% scale dip) | done after 1.3 s, next beat after 2.2 s |
| answer, table, card | text, table rows or a result card rise in | about 900 ms each |

Under the window, a numbered rail of the chapters (the product's own stages,
named in its own words) fills as the clock passes each one and can be clicked to jump
there. The conversation scrolls itself with `translate3d`, not
`scrollTop`. At the end it fades for about half a second and starts again. The
clock is `requestAnimationFrame`, capped at 64 ms a frame so a stalled tab
does not skip beats, and it runs only while a quarter of the window is in
view, the tab is visible and reduced motion is off. With reduced motion it
jumps straight to a finished chapter: a complete, still screen.

How to write your own (in your own code, for your own product):

```js
// beats come from the markup: <div class="beat" data-kind="user|step|approve|show" data-ms="1400" data-text="...">
const beats = [...stage.querySelectorAll('.beat')];
let t = 500; const plan = [];
for (const b of beats) {
  const k = b.dataset.kind, ms = +b.dataset.ms || 900;
  if (k === 'user') { const dur = 260 + b.dataset.text.length * 34; plan.push([t, () => typeInto(b, dur)]); t += dur + 380;
                      plan.push([t, () => b.classList.add('on')]); t += 650; }
  else if (k === 'step') { plan.push([t, () => b.classList.add('on')]); t += ms; plan.push([t, () => b.classList.add('done')]); t += 220; }
  else { plan.push([t, () => b.classList.add('on')]); t += ms; }
}
// a rAF clock advances `now`, runs every plan entry whose time has passed,
// pauses when the stage leaves view (IntersectionObserver, threshold .25) or the tab hides,
// and loops after `t + 1200` ms. Reduced motion: run every entry up to a chosen chapter at once, no clock.
```

Every beat is real HTML already in the page, in its finished state; the
script only removes and re-adds `on` classes. A crawler, a screen reader and
a visitor without JavaScript read the whole finished conversation.

**2. Scenes that assemble in the order the work happens.** Below the hero,
each product panel has a short choreography script: a list of `[selector,
delay, stagger, kind]`. Rows of a results table rise in one after another,
then a popover card with its own rows, then the check marks, then a fit-score
bar grows. The order *is* the product's process. Four kinds of entrance,
one easing (`cubic-bezier(0.22, 1, 0.36, 1)`, a long soft settle) for all:

| Kind | Move | Duration |
| --- | --- | --- |
| rise | opacity 0 and 14 px down to rest | 650 ms |
| line | opacity 0 and 6 px down (lines of text, table rows) | 500 ms |
| card | opacity 0, 16 px right and 24 px down, scale 0.97 | 800 ms |
| check | opacity 0, scale 0.72 | 420 ms |
| meter | `scale` from 0 to 1 on the x axis, from the left | 650 ms |

Staggers are short (65 to 150 ms between siblings), so a whole panel is built
in about 1.5 seconds. Headings and copy blocks beside the panels get only the
plain rise.

The safety rules that make it free, worth copying as rules:

- **Web Animations API with `fill: 'backwards'`.** The hidden state exists only
  while the animation runs; the element's resting style is the finished, visible
  one. If the script fails or never runs, everything is simply there. No CSS
  class hides anything.
- **Never animate what was already on screen.** The observer skips an element
  whose *first* report says it is already in view, so the first screen and a
  reload halfway down the page are complete immediately; only things scrolled
  into view assemble.
- **Once.** Each element is unobserved after it plays.
- **Focus wins.** If focus is inside a panel, it does not animate; any
  `focusin` finishes every running animation at once.
- **Reduced motion and leaving the page cancel everything** (`change` on the
  media query, `pagehide`).

**3. Small, consistent micro-motion everywhere else.** Buttons and tabs
change colour and `scale` in 150 ms `ease-out`; the menu icon morphs with a
slight overshoot (`cubic-bezier(0.34, 1.56, 0.64, 1)`); dialogs enter at
180 ms rising 8 px; a "live" dot in the voice section pulses a fading ring
every 2 s; slideshows show a 5-second linear progress fill on the active
step. All of it sits inside `prefers-reduced-motion: no-preference`.

**What to take**: one easing for the whole page, motion that performs the
product's real job in its real order, a pausable and seekable timeline for
the hero, and entrances that can never leave anything hidden. **What to leave**:
blur in entrances (`filter: blur()` on many rows is costly on weak phones;
prefer opacity and translate) and a typing effect for anything but a prompt
being written in a chat box (`dead-toy-motion` still applies to headlines).

## 4. Words that move

- Split a headline into words or lines, not letters, and keep the sentence intact for assistive technology and crawlers: the visible spans carry `aria-hidden="true"` and the element keeps the full text (`aria-label` on a heading is read by some screen readers but not all, so prefer a visually hidden copy of the full sentence).
- Never animate the hero heading's opacity from 0. Move it from visible, or leave it still and move the picture.
- No typewriter or count-up (`dead-toy-motion`).

## 5. Checking it

```bash
python3 scripts/render_check.py page.html --widths 1440 --motion --out shots
```

It measures LCP and its element (and fails a lazy-loaded LCP image), layout
shift and long tasks during load and a slow scroll, text in the first screen
invisible at load, content in view still invisible when scrolling stops,
anything hidden under reduced motion, with scripts off, or in a tall viewport,
text that exists only after JavaScript, smooth-scroll and render-blocking
motion libraries. It saves frames at four scroll positions: open them, because
the in-between states are the design. A local file gives a floor for the
timings; check a deployed page with PageSpeed Insights or the Chrome UX Report.

`slop_check.py` flags unguarded hidden start states (`motion-hidden-start`),
smooth-scroll libraries (`motion-scroll-hijack`), scroll handlers
(`motion-scroll-handler`) and the same reveal everywhere
(`dead-fade-up-everything`).

## 5b. Studying motion on a reference page

Screenshots flatten motion: a still of a page that moves well looks like any
other page. When the owner points at a site for its motion, record it:

1. **Read the motion the page declares.** In the browser, walk every
   stylesheet (including rules nested in `@media` and CSS nesting) and list
   `@keyframes`, every `animation`, `transition`, `animation-timeline` and
   delay, and the set of easings. `document.getAnimations()` lists what runs
   right now. This gives exact durations and curves, and shows whether motion
   is scroll-linked (`animation-timeline`) or triggered.
2. **Read the scripts that drive it.** Search inline and bundled scripts for
   `IntersectionObserver`, `requestAnimationFrame`, `.animate(`, `matchMedia`
   and `prefers-reduced-motion`. Note the triggers, the guards (reduced motion,
   Save-Data, hidden tab, focus) and any choreography tables. Describe them in
   your own words; never paste their code into a project.
3. **Log the timeline.** A `MutationObserver` on the animated region that
   records class and attribute changes with `performance.now()` for 30 to 60
   seconds shows the sequence of beats and their spacing.
4. **Capture frame bursts.** Scroll a section just into view and take frames at
   0, 0.4 and 1.5 seconds; for a looping demo, frames every one to two seconds
   through a full loop. For a video layer, note its source, size, length and
   loading attributes. Where a screen recorder is available, record 10 seconds
   of scrolling as well.
5. **Write down the motion character**: what moves (the product, the picture,
   the page), the easing, the distance, the stagger, what is never moved, and
   what happens with reduced motion. That character, not the code, is what goes
   into the new project's DESIGN.md under Motion.

## 6. Checklist

- The scene is named in DESIGN.md under Motion with the subject it shows.
- First screen complete at the first paint; the LCP element never fades in, and the LCP image is eager with `fetchpriority="high"`.
- Every hidden start state is inside the reduced-motion and `@supports` guards (or the keyframe's `from`).
- Only transform, opacity and small clip-paths move; no layout shift.
- No script for motion, or a deferred one with a reason. A living hero loop loads only after `load`, never under reduced motion or Save-Data, and pauses off screen.
- `render_check.py --motion` passes; the scroll frames were opened and judged.
