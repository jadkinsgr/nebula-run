# Nebula Run

A turn-based scrolling space shooter board game for 1 to 6 pilots, playable in the browser. Hot-seat play on one screen, with optional CPU pilots.

## Play

**Play it live: https://jadkinsgr.github.io/nebula-run/**

Or open `index.html` in any modern browser. No build step or server needed.

## Rules in short

- Each round, every pilot secretly plays one of two Sensor cards. Highest bid goes first.
- On your turn, choose **Battle** (1 free move + 1 free shot, extra actions cost 1 then 2 energy) or **Power down** (+2 energy and the shop).
- **Threat** is set when your turn ends. Each space you move on your next turn cuts it by 1. What's left comes off your energy.
- After everyone goes, the screen scrolls down one row. Ships on the bottom row get shoved up.
- At 0 energy you explode, and every other pilot still flying gets +2 Glory. You relaunch next turn with full energy and keep your upgrades.
- The game ends when both Dreadnought cores are destroyed or the arena shrinks to 2 rows. Most Glory (including your secret mission) wins.

Inspired by arcade shoot 'em ups and the board game The Battle at Kemble's Cascade. All art, names, and content are original.
