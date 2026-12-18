<p align="center">
  <img src="assets/banner.svg" alt="RAID HOUSE v203 BLACKOUT 8v8" width="100%">
</p>

# RAID HOUSE v203 - BLACKOUT 8v8

This repository contains the patched RAID HOUSE v203 build and a static page for running it.

The game code is the supplied patched file, not a remake. `index.html` loads `game.js` from this folder.

## Project details

| Item | Details |
| --- | --- |
| Runtime | `index.html` and `game.js` |
| Build step | None |
| Save data | Browser `localStorage` |
| Maps | Blackwood Manor and Flood Escape |
| Mode | BLACKOUT 8v8 |
| Backend | None |

## Run it

```bash
git clone https://github.com/instantvxm/raid-house-v203-blackout-8v8.git
cd raid-house-v203-blackout-8v8
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080), then click the title screen or press `Enter`.

If `python3` is not available, use any static file server. No package install or bundler is needed.

Serving the folder keeps `index.html` and `game.js` on the same origin. Stop the server with `Ctrl+C`.

## Tutorials

<img src="assets/tutorial-band.svg" alt="Tutorials" width="100%">

### 1. Run the build

1. Clone or download this repository.
2. Keep `index.html` and `game.js` in the same folder.
3. Start a local server from the repository root.
4. Open the server address in a desktop browser.
5. Click the title screen or press `Enter` to reach the menu.

The file in `patched/` is the delivered text copy of the bundle. The playable page uses `game.js`.

Progress is stored per browser. A different browser, private window or cleared site data starts with a fresh save.

### 2. Play BLACKOUT 8v8

<img src="assets/blackout-band.svg" alt="BLACKOUT 8v8 mode notes" width="100%">

1. Open BLACKOUT 8v8 from the main menu.
2. Choose `8v8 - BLACKWOOD MANOR` or `8v8 - FLOOD ESCAPE`.
3. Pick from the available military operators.
4. Open the attachments slide on the kit screen if you want to change the current setup.
5. Deploy. The kit returns every round so the loadout can be changed between rounds.

Skins, blueprints and characters outside the military roster are not available in this mode.

The HUD calls the defender result at `0:00`. Barricades and glass are physical parts of the map.

### 3. Build a loadout

1. Open `LOCKER` or `ARMORY` from the main menu.
2. Pick a primary and a secondary.
3. Pick a melee item in slot 3.
4. Add attachments or a finish where the mode allows them.
5. Return to the menu and start a match.

Standard modes keep the saved loadout. BLACKOUT 8v8 builds its own kit and sets it each round.

If a mode forces a specific weapon, that mode can replace the equipped gun for the match.

### 4. Use barricades and glass

- Barricades have health and can be damaged or destroyed.
- Glass panes can break and open new sightlines.
- Both are part of the map, not background decoration.

## Controls

| Input | Action |
| --- | --- |
| Click or `Enter` | Menus, start and skip |
| `W`, `A`, `S`, `D` | Move |
| Mouse | Aim and fire |
| `1`, `2`, `3` | Weapon slots |
| `R` | Reload |
| `V` | Flashlight |
| Hold mouse wheel | Ping |

The kit screen also shows prompts for the current build.

## Mode rules

| Feature | Standard modes | BLACKOUT 8v8 |
| --- | --- | --- |
| Skins | Allowed | Disabled |
| Blueprints | Allowed | Disabled |
| Operators | Full roster | Military roster |
| Loadout | Saved loadout | Set each round |
| Special characters | Available | Not available |

## Gallery

<p align="center">
  <img src="assets/screens/blackout-kit.png" width="49%" alt="BLACKOUT kit screen with operators, weapons and attachments">
  <img src="assets/screens/blackout-match.png" width="49%" alt="BLACKOUT 8v8 match in progress">
</p>

<p align="center">
  <img src="assets/screens/menu.png" width="49%" alt="RAID HOUSE main menu">
  <img src="assets/screens/title.png" width="49%" alt="RAID HOUSE winter title screen">
</p>

## Files

```text
raid-house-v203-blackout-8v8/
├── index.html
├── game.js
├── patched/
│   └── RAID-HOUSE-v203-Rebirth-25-BLACKOUT-8v8-patched.txt
├── assets/
│   ├── banner.svg
│   ├── tutorial-band.svg
│   ├── blackout-band.svg
│   └── screens/
│       ├── blackout-kit.png
│       ├── blackout-match.png
│       ├── menu.png
│       └── title.png
└── README.md
```

## Troubleshooting

### The page is blank

- Confirm `index.html` and `game.js` are in the same folder.
- Open the browser console and check for a missing-file error.
- Serve the folder over HTTP instead of opening the HTML file directly.
- Hard refresh with `Ctrl+Shift+R`.

### My loadout changed in 8v8

The mode assigns its own kit each round. This is expected.

### Progress did not save

- Use the same browser and profile.
- Check that `localStorage` is allowed.
- A private window or cleared site data starts fresh.

## Updating the build

Keep the runnable copy and the reference copy in sync:

```bash
cp new-build.txt game.js
cp new-build.txt patched/RAID-HOUSE-v203-Rebirth-25-BLACKOUT-8v8-patched.txt
node --check game.js
```

The `node --check` step only verifies JavaScript syntax. It does not run the game.

## Notes

- The game bundle is copied from the supplied patched build.
- The repository does not include a server, account system or database.
- The game renders in 2D canvas.

## Credits

Game build: supplied RAID HOUSE v203 file. Packaging and documentation: instantvxm.
