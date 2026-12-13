# Xgo Outback Dash — v1.2

An original Australian arcade game: help Roo hop the rocks and grab the gold coins in the Outback. Score points for distance and coins, and try to beat your best.

## What's new in v1.2
- 2027-spec polish: glassy HUD and demo-log panel with soft shadows and rounded corners, tighter header, tabular numbers on score/coins/best, larger touch targets (48px Start button), focus-visible outline, responsive phone + desktop layout (shorter canvas on small phones), and a small on-screen demo log ("Demo log · simulated entries only", timestamped, capped at 8, with Clear) for game starts, coin milestones and game over.
- Privacy note added on screen: best score stored on this device only — no account, no tracking, no ads.
- No price change. Demo only, no real money.

## What's new in v1.1
- Coins are easier to collect: lowered from y=170 to y=205 and the pickup window widened from 30 to 36, so a small hop now grabs a coin. Everything else unchanged.

## What it does
- Jump with Space, tap or click — works on desktop and phone
- Rocks to jump over, gold coins to collect (+25 points each)
- Speed increases as you play; score, coins and best score shown on screen
- Best score saved on your device only (localStorage)
- Everything is drawn with code — no copied characters, music or artwork

## What it is NOT
- Not a copy of any existing game, and not using any Rockstar, Nintendo or other studio's characters, code or assets. Roo is an original code-drawn kangaroo.
- No ads, no account, no in-app purchases, no real money.

## How to use it
Open `index.html` in any modern browser. No install, no server, no internet needed.

## How it differs from existing Xgo products
`fps-game-engine` (Ned Kelly: Future Killer) is a 3D-style first-person shooter. This is a small, simple 2D arcade game — a different genre, a different audience, and a much quicker game to pick up.

## Plan
1. Ship as a single-file HTML game (done — `index.html`).
2. Add difficulty levels (Easy / Normal / Hard) and a pause button.
3. Add simple sound effects made with the Web Audio API (no audio files to copy).
4. Optional: a Gumroad listing at the affordable end of the catalogue, once Joel approves the name and price.

## Status
Local draft only. Not published, not on GitHub, not on Gumroad. Awaiting Joel's approval.

## Testing

v1.2 re-test, 13 Dec 2026: `node --check` pass; jsdom 8/8 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", core actions work and are logged, Clear log works.
