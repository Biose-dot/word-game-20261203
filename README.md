[![make.fun](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/Biose-dot/word-game-20261203/rank.svg)](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/Biose-dot/word-game-20261203/reward.svg)](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

# WORD LADDER RUSH

Turn the start word into the target word by changing **exactly one letter at a time** — every step must be a real English word — before the 60-second clock runs out.

Example: `COLD → CORD → CARD → WARD → WARM`

## Play it

Open `game/index.html` in any browser. No install, no network, no setup — it plays fully offline.

## How to play

1. Press **START CLIMBING**.
2. Type a word that changes exactly **one letter** of the current word and is a real English word.
3. Press **CLIMB** (or Enter). Green = valid step, red = invalid (with the reason shown).
4. Reach the target word to finish the ladder and collect the time bonus.
5. You have **3 lives** — running out of time or giving up costs one.

## The twist

- **60-second timer per ladder** (45s from level 4) — wordplay as an arcade sprint.
- **Combo multiplier up to ×5** for consecutive clean steps; one mistake resets it.
- **Words get longer as you level up**: 4 → 5 → 6 letters, then the cycle repeats faster.
- **Par scoring**: every ladder has an optimal step count; finish at par for a "PERFECT PAR!" callout.
- **Smart hints** (−15 points): suggests a word one step away and closer to the target.
- **23 hand-built ladders**, all guaranteed solvable, plus a 900+ word built-in dictionary.

## Controls

- Keyboard: type letters, Enter = climb.
- On-screen keyboard: tap letters, ⌫ delete, ENTER climb.
- HINT (−15 pts), GIVE UP (−1♥), PLAY AGAIN after game over.

See `dossier.md` for the full design notes.
