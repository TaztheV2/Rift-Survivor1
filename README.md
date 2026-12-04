# Rift Survivor

Rift Survivor is a self-contained HTML5 Canvas wave-survival game with a dark-fantasy LitRPG progression system. It uses vanilla HTML, CSS, and JavaScript and stores progression locally in the browser.

## Run locally

Open `index.html` in a modern browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Create a GitHub repository and upload `index.html`, `style.css`, `game.js`, and `README.md` to the root.
2. Open **Settings → Pages**.
3. Select **Deploy from a branch**, choose the main branch and `/ (root)`, then save.
4. GitHub Pages will publish the game at the generated Pages URL.

## Implemented features

- Canvas-based real-time movement with WASD and arrow keys.
- Automatic nearest-target attacks, projectiles, critical hits, shields, regeneration, and area damage.
- Basic, runner, brute, ranged, elite, and boss enemies with distinct behaviour.
- Endless waves with escalating stats, inter-wave breaks, elite encounters, and milestone bosses.
- XP orbs, level-ups, three-choice upgrades, stat points, six attributes, HP/MP, skills, titles, equipment, rarity tiers, currency, and inventory.
- D&D-style 12-point starting attributes with safe save migration, plus/minus reassignment controls, and hover tooltips explaining every stat's percentage impact.
- A large 3600×2400 walkable world with a smooth camera that follows the player instead of constraining the arena to the viewport.
- Pixel-art rendering for the player, enemies, projectiles, world grid, panels, borders, and status UI.
- AI-generated pixel-art sprites are stored in `assets/rift-sprites.png` and used by the Canvas renderer for the player and enemy types.
- Active-run pause is intentionally limited to Resume Run and Quit Run; character reassignment is only available from the main menu.
- Responsive RPG HUD, animated system notifications, wave banners, pause/restart/game-over flows, settings, and mobile-friendly layout.
- LocalStorage save/load for progression, equipment, skills, settings, and best wave.

## Assignment description

Rift Survivor is a browser-based LitRPG wave-survival game where players fight through an endless corrupted rift. The project combines responsive HTML5 Canvas combat with persistent role-playing systems including attributes, skills, equipment rarity, titles, level-up choices, elite enemies, and boss encounters.

## Resume bullet

Built **Rift Survivor**, a vanilla JavaScript HTML5 Canvas wave-survival game featuring enemy AI, scalable boss encounters, auto-target combat, RPG progression, upgrade drafting, responsive HUD screens, and LocalStorage persistence, deployable through GitHub Pages.
