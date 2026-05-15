# Loom

A mood-driven ambient study timer. Pick how you want to study, set a duration, and the app builds the atmosphere around your session.

**Stack:** Vanilla JS + CSS — no framework, no build step. Runs locally in the browser, works offline.

---

## Project structure

```
loom/
├── SPEC.md              ← full case study (the design decisions, process, learnings)
├── README.md            ← you are here
├── ux-flow/
│   ├── ux-flow.mmd      ← Mermaid source (edit in any text editor, render at mermaid.live)
│   └── ux-flow.svg      ← rendered UX flow diagram
└── mockup/
    └── mood-picker.html ← interactive mood picker prototype (open in browser)
```

---

## The four moods

| Mood | Vibe | Duration |
|---|---|---|
| Deep Work | Cool, minimal, disappears into the background | 60 min |
| Creative Flow | Indigo and warm, a gentler frame | 45 min |
| Chill | Amber warmth, very slow animation | 30 min |
| Sprint | Crisp, higher contrast | 25 min |

---

## What it does

1. **Mood picker** — first screen; sets the visual atmosphere and implied rhythm
2. **Session setup** — choose or adjust duration, optionally add a task label
3. **Focus mode** — full-screen ambient layer, timer tucked in, no chrome
4. **Session complete** — soft summary, extend or close

Visuals are CSS gradient breathing animations + SVG particle fields. No video backgrounds, no heavy assets.

---

## What's next

- Session history view
- Spotify integration (ambient music per mood)
- Mobile optimization

---

*Case study with full process notes, design decisions, and learnings → see `SPEC.md`*