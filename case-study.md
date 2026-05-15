# Loom

## The idea I kept pretending didn't count

Every time I opened my notes, it was there: "ambient study timer, mood-based, nice visuals." I'd look at it and think — this is too small, too personal, it doesn't solve a big enough problem to be a real project. So it kept sitting there while I worked on things that felt more "portfolio-appropriate."

The thing I kept circling back to: why do all study timers feel like they're punishing you for being distracted? The Pomodoro format is fine structurally, but it's cold. It treats focus like a discipline problem. I wanted something that felt like choosing to be in a certain space, not being told to sit down and work.

So I started building it. Poorly at first, then less poorly.

---

## What it does

Pick a mood, set a duration, and the app creates an atmospheric visual environment for your session. The timer runs in the background of that atmosphere. When time's up, it eases you out rather than throwing a notification in your face.

The four moods aren't just visual labels — each one has a slightly different implied rhythm.

| Mood | Vibe | Colors | Default |
|---|---|---|---|
| **Deep Work** | Cool, minimal, disappears into the background | Deep navy → slate | 60 min |
| **Creative Flow** | Indigo and warm, a gentler frame | Muted indigo → soft purple | 45 min |
| **Chill** | Amber warmth, very slow animation | Warm umber → muted amber | 30 min |
| **Sprint** | Crisp, higher contrast | Charcoal → dark slate | 25 min |

Visuals are CSS gradient animations and SVG particles — no video backgrounds, no heavy assets. It loads fast and runs locally in the browser.

**The flow:**
1. Mood picker — pick a mood, see the visual direction shift
2. Session setup — choose or adjust duration, optionally add a task label
3. Focus mode — full-screen atmosphere, timer tucked in, no chrome
4. Session complete — soft summary, extend or close

---

## What I was trying to solve

### The starting problem

Mainly: the friction of starting. I kept putting off study sessions because opening a timer and starting felt like admitting I was about to be unproductive for the next hour. Which is absurd, but that's the honest version.

I wanted something that felt more like choosing a space than setting an alarm. The mood picker is the whole interaction — it's the decision point that makes the session feel intentional before it starts.

### The secondary problem

Ambient UI as a design space. I'd been doing component work where everything is functional, accessible, and clean — which is good — but I'd never built anything where the feeling of the interface was the actual product. I wanted to take aesthetic sensibility seriously as a design skill, not just a preference.

---

## Key decisions

### Mood picker as home screen

Most timers open to a timer. I put the mood picker first because it makes the session feel chosen rather than defaulted into. It's a small framing shift but it changes how you relate to what you're about to do.

### No gamification

No streaks, no badges, no leaderboards. The data it tracks is yours — session history, total focus time, which moods you use — but it's not weaponized against you. "Nice work" on session complete is the full extent of the encouragement. I didn't want the app making you feel guilty for missing a day.

### Timer in focus mode

The timer is visible but not prominent. Large enough to glance at without hunting, small enough to fade into the background. An anchor, not a distraction. Everything else disappears; the atmosphere wraps around it.

### CSS and SVG over heavy assets

The gradient animation is four divs with keyframes on background-position. The particle field is an SVG pattern animated with CSS transforms. Fast, responsive, no asset pipeline, runs offline. That last part was important to me — if I'm using it to actually focus, it shouldn't break when my wifi drops.

---

## Technical approach

Single HTML file with vanilla JS and CSS. No framework, no build step. LocalStorage for session history. DM Sans for UI text, DM Serif Display for the timer numerals — it gives the numbers a watch-like quality without being cold.

### The gradient breathing effect

```css
@keyframes breathe {
  0%   { background-position: 0% 50%; }
  50%  { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.ambient-layer {
  background: linear-gradient(135deg, var(--from), var(--to));
  background-size: 400% 400%;
  animation: breathe 8s ease-in-out infinite;
}
```

The breathing loop runs at 6–10 seconds per cycle. Slow enough that the eye settles into it rather than consciously noticing the animation.

### Particle field

SVG circle pattern animated with CSS `transform: translate()`. Particle drift runs at roughly 0.3× the gradient speed — they're secondary to the atmosphere, not competing with it.

---

## What I learned

### Animations as a design medium

I used to treat animations as a nice touch. The gradient breathing effect took me an afternoon to tune and it completely changed how focus mode feels — and it started as "let me just try a simple keyframe." That shift, from animation as decoration to animation as the product, was the most useful thing this project taught me.

### Visual weight and functional UI are on the same axis

Making the ambient layer beautiful without competing with the timer meant deliberate restraint: less color contrast, slower motion, smaller particles. I kept pulling back until the timer felt like it was floating inside the atmosphere rather than layered on top of it. I think about this in every interface I build now.

### Product decisions shape visual language

Choosing not to include streaks was a product decision, but it directly shaped the visual direction. No aggressive greens or "achievement unlocked" energy — just a calm wrap-up screen. Every feature choice has a visual consequence. I don't think I fully grasped that before working on something where the aesthetic is the product.

---

## What's next

**Session history.** Not a dashboard — just a quiet log. Total time, which moods you reach for, per-session breakdown. Still figuring out what data is actually useful versus what would just create anxiety.

**Spotify integration.** Ambient music that matches the mood layer. Four playlists, one per mood, linked once and handled automatically. This is the part I keep coming back to, and it means actually solving real product problems around playback and licensing.

**Mobile.** Full-bleed atmosphere works well on mobile too. Needs viewport handling and touch-friendly controls, but the bones are there.

---

## Portfolio card

> **Loom** — A mood-driven ambient study timer. Pick how you want to study, set a duration, and the app builds the atmosphere around your session.
> *Vanilla JS + CSS. Gradient breathing animations, SVG particles, LocalStorage for session history.*