# JapanGuessr

Daily Japan trivia guessing game for a family learning about Japan. A beginner-friendly sister of IrishGuessr (same engine). Single static page (`index.html`) hosted on GitHub Pages from `main` / root. No build step, no backend.

## Audience and tone (decided)
- Players know little about Japan and want to learn. Keep answers well known and hints friendly.
- Hint 1 says what kind of thing the answer is ("I'm a company that makes cars.") plus an easy clue. Hint 5 is close to a giveaway.
- Every answer shows its Japanese name (`jp`) and a "Did you know?" fact (`learn`) when revealed.

## Game rules (decided)
- 5 answers a day, always in this order: 🗾 Places, 🍣 Food, 🎎 Culture, 🏷️ Brands (famous Japanese companies), 🏠 Everyday (daily life: chopsticks, onsen, slippers…). History and Nature were tried and dropped as too hard for this family. `GENRES` drives the count; nothing else is hard-coded to it.
- 5 hints per answer, green → red (`HEAT`). Players reveal hints when they want.
- Letter blanks are shown from the start: word lengths only, first letters from hint 3, first and last letters at hint 5 (`blanks()`).
- Unlimited guesses. Each wrong guess costs 2 points (`WRONG_PTS=2`); repeats are free. Guesses show as red/amber/green chips.
- On hint 5 the reveal button becomes "Give up" (0 points).
- One attempt per day; progress is saved after every step.

## Word of the day
- `WORDS`: one easy Japanese word per day `{w, jp, mean, say, tip}`, cycling with `BANK`.
- Shown on the start screen with a 🔊 button (browser speech, `ja-JP` voice; hidden if unsupported).
- The results screen asks "Do you remember?" with 3 meanings to pick from. It doesn't affect the score; the answer is saved as `quiz`.

## Scoring
- `POINTS=[100,80,60,40,20]` for solving on hint 1–5. `MAXPTS` = 100 × categories = 500 per day.
- `MIN_SOLVED=10`: a solved answer never scores below 10.

## Answer matching (deliberately forgiving)
- Same as IrishGuessr: ignores case, accents/macrons, punctuation, word order, filler words and place words (mount, island, lake…), doubled letters; allows typos by length.
- English (romanised) answers only. Put common spellings and English names in `alt` (e.g. "Mt Fuji", "Fujiyama", "Pokemon").
- A hint must never contain the answer or an `alt`.

## Puzzles
- `BANK` in `index.html`: 7 days (2–8 Dec 2026), each `[place, food, culture, brand, everyday]`. After day 7 it cycles back to day 1.
- Entry: `{a, p:[lat, lon, label] (optional), alt, jp, learn, h:[5 hints]}`. Hints are first person ("I'm…").
- All facts are checked against Wikipedia before going live.
- Puzzle number is days since 2026-12-02 (puzzle #1; restarted from the 1 Dec start), using local midnight.

## Map
- `MAP` is Japan's outline from Natural Earth 1:10m land (public domain), simplified. Pins use `p`.

## Old saves
- Saves from the 3-category version that were already finished resume at the first new category, so nobody loses today's game.

## State
- `localStorage` key `japanguessr-v2` on each device (changed from `japanguessr` to reset everyone when the week restarted). No shared leaderboard.

## Known limits
- Answers are visible in the page source.
