# WORD LADDER RUSH — Dossier

## The game in one line
Turn the start word into the target word by changing **exactly one letter at a time** — every step must be a real English word — before the 60-second clock runs out.

## How to play
1. Press **START CLIMBING**.
2. Look at the mission banner: e.g. `COLD → WARM`, par 4 steps, 4 letters.
3. Type a word that changes **exactly one letter** of the current word and is a real word in the built-in dictionary — e.g. `COLD → CORD → CARD → WARD → WARM`.
4. Press **CLIMB** (or Enter). Valid step: green flash, points, combo grows. Invalid step: red flash + shake, with a message explaining why (not a word / too many letters changed / already used).
5. Reach the target word to finish the ladder, collect the **time bonus** (remaining seconds × 2) plus a level bonus, and move to the next, longer ladder.
6. You have **3 lives**. Running out of time or giving up costs one life. Lose all three and the run ends.

## Controls
- **Keyboard**: type letters, Enter = climb. Backspace deletes.
- **On-screen keyboard**: tap letters, ⌫ to delete, ENTER to climb.
- **HINT (−15 points)**: fills in a word that is one step away and closer to the target.
- **GIVE UP (−1♥)**: skip a ladder you are stuck on.
- **PLAY AGAIN**: restart a fresh run after game over.

## The twist (why this is original)
Classic word ladders are slow, untimed puzzles. **WORD LADDER RUSH** turns the ladder into an arcade sprint:

- **The clock is the enemy.** 60 seconds per ladder (45s from level 4) forces fast, instinctive wordplay instead of slow dictionary thinking.
- **Combo multiplier.** Consecutive clean steps raise the score multiplier up to ×5 — one mistake resets it, so accuracy under pressure matters as much as speed.
- **Escalating word length.** Level 1 = 4-letter words, level 2 = 5, level 3 = 6, then it cycles faster. The game literally grows with you.
- **Par scoring.** Every ladder has a par (the optimal step count). Finishing at par earns a "PERFECT PAR!" callout; beating it is possible with creative shortcuts.
- **Smart hints.** The hint doesn't just give an answer — it picks a word that is one step away *and* measurably closer to the target, teaching the player the strategy as they play.
- **Guaranteed solvable.** All 23 ladders are hand-built chains where every step changes exactly one letter, and the dictionary (400+ 4-letter words, 400+ 5-letter words, 150+ 6-letter words) is validated by length at load time — the game can never hand you an impossible puzzle.

## Why it is fun to replay
- **Every run is different**: ladders are shuffled, so no two runs play the same order.
- **Chasing the perfect run**: par, combo ×5, and the time bonus create a clear skill ceiling to chase — a perfect run is worth far more than a sloppy one.
- **Short sessions, instant restart**: a ladder takes under a minute; a full run takes 5–10 minutes. "One more try" is always cheap.
- **Best score persists** (localStorage) so there is always a personal record to beat.
- **Skill is real**: the more English words you know, the faster you spot shortcuts — vocabulary *is* the power-up.

## Technical notes
- Single self-contained file: `game/index.html` — pure HTML/CSS/JS.
- **No network**: no external images, fonts, fetches, or CDNs. Open the file in any browser and play offline.
- **No setup**: double-click `index.html` — the game starts in under a second.
- Dictionary and ladders are embedded in the page; sounds are tiny generated WebAudio beeps (no audio files).
- Works with keyboard or mouse/touch; responsive layout down to phone widths; designed to look complete at 1280×480.
