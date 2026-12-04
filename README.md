# FocusHub Pro

**A single-file focus timer for deep work and study.** No install, no account, no build step — just open the page.

[**▶ Open the live app**](https://th3w1nn3real.github.io/focushub/)

![FocusHub Pro screenshot](screenshot.png)

## Features

### Focus timer

- Timestamp-based countdown that stays accurate even when the tab is in the background
- Pomodoro (25/5), Deep Work (50/10), Ultradian (90/20) and Custom presets
- Focus and break phases, optional auto-start break, skip and reset
- Tibetan bell chime at the end of a session, with a test button
- Daily session counter that resets automatically each day

### Sounds

- Rain, white noise and lo-fi ambient chords generated in the browser with the Web Audio API
- Independent volume slider
- No audio files and no network streaming

### Thought Parking

- Capture distractions as notes while you work
- Check them off or delete them
- Clear all completed notes in one click

### Blank Sheet

- Active Recall and Feynman Technique modes
- Distraction-free full-screen writing surface
- Live word and character count
- Copy to clipboard or download as `.txt`
- Content saved automatically in the browser

### Interface

- English by default, with a one-click **EN / IT** switch in the header
- Paper (light) and Night (dark) themes
- Zen mode that hides everything except the timer
- Responsive layout for desktop, tablet and mobile
- Keyboard shortcuts

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` | Start / pause the timer |
| `Z` | Toggle Zen mode |
| `W` | Open the Blank Sheet |
| `N` | Focus the new note field |
| `T` | Toggle Paper / Night theme |
| `R` | Reset the timer |
| `Esc` | Close the Blank Sheet or exit Zen mode |

Shortcuts are ignored while you are typing in an input or in the Blank Sheet.

## Tech specs

- Single `index.html` file: vanilla HTML, CSS and JavaScript
- No frameworks, build tools, external fonts, CDNs or tracking scripts
- Works offline after the first load
- All state is stored locally in `localStorage` under the key `focushub_state_v1`
- Language: English default, Italian available from the header switch; the choice is persisted
- Hosted for free on GitHub Pages

## Run locally

No build step is required.

```bash
git clone https://github.com/Th3W1nn3real/focushub.git
cd focushub
```

Then open `index.html` in your browser, or serve the folder locally:

```bash
python -m http.server 8000
```

and visit `http://localhost:8000`.

## Privacy

FocusHub Pro has no backend, no analytics and no tracking. Your goal, notes, blank sheet, settings and session count never leave your browser. Clearing the site data resets the app.

## License

[MIT](LICENSE) © 2026 Th3W1nn3r
