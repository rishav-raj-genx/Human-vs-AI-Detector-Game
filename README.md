# Human vs AI Detector

A timed 10-round browser detection game that challenges players to distinguish human-made from AI-generated artifacts across SVG illustrations, prose, code snippets, artwork, and synthesized Web Audio tones.

**Live Demo:** [https://rishav-raj-genx.github.io/Human-vs-AI-Detector-Game/](https://rishav-raj-genx.github.io/Human-vs-AI-Detector-Game/)

## Features

- **Five Challenge Modalities:** Randomized 10-round deck covering SVG `image`, `artwork`, `text` quotes, `code` samples, and synthesized `voice` tone patterns.
- **Timed Scoring & Streaks:** 15-second countdown per round with difficulty bonuses (`easy`, `medium`, `hard`), remaining-time bonus points, streak tracking, and answer explanations.
- **Web Audio Tone Synthesis:** Built-in client-side Web Audio API oscillator playback (`sawtooth` vs. `triangle` wave profiles) for voice rounds with zero external audio assets required.
- **Local Leaderboard:** Saves customizable player alias and top 10 run scores in `localStorage` (top 5 displayed in the leaderboard panel).

## Tech Stack

- HTML5 & CSS3 (dark glassmorphic grid layout and animated waveform)
- Vanilla JavaScript (`ES6+`, Web Audio API, `localStorage`, HTML-escaped leaderboard rendering)

## Project Structure

```text
Human-vs-AI-Detector-Game/
├── index.html   # Game layout, stats cards, challenge panel, and leaderboard
├── styles.css   # Dark gradient UI, waveform animation, and responsive grid rules
├── app.js       # 10-challenge dataset, round timer, scoring engine, Web Audio synth
└── LICENSE      # MIT License
```

## Running Locally

No build step or backend server is required. Serve the static files over HTTP:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080` in your browser.

## Limitations

- Challenge content consists of a fixed 10-item local dataset rather than an external live AI detection model or dynamic benchmark API.
- Leaderboard rankings are stored per browser in `localStorage` with no shared global ranking.
- No automated test suite is configured.

## License

Licensed under the [MIT License](LICENSE).
