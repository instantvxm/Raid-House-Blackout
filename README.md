<p align="center">
  <img src="assets/banner.svg" alt="RAID HOUSE v203 BLACKOUT 8v8 patched build banner" width="100%">
</p>

<p align="center">
  <img alt="Build status" src="https://img.shields.io/badge/BUILD-PATCHED-c6f04a?style=for-the-badge&labelColor=0a0f14">
  <img alt="Main mode" src="https://img.shields.io/badge/MODE-BLACKOUT%208V8-d7ef5a?style=for-the-badge&labelColor=0a0f14">
  <img alt="Image vault item count" src="https://img.shields.io/badge/IMAGE%20VAULT-21%20ITEMS-ff9b4a?style=for-the-badge&labelColor=0a0f14">
  <img alt="No backend required" src="https://img.shields.io/badge/BACKEND-NONE-8d9c90?style=for-the-badge&labelColor=0a0f14">
</p>

# RAID HOUSE v203 - BLACKOUT 8v8

A patched, runnable copy of the supplied **RAID HOUSE v203 Rebirth 25** build. The repository packages the single-file canvas game with a local loader, screenshots, patch documentation and short tutorials for the custom modes and store content.

> This is a patch of the supplied RAID HOUSE file, not a from-scratch remake.

## At a glance

| Item | Details |
| --- | --- |
| Runtime | Static `index.html` plus one JavaScript bundle |
| Build step | None |
| Save data | Browser `localStorage` |
| Main maps | Blackwood Manor and Flood Escape |
| Realism mode | BLACKOUT 8v8 |
| Image bundle | 21 image-built guns and melee items |
| Bundle price | 11,850 coins, shown as 60% off 29,620 |
| 8v8 restrictions | No skins, no blueprints, no special weapons |
| Backend | None |

## Quick start

```bash
git clone https://github.com/instantvxm/raid-house-v203-blackout-8v8.git
cd raid-house-v203-blackout-8v8
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080), then click or press `Enter` to leave the title screen.

If `python3` is not available, use any static file server. The game does not need a package install or a bundler.

### Why use a local server?

`index.html` loads `game.js` from the same folder. Serving the folder over HTTP keeps the script and origin consistent and avoids browser restrictions that can appear when opening local files directly.

### Stop the server

Press `Ctrl+C` in the terminal that is running the server.

## Tutorials

<img src="assets/tutorial-band.svg" alt="Tutorials banner" width="100%">

1. [Run the build](#tutorial-01-run-the-build)
2. [Play BLACKOUT 8v8](#tutorial-02-play-blackout-8v8)
3. [Buy and equip the Image Collection Vault](#tutorial-03-buy-and-equip-the-image-collection-vault)
4. [Build a loadout](#tutorial-04-build-a-loadout)
5. [Use the effects and interactables](#tutorial-05-use-the-effects-and-interactables)

### Tutorial 01: Run the build

1. Clone or download this repository.
2. Keep `index.html` and `game.js` in the same folder.
3. Start a local server from the repository root.
4. Open the server address in a desktop browser.
5. Click the title screen or press `Enter` to reach the menu.

The file in `patched/` is the delivered text copy of the patched bundle. It is kept for reference and comparison. The playable page uses `game.js`.

Progress is stored per browser. A different browser, private window or cleared site data starts with a fresh local save.

### Tutorial 02: Play BLACKOUT 8v8

<img src="assets/blackout-band.svg" alt="BLACKOUT 8v8 mode banner" width="100%">

1. Open the BLACKOUT 8v8 launcher from the main menu.
2. Choose `8v8 - BLACKWOOD MANOR` or `8v8 - FLOOD ESCAPE`.
3. Pick from the allowed military operators. Special characters are not part of this mode.
4. Build from the realistic weapon pool.
5. Open the attachments slide on the kit screen if you want to change the current setup.
6. Deploy. The kit returns every round so the loadout can be changed between rounds.

What 8v8 keeps out:

- Image collection weapons and melee
- Skins and blueprints
- Ray guns, RPGs, grenade launchers, flamethrowers and other special weapons
- Special characters outside the military roster

The HUD calls the defender result at `0:00`. Barricades and glass are physical parts of the map, not background decoration.

### Tutorial 03: Buy and equip the Image Collection Vault

<img src="assets/vault-band.svg" alt="Image Collection Vault banner" width="100%">

1. Open `BLACK MARKET`.
2. Select the `Bundles` tab.
3. Find `IMAGE COLLECTION VAULT`.
4. Buy the bundle for `11,850` coins.
5. Use `Equip all`, or equip individual pieces from the Armory or Locker.

The bundle contains 21 image-built weapons: 14 guns and 7 melee items. These are standalone weapon variants, not paint finishes applied to the base guns.

The vault is available to standard loadouts. BLACKOUT 8v8 still gives every player the realistic kit, so owning the bundle does not bypass the mode rules.

<details>
<summary>Full Image Collection Vault item list</summary>

**Guns**

- Augmented Rifle
- Gingerbread Augmented
- AKEY-47
- Keyst Rifle
- Keyper
- Light Fifty
- Void Rifle
- Temporal Permafrost
- Boneclaw Rifle
- Eherkey Energy Pistol
- Keyvolver
- Shadow Wildcat
- Shadow Wildcat II
- Key Peacemaker

**Melee**

- Caladbolg
- Karambit
- Candy Cane
- Arch Katana
- Crystal Katana
- Crystal Daggers
- Cursed Daggers

</details>

Some reference images do not map to an in-game weapon. Only the 21 items above are included in the bundle.

### Tutorial 04: Build a loadout

1. Open `LOCKER` or `ARMORY` from the main menu.
2. Pick a primary and a secondary.
3. Pick a melee item in slot 3.
4. Add attachments or a finish where the mode allows them.
5. Return to the menu and start a match.

Normal modes keep the saved loadout. BLACKOUT 8v8 builds its own realistic kit and ignores image gear, skins and blueprints.

If a mode forces a specific weapon, such as a dedicated weapon mode, that mode can replace the equipped gun for the match.

### Tutorial 05: Use the effects and interactables

- Barricades have health and can be damaged or destroyed.
- Glass panes can break and open new sightlines.
- The Reaper transition is part of the prestige presentation and renders above the game UI.
- UI feed pieces and base kill effects are included in this build.
- The game is a stylized 2D canvas build. Reference images guide the weapon art, but this is not a 3D model conversion.

The Reaper intro is remembered in browser storage. If it has already been seen on a save, it may not replay automatically.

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

The kit screen also shows mode-specific prompts for the current build.

## Mode rules

| Feature | Standard modes | BLACKOUT 8v8 |
| --- | --- | --- |
| Image collection guns | Available if owned | Blocked |
| Image collection melee | Available if owned | Blocked |
| Skins | Allowed | Disabled |
| Blueprints | Allowed | Disabled |
| Special weapons | Mode dependent | Disabled |
| Operators | Full roster | Military roster |
| Loadout | Saved loadout | Rebuilt from the 8v8 kit every round |

## Gallery

<p align="center">
  <img src="assets/screens/blackout-kit.png" width="49%" alt="BLACKOUT kit screen with operators, weapons and attachments">
  <img src="assets/screens/blackout-match.png" width="49%" alt="BLACKOUT 8v8 match in progress">
</p>

<p align="center">
  <img src="assets/screens/image-set.png" width="49%" alt="Image collection weapon sheet">
  <img src="assets/screens/reaper.png" width="49%" alt="Reaper prestige transition overlay">
</p>

<p align="center">
  <img src="assets/screens/menu.png" width="49%" alt="RAID HOUSE main menu">
  <img src="assets/screens/title.png" width="49%" alt="RAID HOUSE winter title screen">
</p>

## Repository map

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
│   ├── vault-band.svg
│   └── screens/
│       ├── blackout-kit.png
│       ├── blackout-match.png
│       ├── image-set.png
│       ├── menu.png
│       ├── reaper.png
│       └── title.png
└── README.md
```

