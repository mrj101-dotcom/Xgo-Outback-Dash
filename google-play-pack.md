# Xgo Outback Dash — Google Play submission pack (v101.0, 13 Dec 2026)

**Status: NOT submitted to Google Play. No Google Play developer account has been created. Nothing in this pack submits, uploads or publishes anything — it is preparation only.**

**UPDATE 13 Dec 2026 — Android wrapper built:** the Capacitor wrapper is done (`android-wrapper/`, see `android-wrapper/BUILD.md`). A real release .aab was built here: `android-wrapper/dist/xgo-outback-dash-v101.0-release.aab` (2,940,533 bytes, `BUILD SUCCESSFUL`), plus a signed debug .apk for phone testing (`android-wrapper/dist/xgo-outback-dash-v101.0-debug.apk`). App ID `au.com.xgo.outbackdash`, versionCode 101, versionName 101.0. The 512×512 icon is ready (`android-wrapper/resources/icon-512.png`). Still missing before submission: **signing the release .aab with an upload key** (it is currently unsigned — use Play App Signing), developer account, privacy policy, screenshots, and a real-device test.

## What the game is (for the listing)

- **Name:** Xgo Outback Dash
- **What it is:** An original 2D arcade game. Help Roo the kangaroo hop rocks, bushes, logs, cacti and snakes in the Outback and collect in-game crypto coins (BTC, ETH, SOL, MORPHO) — demo coins only, no real crypto, no real money, no real trading, no ads, no account, no in-app purchases.
- **Format:** Single-file HTML game (`index.html`, v101.0). To ship on Google Play it needs to be wrapped as an Android app (see "What is NOT ready" below) — a plain HTML file cannot be uploaded to Google Play as-is.
- **Controls:** Space / Up / W / tap / click to jump (double jump mid-air), Down / S to duck, P pause, M mute.
- **Features:** 5 obstacle types, 4 crypto coin types with different values, combo system (up to ×5), levels every 500 points, 3 power-ups (Magnet, Shield, 2× points), 3 difficulties, 3 themes, Web Audio sounds, top-5 leaderboard on the device only.

## What is already ready

- [x] Game built and tested: v101.0, `node --check` pass, jsdom 23/23 pass, 0 JS errors (13 Dec 2026).
- [x] Original content only: Roo, obstacles, coins and sounds are all drawn/generated in code — no copied characters, music or artwork, no Rockstar/Nintendo or other studio assets.
- [x] Honest labelling in the game and README: "in-game demo coins only — no real crypto, no real money", "no ads, no account, no in-app purchases".
- [x] Privacy: best score and top 5 stored on the device only (localStorage) — no server, no account, no tracking, no ads. This is the basis for the privacy policy (see below — the policy itself still needs writing).
- [x] Phone layout: fluid canvas, 48px touch targets, wraps at 375px, no horizontal overflow.
- [x] Short description draft (80 chars): "Help Roo hop the Outback and grab crypto coins in this fast arcade dash."
- [x] Full description draft: "Xgo Outback Dash is a fast, original 2D arcade game. Help Roo the kangaroo jump rocks, bushes, logs, cacti and snakes, grab BTC, ETH, SOL and MORPHO coins, build combos up to ×5, grab Magnet, Shield and 2× power-ups, and level up as you go. Three difficulties, three Outback themes, and a top-5 leaderboard on your device. No ads, no account, no in-app purchases — and the crypto coins are in-game demo coins only, with no real money or real trading."

## What Joel still needs to do himself

These steps need Joel's own identity, payment and decisions — they cannot be done for him:

1. **Create a Google Play developer account** — US$25 one-off fee, paid by Joel himself at play.google.com/console. Needs his Google account, identity verification and a payment method. Do not share the password with anyone.
2. **Choose the listing details** — app name, short/full description (drafts above), category (Games > Arcade), contact email, and whether the app is free (recommended: free, no in-app purchases).
3. **App icon** — 512×512 px PNG, original Xgo/Roo artwork. Not yet made — the game currently has no icon file.
4. **Screenshots** — at least 2 phone screenshots (and ideally a 7-inch tablet and feature graphic 1024×500). Take them on a real phone from the game, showing gameplay, the crypto coins and the HUD.
5. **Privacy policy** — a hosted web page stating: no account, no data collected, scores stored on the device only, no ads, no third-party tracking. Must be a real URL for the listing. Not yet written or hosted.
6. **Content rating questionnaire** — complete it in Play Console (it will ask about violence, gambling, etc.). Note: the game has no gambling — crypto coins are in-game points only, no real money — answer honestly on that question.
7. **Data safety section** — declare: no data collected, no data shared. Matches the game's actual behaviour.
8. **Target audience / ads declaration** — declare no ads; confirm the game is not directed at children under 13 as a primary audience (it is a general arcade game).
9. **App signing and release track** — Play Console handles signing; upload the wrapped app bundle to an internal-testing track first, test on a real phone, then promote to production.

## What is NOT ready

- [x] **Android wrapper / app bundle — DONE 13 Dec 2026:** Capacitor 7 wrapper in `android-wrapper/`, release .aab built cleanly (`BUILD SUCCESSFUL`, 75 tasks), debug .apk signed and verified. See `android-wrapper/BUILD.md`. Still needs an upload-key signature before Play will accept the .aab.
- [x] App icon (512×512) — made 13 Dec 2026: `android-wrapper/resources/icon-512.png` (original Xgo/Roo artwork).
- [ ] Screenshots / feature graphic — not taken.
- [ ] Privacy policy page — not written or hosted.
- [ ] Google Play developer account — not created (Joel must do this himself, US$25).
- [ ] Content rating, data safety and listing — not completed.
- [ ] Real-device test of the wrapped Android build — not done (the HTML game itself was tested in jsdom + `node --check` only, not as an installed Android app).

## Honest limits — do not claim otherwise in the listing

- The crypto coins are **in-game demo points only**. Do not describe the game as a way to earn, win or trade real cryptocurrency, and do not promise any real money.
- Do not claim the game is already on Google Play, or that it has downloads, ratings or reviews — it has none.
- Do not use any other studio's characters, logos or artwork in the icon, screenshots or description.
- The game works offline as an HTML file; the wrapped Android version's offline behaviour still needs a real-device test.

## Suggested price

Free, no in-app purchases, no ads — matching the game's current design. If Joel later wants a paid version, that is a separate decision and needs the listing updated before release.
