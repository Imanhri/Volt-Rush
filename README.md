# Volt Rush

Volt Rush is a browser-based 3D endless runner inspired by *Pepsiman* and made with Astra 6.3, with Spider-Man-inspired web-swinging through New York City. Built with Three.js, the game generates its models, textures, and audio procedurally. Everything runs from a single `index.html` file with no build step.

## Features

- Choose **Easy**, **Normal**, **Hard**, or **Very Hard**. Higher difficulties increase speed and obstacle density.
- Dodge oncoming traffic and watch for lane changes on **Hard** and **Very Hard**.
- Trigger fire hydrants, knock over mailboxes and cones, and run through rising steam.
- Use **Web-Swing** in midair to clear obstacles with a speed boost.
- Collect energy orbs, build combos, and earn near-miss bonuses.
- Press `Esc` to open the pause menu, then resume, restart, or return to the main menu.
- Track separate high scores for each difficulty in `localStorage`.

## Controls

| Action | Keys |
|---|---|
| Change lanes | `A` / `D` or `←` / `→` |
| Jump | `W`, `↑`, or `Space` |
| Slide | `S` or `↓` |
| Web-Swing | `E` or `Shift` while airborne |
| Pause / Resume | `Esc` or `P` |
| Toggle sound | `M` |

## Run locally

Open `index.html` directly in a modern browser with WebGL 2 support.

Alternatively, start a local static server from the project directory:

```bash
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).
