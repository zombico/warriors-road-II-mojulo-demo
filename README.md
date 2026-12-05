# Warrior's Road II: a mojulo demo

A side-view 3D fighting game, made with [mojulo](https://github.com/zombico/mojulo) and exported to the web as it stands.

**Play:** https://zombico.github.io/warriors-road-II-mojulo-demo/

## The game

- **Fighters:** June Lee (taekwondo), Ray, Kenneth, Kylie (a drill sergeant: military combatives from a peekaboo guard, charge specials), and Mayor (a Mexican-style pressure boxer: the liver hook, then the uppercut).
- **Arenas:** Casablanca, Rome, and a training ground.
- **Modes:** Versus (two players on one keyboard or two gamepads), Versus CPU, Training, and CPU vs CPU.

Press Enter, Space or J (or a gamepad's A) at the title to start. The select screen shows each scheme's buttons, and the
pause menu holds the move list.

The arena pages are large (about 33 MB each: the fighters' bodies and textures ride inside them), so the first fight
in each arena takes a moment to load.

## Files

- `game.html`: the game: title, menus, fighter and stage select. `index.html` opens it.
- `levels/`: one page per arena, which the game loads for the fight.
- `recipe/game.json`: the game's recipe, the source mojulo makes it from.
- `credits.json`: the credits roll.

Everything is self-contained: no CDN and no network fetches at play time. Serve the folder with any static server
(`python3 -m http.server`) or open `game.html` straight from disk.

## Publishing

GitHub Pages serves this repository as it is, from the `main` branch's root (Settings → Pages → Deploy from a branch →
`main` / `/ (root)`). `.nojekyll` keeps Pages from running Jekyll over it.
