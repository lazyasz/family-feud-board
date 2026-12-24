# Family Feud Game Board (Navshakti 2026)

Interactive web game board and host console prepared for the live **Navshakti 2026** college event, paired with a curated multi-round question bank.

> **Attribution note:** Built as an event-execution tool with assisted prototyping. My focus was event readiness, question-bank curation, host workflow usability, and projector readability.

## What It Supports

- **Live board view:** Answer reveals, score tallying, and strike tracking (`X`, `XX`, `XXX`) sized for projectors and large displays.
- **Host controls:** Reveal individual or all answers, assign strikes, award round points, and advance rounds.
- **Browser-based audio:** Built-in Web Audio API cues (no external audio files required during the event).
- **Question bank:** Structured trivia rounds covering engineering, college life, pop culture, and sports under `docs/`.

## Repository Structure

```text
family-feud-board/
├── docs/
│   ├── navshakti-2026-question-bank.html
│   └── navshakti-2026-question-bank.md
├── public/            Static icons
├── src/
│   ├── main.js
│   ├── questionsData.js
│   ├── soundEngine.js
│   ├── stateManager.js
│   └── style.css
├── index.html
└── package.json
```

## Local Setup (Reference)

```bash
npm install
npm run dev
```

For production preview/build:

```bash
npm run build
npm run preview
```
