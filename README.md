# ⧖ timecapsule.dev — write to your future codebase

> *"On April 18, 2025, you promised this would never use global state. Reader, it uses global state."*

A web tool with no precedent: write a letter to your future codebase today, seal it with a date, and when you return — face **The Reckoning**.

---

## What it does

1. **Compose** — write your intentions for a piece of code. What will it become? What will you never do? What promises do you make to yourself?
2. **Seal** — set a date. The capsule is locked.
3. **Return** — on that date (or later), paste what the code actually became.
4. **The Reckoning** — the app analyzes each promise:
   - ✓ **kept** — you followed through
   - ✗ **broken** — you didn't
   - ~ **evolved** — it changed into something different (not necessarily worse)
   - ? **unknown** — can't be verified automatically
5. **Technical Eulogy** — a generated, poetic, brutally honest autopsy of the gap between your intentions and your reality.

---

## The Eulogy

```
On April 18, 2025, you made 6 promises to your future codebase.
3 of those promises did not survive contact with reality.
You promised: "This will never use global state." The code tells a different story.
1 intention evolved. Perhaps that is the more honest outcome.
The codebase grew by 142 lines. Complexity accumulates. It always does.
Your architectural honesty score: 42%. The gap between intention and reality
is where all software lives.
```

---

## Usage

Open `index.html` in any browser. Everything is stored locally in `localStorage`.

```bash
git clone https://github.com/OrbitScript/timecapsule
open timecapsule/index.html
```

Or host on GitHub Pages — the CI workflow does this automatically.

---

## Features

- Single HTML file — no framework, no backend, no install
- `localStorage` persistence — your capsules survive page refreshes
- Heuristic intent analysis — detects global state, tests, types, async, docs
- Animated reckoning reveal — score bars, timeline, eulogy lines
- Export reckoning as `.txt`
- Keyboard-friendly, responsive

---

## License

MIT — one file, open forever.
