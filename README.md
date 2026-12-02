# MLB postseason model

I built this to predict the 2026 MLB postseason. It pulls every Statcast pitch of the 2026 regular season from Baseball Savant, builds hitter and pitcher profiles by pitch type, rates every pitcher's stuff with a gradient-boosted model, and learns how each manager uses his bullpen. Then it plays games one plate appearance at a time. Simulating the bracket 5,000 times gives every team's odds to win each round and the World Series.

It started as a scouting report for a possible White Sox vs Rays ALCS and grew into a model of the whole bracket. The real ALCS ended up being Rays vs Guardians, but the two-team deep dive works for any matchup.

Live dashboard: https://whynot616.github.io/mlb-postseason-model/

There are two pages, published with GitHub Pages. `docs/index.html` is the postseason hub: every series simulated from the live bracket, each team's odds by round, the next game in every series with the model's line next to the betting market's, and the model's track record. `docs/series.html` is the deep dive for any two teams in `config/series.yaml`, with pitch mix, hitter vs starter, zones, platoon splits, bullpens, defense and park.

## What it found

Everything below is scored on data the model never saw while it was being fit. Settings were picked on separate validation windows, never on the test set. I'd rather be straight about these numbers than oversell them.

Plate appearances. Trained on games before August 1 (124,562 PAs) and tested on the 58,591 PAs after, the outcome model's log loss was 1.4395 against 1.4569 for league averages, about 1.2% better. On the 2,917 plate appearances of the 2026 postseason it was 1.8% better. Single plate appearances are mostly noise, so a gain of a percent or two is about what a good model gets.

Two ideas didn't pan out. Tilting outcomes by pitch mix made validation loss worse, so its weight is zero and the pitch-mix tables are only descriptive. The Stuff+ model added nothing as a direct adjustment either. Used as each pitcher's starting point before his own results, it helped by 0.02% on the test set, which is real but tiny.

Games. These are the 777 games from August 1 to the end of the season, predicted using only information available before each game (actual lineups and starters, recent bullpen use). Lower Brier is better.

| Predictor | Brier score |
|---|---|
| DraftKings closing line | .2372 |
| This model | .2387 |
| Log5 on win% | .2392 |
| Log5 on Pythagorean record | .2419 |
| Home field only | .2486 |
| Coin flip | .2500 |

It clearly beats home field and a coin flip. Against the simple log5 baselines it's about even, and the market is better than it. A regression of results on the market line plus the model's disagreement with it found no reliable information in those disagreements. Calibration is reasonable: favorites it gave 57.8% on average won 59.3% of the time. In the 40 postseason games its Brier was .2443 to the market's .2440, but 40 games is far too few to mean much.

October scoring. Across the 2021 to 2025 postseasons (208 games), teams scored about 90% of what their regular-season numbers predicted (95% interval 85% to 96%), so the simulator scales scoring down to match.

The bracket. On October 6, during the Division Series, the model had Milwaukee as the most likely champion at 33%. The Brewers beat Tampa Bay in five games to win the World Series.

## Known limits

The weakest parts are the starter hook and bullpen logic, which come from regular-season usage, and the October scoring adjustment, which is one number fit on 208 games. Managers pull starters earlier in October than the model assumes.

There's no injury or roster feed. Announced probables and recent lineups are the only signal, and wrong picks have to be pinned by hand in `config/playoffs.yaml`. The rotation picker takes the most rested of a team's last four starters with at least four days off, so it doesn't know about openers or bullpen games. Games in rounds where the teams aren't set yet use the standard 2-3-2 home pattern by seed.

## How it works

| Step | Module | What happens |
|---|---|---|
| Data | `data.py` | Pulls Statcast pitch data (league-wide or just the two teams), Savant leaderboards (OAA, sprint speed, framing, baserunning, park factors) and the MLB schedule. Caches to `data/raw/` and refreshes incrementally. |
| Features | `features.py` | Cleans types, tags swings/whiffs/outcomes, builds a plate-appearance table, computes expected run value (xRV) and an empirical leverage index for every game state. |
| Matchups | `matchups.py` | Pitch-type run value profiles for every hitter and pitcher with two-level shrinkage, pitch usage by batter side, and the arsenal edge for any hitter vs pitcher pair. |
| Outcome model | `pa_model.py` | Probabilities of K, BB, 1B, 2B, 3B, HR and outs for any plate appearance (multinomial odds ratio with platoon splits), plus a pitch-mix tilt. Includes a backtest. |
| Stuff | `stuff.py` | Gradient-boosted model of a pitch's count-neutral run value from velocity, movement, spin, extension, release and arm angle. Rates every pitcher (Stuff+). The PA backtest decides on held-out games whether it enters the outcome model, and how (as a tilt, or as each pitcher's starting point before his results). |
| Bullpens | `bullpen.py` | Every relief appearance with entry inning, score, leverage, rest and results. Roles, situational splits, starter hook patterns, and a usage model of which reliever each manager calls in each situation. |
| Simulation | `simulate.py` | Plays games PA by PA: outcome draws, baserunning, starter hooks, bullpen choices and fatigue across the series calendar, postseason extra-inning rules. Bootstraps the season for an uncertainty range. |
| Game backtest | `backtest_games.py` | Predicts real games from pregame information only (actual lineups and starters, recent bullpens, real fatigue) and scores them against coin flip, home field and log5 baselines with bootstrap intervals. |
| October scoring | `postseason_env.py` | Actual vs expected scoring in the 2021-2025 postseasons; the simulator is calibrated to it. |
| Market | `market.py` | Matches DraftKings lines (via ESPN) to games. Benchmark only, never an input. |
| Series report | `pipeline.py`, `aggregates.py` | Runs the deep dive and writes `output/dashboard_data.json` and `docs/series.html`. |
| Bracket | `playoffs.py` | Seeds, series and probable starters from the MLB Stats API, rotations and lineups from recent games, then simulates the rest of October. Writes `output/bracket.json` and `docs/index.html`. |

