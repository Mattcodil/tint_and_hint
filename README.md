# رنگ و اشاره · Tint & Hint

A pass-and-play color guessing game for 3–10 players on one phone, in Persian and English.
Inspired by the mechanic of color-clue board games. The name and art are original.

## How to play

1. Each turn one player is the cue-giver and sees a secret color on a 30×16 board (480 colors).
2. They say a one-word clue (no color names). Everyone else places a marker.
3. The cue-giver gives a clue of up to two words and everyone places a second marker.
4. Guess points: exact square 3, touching square 2, one square away 1.
   The cue-giver scores 1 for each marker touching the secret color (max 3).

## Run

It is a single static file. Open `index.html` in a browser, or serve the folder with any static server.

## Features

- Sound and haptics, synthesized in the browser (toggle in the top bar)
- Touch magnifier: press and drag on the board, release to keep the square
- Iranian color names (lapis, turquoise, saffron, jade...) shown to the cue-giver as inspiration
- Player avatars: 10 marker shapes, tap a player's shape in setup to change it
- Ghost marker preview and a drop animation when placing
- Staged reveal of the secret color, with a different sound for exact, close and missed guesses (tap to skip)
- Light and dark theme toggle

## Visual identity (v1.2)

- Luxury-toy look: soft round forms, glossy 3D buttons that press down, champagne-gold hairlines
- Main menu with a 3D logo, floating glossy orbs and a big Play button
- Ten 3D player pieces (star, gem, flower, crown, rounded cube, heart, moon, orb, hexagon, drop), each with its own color and number
- The 480 color squares stay flat and true: no gloss or gradient on the board
- Glass magnifier with a champagne ring, soft zoom on the selected square
- Reveal wave and sparks, animated score counters, trophy and confetti at the end
- Light theme (ivory) and a separate dark theme (deep purple with glow)
- Local stats (games, best score, exact guesses, accuracy)

## Ideas

- Team mode, daily solo challenge
- Online rooms
