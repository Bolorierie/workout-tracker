# Home workout log

A single-page tracker for a home strength plan: two alternating dumbbell workouts (A and B), office-day walks, sleep and mobility, with a Pokémon card pack as the weekly reward.

Open `workout-tracker.html` in a browser. There is no build step and no server.

## What it does

- **Log:** a day-by-day view of the week. Each exercise shows the reps to beat, when to stop, and the weight or surface to use.
- **Muscle plan (from Dec 24, 2026):** two alternating workouts. When every set reaches the top of its range, the app moves that exercise to the next step (heavier backpack, lower push-up surface, new plates). If a step is too heavy, it goes back. It also handles back-to-back days, easy workouts after two drops in a row, and breaks of 14 days or more. Days before that date keep the old workouts.
- **Body and food:** morning weight, waist and a daily protein target.
- **Check-ins:** after 4 and 8 weeks, the app checks attendance, progress and weight, and says what to change.
- **My equipment:** backpack, low step, plates and heavier dumbbells decide which steps you get.
- **This week:** strength workouts, walks of 20+ minutes, brisk walking minutes and nights of 7+ hours of sleep.
- **Weekly pack:** 3 strength workouts and 3 walks earn a pack, which can be opened as soon as it's earned. The best pull is searched from real cards.
- **My pulls:** every pull as a holo card that tilts and shines, with a close-up view and a foil effect matched to the card's rarity.
- **Colors:** the page accent follows the Pokémon type of the newest colorful pull (or stays classic blue).

## Data

Everything is saved in the browser's local storage, on that device only. Use **Export backup** in the footer now and then; backup files (`workout-log-backup-*.json`) are ignored by git so personal data stays off GitHub.

## Online services

- Card search, card images and rarity: [TCGdex](https://tcgdex.dev) (free, no key).
- Foil textures: loaded from the pokemon-cards-css repo via jsDelivr.

## Credits and license

The holo foil and shine styles are adapted from [simeydotme/pokemon-cards-css](https://github.com/simeydotme/pokemon-cards-css), which is licensed under GPL-3.0. This project is therefore released under GPL-3.0 as well: see [LICENSE](LICENSE).

Pokémon and card images are not covered by that license. They are © Nintendo / Creatures / GAME FREAK / The Pokémon Company. This is a personal, non-commercial project.
