# OVERDRIVE RUSH

[![PLAY NOW - Launch Overdrive Rush](https://img.shields.io/badge/PLAY%20NOW-OVERDRIVE%20RUSH-ADFF52?style=for-the-badge&labelColor=12182A&logo=githubpages&logoColor=white)](https://brandon-valley.github.io/OverdriveRush/)

**[Play Overdrive Rush in your browser](https://brandon-valley.github.io/OverdriveRush/)** — no downloads, no installation.

High-speed endless arcade racing. Jump, barrel-roll, flip and crush your way through neon-lit highways using a stunt car equipped with hydraulic jump jacks. Build your score, keep your armor intact and see how far you can go.

[![Overdrive Rush title screen](screenshots/title-screen.jpg)](https://brandon-valley.github.io/OverdriveRush/)

## Gameplay

- **Endless racing:** Start at full speed and navigate increasingly challenging traffic, barriers and aerial enemies.
- **Hydraulic stunts:** Launch into the air, perform front flips or sideways rolls, and use a second airborne jump to adjust your trajectory.
- **Crush and rebound:** Land on eligible enemies to destroy them and bounce back into the air.
- **Armor and repairs:** Five illuminated rear-wing indicators show your remaining armor. Collect repair packs and listen for the critical-health bell.
- **Boosts and combos:** Collect pickups, chain successful stunts and destroy enemies for higher scores.
- **Changing environments:** Race through Neon Canyon, Chrome Metropolis, Volcanic Express and Aurora Circuit, with smooth lighting and scenery transitions.
- **Spectator mode:** Watch an autonomous driver predict obstacles, perform stunts and continue indefinitely without losing armor. Spectator scores do not affect your personal best.
- **Mobile-first design:** Tap or swipe controls, fullscreen support, adaptive rendering quality and high-frequency collision simulation.

## Screenshots

Actual gameplay captures from the browser build.

| Neon Canyon | Chrome Metropolis |
| :---: | :---: |
| ![Car jumping above a neon highway](screenshots/neon-highway.jpg) | ![Night racing through a futuristic city](screenshots/night-drive.jpg) |

### Aerial stunts

![Car performing an aerial flip with its hydraulic jacks visible](screenshots/aerial-flip.jpg)

## Controls

| Action | Touchscreen | Keyboard |
| --- | --- | --- |
| Left jump / roll | Tap left third or swipe left | A / Left arrow |
| Vertical jump / flip | Tap middle third or swipe up or down | Space / W / Up arrow |
| Right jump / roll | Tap right third or swipe right | D / Right arrow |
| Pause / resume | Pause icon | P / Esc |
| Toggle sound | Music icon | — |
| Fullscreen | Fullscreen icon | — |

Landscape orientation is recommended on mobile.

The pause menu supports resuming, restarting and entering spectator mode. Spectator mode is also accessible from the game-over menu.

## Run locally

Clone the repository and open `index.html` in a modern browser, or serve it with a lightweight local HTTP server:

```bash
git clone https://github.com/Brandon-Valley/OverdriveRush.git
cd OverdriveRush
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

The game is a standalone HTML, CSS and JavaScript application using Canvas 2D rendering of a procedural 3D scene and Web Audio. There are no package dependencies or compilation steps. Some optional music, sound effects and models load from online sources; local geometry and an offline music fallback are included.

## Credits

- Game design and development: [Brandon Valley](https://github.com/Brandon-Valley), with AI-assisted development.
- Impact and sci-fi audio: [Kenney Impact Sounds](https://kenney.nl/assets/impact-sounds) and [Kenney Sci-Fi Sounds](https://kenney.nl/assets/sci-fi-sounds) (CC0).
- Optional vehicle models: [Kenney Car Kit](https://kenney.nl/assets/car-kit) (CC0).
- Online soundtrack: [OpenGameArt](https://opengameart.org/), including the Fever Stadium and Strange Factory tracks.
- Screenshots captured directly from the game.

---

[**Start your run →**](https://brandon-valley.github.io/OverdriveRush/)
