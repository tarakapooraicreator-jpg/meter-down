# Meter down

A small Mumbai auto game. All the rules are written in Blood (`main.blood`). The web page (`index.html`) draws the street and passes on taps.

**Play it here:** https://tarakapooraicreator-jpg.github.io/meter-down/

- **Controls:** tap the left or right side, or use the arrow keys. P pauses.
- **Goal:** pick up passengers and finish the ride without a crash. A crash costs a life, and the passenger leaves without paying.
- **Size:** the Blood part is 4,364 bytes (`game.wasm`), and it is already inside `index.html`.

## Tests

Six tests in `main.blood`, all passing on Blood 0.0.28. Two of them try random games: every row of traffic must leave one lane open, and a careful robot driver must survive two minutes.

We also ran the finished file through 1,000 three-minute games with a simple robot driver. It never crashed.

## Build it yourself

    blood test
    blood build meter_down.main --target wasm32-unknown-unknown --emit cdylib --release --opt z -o game.wasm

We built it on Ubuntu 24.04 with Clang 19 and wasm-ld 19. The page holds its own copy of `game.wasm` as text, so a new build has to be pasted into `index.html`.

The code was written with AI. Blood is at a very early stage, so a later version may not accept it.

## Licence

MIT, see `LICENSE`. Use it, change it, share it.