## Setup (VS Code)

```bash
git clone https://github.com/WhyNot616/mlb-postseason-model.git
cd mlb-postseason-model
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
```

Open the folder in VS Code and pick the `.venv` interpreter. The repo includes recommended extensions,
pytest settings and two launch configurations (Run and Debug panel).

## Running it

```bash
alcs pull                 # first run: every 2026 pitch, about 30 minutes; later runs only fetch new days
alcs pull --scope teams   # faster alternative: only games involving the two teams (no backtest)
alcs build                # series deep dive: fit, backtest, simulate 5,000 series + 20 bootstrap reruns
alcs playoffs             # whole bracket: 5,000 simulated Octobers, next-game lines vs market, hub page
alcs build --n 500 --bootstrap 0 --skip-backtest   # quick iteration while editing
alcs backtest             # plate-appearance model check
alcs history              # fit the October run environment on the 2021-2025 postseasons
alcs backtest-games       # predict every 2026 playoff game and every game after Aug 1 pregame, score them,
                          # and compare with DraftKings closing lines (via ESPN)
alcs render               # rebuild both pages from the last saved output
alcs all                  # pull new data, build the deep dive, simulate the bracket
```

If the `alcs` command is not found, use `python -m alcs_model <command>`. Open `docs/index.html` in a
browser to see the hub, or `docs/series.html` for the deep dive. `notebooks/explore.py` has VS Code notebook cells for poking at one
matchup, one bullpen, or the leverage table.

## During the playoffs

The bracket needs no config: seeds, matchups, schedule and announced starters come from MLB, and each
team's rotation and lineups (against right- and left-handed starters) come from its most recent games.
When the automatic picks are wrong (an injured starter, a new leadoff hitter), pin them in
`config/playoffs.yaml`:

```yaml
rotation:            # starters in order, by MLBAM id; used once announced probables run out
  TB: [656876, 642547, 607259, 643377]
lineups:
  CWS:
    vs_R: [ ...nine ids... ]
exclude_pitchers: [663556]   # off the roster or hurt
```

## Updating the series deep dive

Edit `config/series.yaml`:

- `rotation`: starters by game, by MLBAM id (the number in a player's Baseball Savant URL). Use
  `opener_max_bf` and `bulk` for an opener plus bulk pitcher.
- `lineups`: batting orders against right-handed and left-handed starters.
- `bullpen`: `auto` picks pitchers active in the last four weeks. Use `exclude` and `include` to
  match the announced roster (McClanahan is excluded by default after his forearm injury).
- `schedule`: dates drive bullpen rest in the simulator.

Then run `alcs all`.

## Running it on GitHub

`.github/workflows/refresh.yml` runs the full pipeline on GitHub's servers and commits both pages.
Start it from the Actions tab with "Run workflow". On its own it runs every morning through the
World Series (full run, about 90 minutes) and again every afternoon in bracket-only mode (about 15
minutes), which picks up announced starters and posted lines. `.github/workflows/ci.yml` runs the tests on every push. Turn on GitHub Pages (Settings,
Pages, deploy from branch `main`, folder `/docs`) to get a public link to the dashboard.

## Working with Claude Code

The repo is set up as a Claude Code project. Open a terminal in the folder and run `claude` (or use the
Claude Code extension in VS Code). It reads:

- `CLAUDE.md`: layout, commands, conventions and gotchas
- `NOTES.md`: current status, backtest findings, decisions and known limitations
- `.claude/settings.json`: tests, the `alcs` commands and read-only git commands run without asking;
  pushing and dispatching the workflow ask first; force pushes and committing raw data are blocked
- `.claude/skills/`: project commands

| Command | What it does |
|---|---|
| `/refresh [bracket\|full]` | pull new data, re-simulate, summarize what moved, publish on request |
| `/pin <team> <change>` | pin a starter, lineup or excluded pitcher in `config/playoffs.yaml` and re-simulate |
| `/game-preview <team>` | short preview of a team's next game: starters, model vs market, how much to trust it |
| `/model-check` | run the tests and an honest read of every backtest |
| `/new-series <T1> <T2>` | point the deep dive at another matchup (the real ALCS, NLCS or World Series) |

`alcs who "<name>"` looks up a player's MLBAM id for any of the config files.

## Data and terms

Statcast and MLB data come from Baseball Savant and the MLB Stats API and remain subject to MLB
Advanced Media's terms. Raw data is not committed to this repository; the pipeline downloads it to
`data/raw/`. Please keep request volume reasonable.

## Tests

```bash
pytest
```

Tests run on a synthetic season with the same columns as Statcast, so they need no network access.
