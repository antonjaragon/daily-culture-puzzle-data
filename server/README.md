# Puzzles server

The app downloads `puzzles.json` each time Mystery opens, saves a copy on the
phone, and falls back to that copy (or to the puzzles built into the app) when
offline. So you can add puzzles without releasing a new app version.

## Hosting (free): GitHub Pages on a small public repo

This app repo is private, and GitHub Pages is free only for public repos, so
the puzzles live in a separate public repo that holds just this one file.

1. Create a **public** repo named `daily-culture-puzzle-data` on GitHub.
2. Copy `server/puzzles.json` into it (at the top level) and push.
3. In that repo: Settings > Pages > Source "Deploy from a branch",
   branch `main`, folder `/ (root)`, Save.
4. After a minute, check that
   https://antonjaragon.github.io/daily-culture-puzzle-data/puzzles.json opens.

That URL is set in `lib/core/config.dart`. To use another one for a build:
`flutter run --dart-define=PUZZLES_URL=https://...`

Note: the file is public, so anyone who looks can see upcoming answers. That
is normal for daily puzzle games, but don't put anything private in it.

## Adding a puzzle

Add an item to `items` and push. Fields:

| field       | value                                                     |
|-------------|-----------------------------------------------------------|
| `date`      | optional, `YYYY-MM-DD`: the day this is the answer        |
| `name`      | what players type; must be unique                         |
| `kind`      | `person`, `invention`, `event` or `monument`              |
| `year`      | whole number; negative for BC (birth/invented/happened/built) |
| `continent` | e.g. `Europe`, `Asia`, `Africa`, `North America`, `South America`, `Oceania` |
| `field`     | e.g. `Science`, `Arts`, `Politics`, `Music`, `Architecture` |

- An item **with a date** is the answer on that day for everyone.
- An item **without a date** is only added to the names players can guess.
- Days with no dated item use the rotation of the puzzles built into the app.
- Only schedule days in the future, and never change a past day: players who
  already played it would see a different answer.

Before pushing, check the file (from the app repo):

```
dart run tool/check_puzzles.dart path/to/puzzles.json
```

It lists problems and shows the next 14 days. Phones see the change the next
time they open Mystery, usually within about 10 minutes of the push.
