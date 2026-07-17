# Stretch menu

A personal, mobile-first (works on desktop too) menu of stretches and mobility
work. Situation-first: open it, tap where your body's at, and get a short,
ordered list — no thinking required.

Built as a single static site, so it drops straight onto GitHub Pages like the
other sites, and installs to your phone's home screen as an app (PWA) that works
offline on the trail.

## Situations

- **Desk / car reset** — undo sitting, driving, and screen posture (static holds)
- **Pre-hike warmup** — dynamic prep for a loaded climb
- **Post-hike recovery** — static holds + foam roller / racquetball / strap work
- **Climb / boulder warmup** — wrists, fingers, shoulders, deep hips (dynamic)
- **Climb recovery** — lengthen forearms, fingers, shoulders, lats
- **Full reset** — head-to-toe, ~15 min
- **All stretches** — browse everything; search + filter by area or tool

Each card shows the target area, whether it's dynamic / static / mobility / tool
work, how long, and which of your tools to reach for. Tap a card to see the how-to
cue. Tap the circle to check it off (saved in your browser, cleared with the
button at the bottom).

## Editing the content

All stretches live in the `S` array near the top of the `<script>` in
[`index.html`](index.html). Each entry:

```js
{
  n:    "Standing calf + soleus",        // name
  area: "Calves",                        // body area (also a filter in "All")
  type: "static",                        // dynamic | static | mobility | soft (tool work)
  time: "45s each",                      // duration / reps
  tool: "Resistance strap around the forefoot", // "" if none
  cue:  "Back leg straight for the calf…", // the how-to shown on tap
  sits: ["post-hike","full-reset"]       // which menus it appears in
}
```

Situations themselves are the `SITS` array just above it. Add a stretch to a menu
by adding that menu's id to its `sits`. That's the whole data model — no build
step, no dependencies.

## Run locally

Any static server, e.g.:

```
python3 -m http.server 8000
```

then open http://localhost:8000.
