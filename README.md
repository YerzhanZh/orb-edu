# Orb Edu — gamified learning web app

**Academic project by Zhahanger Yerzhan.** Orb Edu explores how game design, motivation and interactive learning can work together. This repository contains the web/PWA version of the project supplied from the existing portfolio. It is a prototype, not the original Unity source tree.

## Play the demo locally

Use any modern browser. Run a local static server:

```bash
python -m http.server 8000
```

Open <http://localhost:8000> in your browser.

Use the **demo** account: username `demo`, password `orbedu`. The app stores demo progress locally on your device; please do not use real passwords or enter confidential information.

## Features

- Quest-based lessons, multiple-choice quizzes, levels, XP and daily rewards.
- Simulated quiz battles with opponents, timers, attack/defend/heal mechanics and ratings.
- A reward store, achievement tracking and character customization.
- Mobile-oriented responsive interface, app manifest and service worker for installation/offline use.
- Browser-generated sound effects and optional audio controls.

## Implementation

| File | Purpose |
| --- | --- |
| `index.html` | HTML, CSS, JavaScript, screens and game logic |
| `manifest.json` | PWA metadata and installable app icons |
| `sw.js` | Service worker and offline caching |
| `icon-*.png` | Application icons |

This is a frontend-only demonstration. Account information, progress, and simulated multiplayer are local to the browser; there is no real backend, shared leaderboard, production authentication, or live matchmaking service. The demo account is public and synthetic. Rewards have no real monetary value.

## Portfolio context

Orb Edu was developed in the context of a Master's design and multimedia thesis at Sapienza University of Rome. The existing Unity prototype and academic user testing are separate from this web implementation. This repository archives the supplied web version for portfolio review; it does not claim that a commercial product or production service was delivered.