## Patch focus

- Realistic 8v8 kit and operator restrictions
- Image collection bundle for standard loadouts
- Image guns and image melee excluded from 8v8
- Attachment panel and per-round kit changes
- Physical barricades and breakable glass
- Reaper and prestige transition presentation
- UI and base kill effects
- Blackwood Manor and Flood Escape support

## Tested behavior

The following behavior was checked in a desktop Chromium harness against this bundle:

- The Image Collection Vault lists 21 items.
- The bundle price comes out to 11,850 coins.
- Buying the bundle adds all 21 image item IDs to the save inventory.
- A standard match spawned with the equipped image rifle, pistol and melee.
- With image gear equipped, BLACKOUT 8v8 still spawned the player with `AK-47`, `Glock` and `Twin Daggers`.

Not every mode and every loadout combination was tested. Modes that force a weapon can override an equipped gun.

## Troubleshooting

### The page is blank

- Confirm `index.html` and `game.js` are in the same folder.
- Open the browser console and check for a missing-file error.
- Serve the folder over HTTP instead of opening the HTML file directly.
- Hard refresh with `Ctrl+Shift+R`.

### The Image Collection Vault is missing

- Open `BLACK MARKET`.
- Select the `Bundles` tab.
- Hard refresh if the repository was updated while the page was already open.

### Image gear is missing in 8v8

That is intentional. BLACKOUT 8v8 uses the realistic kit and disables image weapons, skins and blueprints.

### My loadout did not carry into 8v8

The mode replaces the standard loadout with its own kit every round. Equip image items in normal modes, not in 8v8.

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

The `node --check` step is optional and only verifies JavaScript syntax. It does not run the game.

## Notes and limits

- The game bundle is copied from the supplied patched build.
- The repository does not include a server, account system or database.
- The game is rendered in 2D canvas, not a 3D engine.
- The image bundle covers the 21 image items that exist as in-game weapons.
- Reference images that are not weapons are not sold as bundle items.

## Credits

Built from the user-supplied RAID HOUSE v203 base and image reference set. README structure, banners and tutorial copy were added for this repository.
