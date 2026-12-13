# Xgo Outback Dash — v101.0

© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

An original Australian arcade game: help Roo hop the rocks, bushes, logs, cacti and snakes and grab the crypto coins in the Outback. Score points for distance and crypto coins, build combos, grab power-ups, level up, and try to beat your best — on this device only. **In-game demo coins only — no real crypto, no real money, no real trading.**

## What's new in v101.0 — crypto coins, more interactivity, Google Play prep

- **Gold coins are now crypto coins:** ₿ BTC +50, M MORPHO +40, Ξ ETH +35, ◎ SOL +25 — each coin spins as it flies past, each with its own colour, symbol and value. The HUD shows your in-game crypto total. All demo only.
- **Combo system:** collect coins quickly to build a combo up to ×5 — each coin's points are multiplied by your combo. The combo timer (about 3 seconds) resets if you stop collecting.
- **Levels:** every 500 points you level up (+50 bonus, level-up sound and log entry); speed ramps with your level.
- **Power-ups:** 🧲 Magnet pulls nearby coins to Roo for 8 s · 🛡️ Shield survives one hit · ⭐ 2× points for 10 s. They spawn rarely mid-game and show in the power-up HUD.
- **More obstacles:** cacti (tall, thin) and snakes (low, long) join rocks, bushes and logs — five obstacle types in total.
- **More controls:** double jump (press jump again mid-air), Down / S to duck under tall obstacles, plus the existing Space / Up / W / tap / click.
- **More feedback:** coin-collect particle bursts, a shield ring around Roo, dust puffs on the double jump, new power-up and level-up sounds (Web Audio, no audio files).
- **Google Play submission pack:** `google-play-pack.md` — what is ready, what Joel still needs to do himself (US$25 developer account, listing, icons, screenshots, privacy policy, content rating), and what is NOT ready. Nothing has been submitted to Google Play and no account has been created.

## What's new in v100.0 — changelog grouped by milestone

### Milestone 1 — v2.0–v9.x: Playability (the v2 plan, done)
- Difficulty levels: Easy / Normal / Hard — each changes speed, spawn rate, jump strength and the speed ramp. The choice is saved on the device and applies to the next game.
- Pause button (plus `P` key): pauses the game instead of ending it, and resumes the same game. The tab-hidden handler now pauses too — it used to end the game.
- Sound effects made with the Web Audio API — jump, coin, crash and milestone tones, no audio files to copy. Mute toggle (`M` key) with `aria-pressed`, saved on the device. Audio starts only after a user gesture, and the game still works with no audio support at all.
- Variable jump height: release Space / Up / W early for a shorter hop. `ArrowUp` and `W` also jump now, not just Space.

### Milestone 2 — v10–v29: A living Outback (the v3 plan, done)
- Three obstacle types instead of one rock: tall rocks, low wide bushes, and low logs, each drawn with code and each with its own collision box.
- Three themes — Day, Sunset and Night — each pre-rendered once to its own offscreen canvas (sky, sun/moon, hills, ground), switched from a selector and saved on the device.
- Parallax clouds drifting slower than the ground, an animated Roo (legs alternate while running, dust puffs on landing), and coin arcs — sometimes three coins in an arc instead of one.

### Milestone 3 — v30–v49: Progression and fairness
- Top 5 leaderboard on this device only (localStorage, no server, no account), shown under the game and updated at game over. Best score is still saved separately as before.
- Coin streak in the HUD: every 5th coin in a row pays a +50 bonus; every 500 points pays a +50 milestone bonus and is logged.
- Fair spawns: obstacles now spawn on a minimum-distance gap, so two obstacles can never overlap into an impossible jump. Coins spawn in a safe arc above the ground, never inside an obstacle's lane.

### Milestone 4 — v50–v69: Smooth and responsive
- Delta-time game loop: movement and scoring are now based on elapsed time, not on how many frames the device happens to draw, with the frame delta capped so a stalled tab can't teleport Roo. The v1.3 performance work is kept — HUD text is only written when a value changes, backgrounds are pre-rendered and blitted, obstacles/coins move and are culled in place with no per-frame allocations.
- Phone and desktop alignment: HUD and controls wrap instead of overflowing, buttons stay 48px touch targets, the canvas is fluid (`width: 100%`, max 680px, 240px tall on phones), and the controls stack on a 375px phone. No horizontal overflow.
- Reduced motion is respected: with `prefers-reduced-motion: reduce`, clouds and dust puffs are skipped.

### Milestone 5 — v70–v99: Reliability and honesty
- Settings (difficulty, theme, sound) persist on this device only and are restored on load.
- Reset best is now a two-step tap (no pop-up): it clears the best score and the top 5, and logs the reset. All localStorage reads/writes are guarded so a blocked store can't break the game.
- Accessibility: the canvas has an `aria-label`, the score message is `aria-live="polite"`, the mute button reports `aria-pressed`, and every control has a visible label and a focus outline.
- The double-Start fix from v1.3 is kept — restarting cancels the live loop first, so it can never run at 2x speed.

