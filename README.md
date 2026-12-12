# Volt Rush

[Play Volt Rush in your browser](https://imanhri.github.io/Volt-Rush/)

Volt Rush is a 3D endless runner inspired by *Pepsiman*, with Spider-Man-inspired web-swinging through New York City. Made with AI assistance from Astra 6.3, the game uses Three.js and generates its models, textures, and audio procedurally. Everything runs from a single `index.html` file with no build step.

## Features

- Choose **Easy**, **Normal**, **Hard**, or **Very Hard**. Higher difficulties increase speed and obstacle density.
- **Very Hard** starts at 21 m/s and gradually approaches 44 m/s.
- Dodge oncoming traffic and watch for lane changes on **Hard** and **Very Hard**.
- Trigger fire hydrants, knock over mailboxes and cones, and run through rising steam.
- Swing from the ground, midair, or a slide to clear obstacles with a speed boost.
- Collect energy orbs, build combos, and earn near-miss bonuses.
- Pause to resume, restart, or return to the main menu.
- Track separate high scores for each difficulty in `localStorage`.

## Controls

| Action | Keyboard | Touchscreen |
|---|---|---|
| Change lanes | `A` / `D` or `←` / `→` | Swipe left or right |
| Jump | `W`, `↑`, or `Space` | Swipe up |
| Slide | `S` or `↓` | Swipe down |
| Web-Swing | `E` or `Shift` | Quick tap on the street or tap **WEB-SWING** |
| Pause / Resume | `Esc` or `P` | Tap **Ⅱ** to pause, then **Resume** to continue |
| Toggle sound | `M` | Tap the speaker icon |

On mobile, play in portrait or landscape. Each swipe triggers one action. The **WEB-SWING** button in the bottom-right corner shows the remaining cooldown.

## Run locally

Open `index.html` in a browser with WebGL 2 support, or run `python3 -m http.server 8000` in the project folder and visit [localhost:8000](http://localhost:8000).