### v100.0 — Final polish
- Version bumped to v100.0 everywhere (page title and on-screen version tag). No features removed, no prices changed — still demo only, no real money.
- Full re-test (see Testing below).

## Earlier releases
- v1.3 — Peak Performance: HUD writes only on change, pre-rendered background, in-place obstacle/coin updates, double-Start fix, pause on tab hidden, textContent demo log.
- v1.2 — Glassy HUD and demo-log panel, tabular numbers, 48px touch targets, focus outline, phone + desktop layout, privacy note.
- v1.1 — Coins lowered to y=205 and the pickup window widened from 30 to 36, so a small hop collects them.

## What it does
- Jump with Space, Up, W, tap or click — works on desktop and phone; release early for a shorter hop; press jump again mid-air for a double jump; Down / S to duck
- Rocks, bushes, logs, cacti and snakes to jump over; crypto coins to collect (BTC +50, MORPHO +40, ETH +35, SOL +25, plus +25 base points each, combo multiplier up to ×5, streak bonus every 5th)
- Power-ups: Magnet, Shield, 2× points; levels every 500 points; combo system
- Difficulty (Easy / Normal / Hard), Day / Sunset / Night themes, pause/resume, and Web Audio sound effects with mute
- Speed increases as you play; score, coins, in-game crypto total, combo, level, streak and best score shown on screen; 500-point milestones pay a bonus
- Best score and top 5 scores saved on your device only (localStorage) — no server, no account
- Everything is drawn with code — no copied characters, music or artwork; sounds are generated in code

## What it is NOT
- Not a copy of any existing game, and not using any Rockstar, Nintendo or other studio's characters, code or assets. Roo is an original code-drawn kangaroo.
- No ads, no account, no in-app purchases, no real money.

## How to use it
Open `index.html` in any modern browser. No install, no server, no internet needed. Keyboard: Space / Up / W to jump, P to pause, M to mute.

## How it differs from existing Xgo products
`fps-game-engine` (Ned Kelly: Future Killer) is a 3D-style first-person shooter. This is a small, simple 2D arcade game — a different genre, a different audience, and a much quicker game to pick up. It stays separate and single-purpose: no other app's features are merged in.

## Plan
1. Ship as a single-file HTML game (done — `index.html`).
2. Add difficulty levels (Easy / Normal / Hard) and a pause button (done — v2.0–v9.x).
3. Add simple sound effects made with the Web Audio API (done — v2.0–v9.x, no audio files).
4. More obstacles (bushes, logs) and a day / sunset theme (done — v10–v29, plus a night theme).
5. A simple leaderboard on the device only (done — v30–v49, top 5, no server, no accounts).
6. Optional: a Gumroad listing at the affordable end of the catalogue, once Joel approves the name and price.

## Status
v101.0 local only. Not on Google Play — see `google-play-pack.md` for the submission checklist; Joel still needs to create the Google Play developer account himself and complete the listing. Not submitted anywhere, no account created.

**Android wrapper built 13 Dec 2026:** Capacitor 7 wrapper in `android-wrapper/` (app ID `au.com.xgo.outbackdash`, versionCode 101, versionName 101.0). Release .aab built cleanly (`BUILD SUCCESSFUL`, 75 tasks) at `android-wrapper/dist/xgo-outback-dash-v101.0-release.aab` — **unsigned, needs an upload-key signature via Play App Signing before submission**. Debug .apk for phone testing at `android-wrapper/dist/xgo-outback-dash-v101.0-debug.apk` (signed with debug key, verified with `apksigner` + `aapt2`). Build guide: `android-wrapper/BUILD.md`.

## Testing

v101.0 re-test, 13 Dec 2026: `node --check` pass (script extracted from `index.html`); jsdom 23/23 pass, 0 JS errors — page loads, version is v101.0 with no v100 string remaining, HUD has Crypto / Combo / Level, crypto legend present (BTC +50, MORPHO +40, SOL +25), no-real-crypto/money wording present, 4 coin types with correct values, Start works and score advances, double jump works, duck works, pause freezes and resumes, power-up spawns, game over saves and the leaderboard renders, demo log seeded, responsive CSS checks (600px breakpoint, fluid canvas, no horizontal overflow), keyboard hint mentions the double jump.

v100.0 re-test, 13 Dec 2026: `node --check` pass (script extracted from `index.html`); jsdom 42/42 pass — page loads with no errors, version is v100.0 with no v1.3 string remaining, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", HUD/controls/leaderboard all present, responsive CSS checks (600px breakpoint, fluid canvas, wrapping HUD/controls, 48px targets), Start works and the score advances, Space jumps, obstacles/coins spawn, Pause freezes and resumes the score, double Start runs a single loop, difficulty/theme/mute persist to localStorage, game over saves best and the leaderboard, two-step Reset best clears both, Clear log works.

v1.3 re-test, 13 Dec 2026: `node --check` pass; jsdom 7/7 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", Start works and is logged, the loop advances the score, a mid-game restart runs a single loop, Clear log works.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.
