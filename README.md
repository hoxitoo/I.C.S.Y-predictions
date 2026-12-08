<div align="center">

# I.C.S.Y. — public forecast journal

**Calibrated pre-match forecasts for professional Counter-Strike 2, published before every match and checked against the results.**

[![Publish](https://github.com/hoxitoo/I.C.S.Y-predictions/actions/workflows/publish.yml/badge.svg)](https://github.com/hoxitoo/I.C.S.Y-predictions/actions/workflows/publish.yml)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/license-CC%20BY--SA%204.0-lightgrey.svg)](LICENSE)
![Model](https://img.shields.io/badge/model-team__blend__roster%200.3.1-blue)
![Journal](https://img.shields.io/badge/journal-append--only-success)

**English** · [Русский](README.ru.md)

### [Open the website →](https://hoxitoo.github.io/I.C.S.Y-predictions/)
Upcoming matches, results and the live track record, in English and Russian.

Telegram channel: [t.me/ICSYpublic](https://t.me/ICSYpublic) — new forecasts and results, each linked to its line in this journal.

</div>

> [!IMPORTANT]
> This is an analytics and research project. **It is not betting advice**, it shows no odds and it is not affiliated with any bookmaker, with Valve, HLTV or Liquipedia. A forecast of 60% is expected to be wrong in about 4 cases out of 10: that is what a calibrated forecast means.

## What this is

I.C.S.Y. (*I Can See You*) forecasts upcoming professional CS2 matches and says how far each number can be trusted. This repository is its **public track record**:

- every forecast is committed here **before the match starts**;
- results are recorded automatically after the match;
- nothing is ever edited or deleted: a re-forecast is a new line that points to the old one.

Anyone can check the accuracy and calibration from the files alone: no account, no API, no trust in the author required.

## What is published now

| Item | Details |
|---|---|
| **Forecast** | Probability that each team wins the series (`series_winner`); for a Bo3 since 01.12.2026 also the probability that each map of the pool gets played (`map_played`, model `map_pool` 0.1.1) |
| **Matches** | Upcoming matches on Liquipedia where at least one team is in the top 70 of any Valve Regional Standings ranking (global, Europe, Americas, Asia). Both teams need at least 5 series in the last 180 days. Liquipedia's match list shows only the next twenty or so matches, so the matches of running events and of qualifiers are also read from the tournament pages (since 19.11.2026), and teams and results the list lags behind on are filled from them |
| **Not forecast** | Bo2 series (they can end 1:1), matches with an unknown opponent, teams without ranked history |
| **Model** | `team_blend_roster` 0.3.1 since 08.12.2026 (0.3.0 from 01.11.2026, 0.2.2 from 30.10.2026, 0.2.1 from 26.10.2026, 0.2.0 from 18.10.2026, 0.1.0 before), details [below](#current-model) |
| **Schedule** | Every hour at :17 UTC, started by an external scheduler (GitHub's own schedule starts runs hours late or skips them). A match is usually forecast days ahead, as soon as both teams are known |
| **Telegram** | [t.me/ICSYpublic](https://t.me/ICSYpublic): new forecasts and results after every run, each linked to its journal line |
| **Weekly reports** | [`reports/weekly/`](reports/weekly/) since 19.11.2026, described below |
| **Coming next** | Player forecasts (kills, deaths, ADR with intervals), maps in Bo1 and Bo5 |

## How it works

```mermaid
flowchart LR
    A[Valve Regional Standings<br/>ratings and series history] --> C[Model<br/>team_blend_roster]
    B[Liquipedia<br/>schedule, results,<br/>event line-ups] --> C
    C --> D[predictions/<br/>committed before the match]
    B --> E[results/<br/>after the match]
    D --> F[Track record:<br/>log loss, Brier, calibration]
    E --> F
    D --> G[Website and<br/>Telegram channel]
    E --> G
```

The [publish workflow](.github/workflows/publish.yml) runs every hour, and the [site workflow](.github/workflows/site.yml) rebuilds the website after every run:

1. collect fresh data;
2. record the results of finished matches;
3. forecast new upcoming matches;
4. commit and push;
5. post new forecasts and results to the Telegram channel.

Every commit is made by a public workflow run with its own timestamped log on GitHub. That, not the author's word, is the proof that a forecast existed before the match.

## Repository layout

| Path | Contents |
|---|---|
| [`predictions/YYYY-MM-DD.jsonl`](predictions/) | Forecasts created that day (UTC), one JSON object per line |
| [`results/YYYY-MM-DD.jsonl`](results/) | Match outcomes recorded that day |
| [`reports/weekly/YYYY-Www.json`](reports/weekly/) | Weekly calibration report (ISO week, UTC), since 19.11.2026 |
| `telegram/posted.jsonl` | What was posted to the Telegram channel and when (append-only) |

**Weekly reports** are written by the publishing bot on its first run after a week has ended and are never rewritten. A week holds the series settled in it, scored as in the track record, and the record to date. Every series also lists the probabilities of two simple models on the same match: Elo by team name (no line-ups) and calibrated VRS points (50% without points). Their parameters were frozen before the journal began (fitted on series before 01.07.2025); their probabilities are rebuilt after the fact from the data known before the forecast, not published in advance. The reports are derived from the journal and are not part of its format.

## Journal rules

1. **Append-only.** Lines are never changed or removed. History is protected from force-pushes.
2. **Before the match.** A forecast counts only if its `created_at` is earlier than the **actual** start of the match, taken from the result record. Scheduled times often move: a match planned for 11:00 may start at 11:25.
3. **Re-forecasts** keep the same `match_id` and point to the previous line through `supersedes`; a new model version re-forecasts every open match once (`reason: new_model_version`), and so does a changed event line-up on Liquipedia before the match (`reason: lineup_change`, never back to an older line-up). The track record uses the last forecast made before the start and is also reported for the first one, so re-forecasts cannot improve the record after the fact.
4. **Corrections** of data errors are new lines with `correction_of` and `reason`. The original stays visible.
   - A result counts only if its match started after the first forecast of that `match_id`. A line that breaks this is ignored and corrected by a later line (`reason: result_before_forecast`).
   - If two `match_id`s turn out to be one real match, the later one gets `duplicate_of` and the match is scored once, with the forecasts of both.
   - On 10.10.2026 schema 0.2 settled two forecasts of a grand final with the upper-bracket final of the same teams, which had ended before they were made. Both lines were ignored by the scoring rule and corrected by schema 0.3 lines.
5. **Every line names its model version and parameters.** The track record is reported per version and overall.
6. **Not scored:** forfeits, draws and matches not played as listed. They are still recorded in `results/`.
7. **Not played as listed.** Liquipedia brackets are edited: a pair listed when the forecast was made may never meet. If a match has no result 3 days after its planned start, a result line closes it with `outcome.not_played` and `reason: not_played`. If the same teams meet later, that match is forecast under a new `match_id`. Since 04.12.2026: if the same teams have exactly one settled match in the journal on the same tournament page or a subpage of it, started within a day of the planned start, the unplayed match was that match listed twice, and the line closes it with `duplicate_of` and that match's outcome instead: the real match is scored once, with the forecasts of both.

## Record format

<details>
<summary><b>Forecast</b> (<code>predictions/*.jsonl</code>), example with illustrative numbers</summary>

```json
{
  "prediction_id": "20261009T171700Z-1f0c3a9e5b7d2c41",
  "created_at": "2026-10-09T17:17:00+00:00",
  "schema_version": "1.1",
  "model": {"name": "team_blend_roster", "version": "0.3.0",
            "params": {"roster_elo_k": 256.0, "vrs_scale": 0.42, "blend_roster_prev_lineup_weight_elo": 0.4,
                       "logit_scale": 1.275, "logit_scale_bo1": 0.875, "logit_tail": 3.0,
                       "round_margin_lam": 1.0, "round_margin_slope": 10.0, "round_margin_beta": 0.6},
            "lineup_source": "liquipedia_event"},
  "match": {
    "match_id": "1f0c3a9e5b7d2c41",
    "source": "liquipedia",
    "start_time": "2026-10-10T13:45:00+00:00",
    "event": "ESL Pro League Season 24 - Playoffs",
    "event_page": "ESL/Pro League/Season 24",
    "stage": "Playoffs",
    "format": "bo3",
    "team_a": {"title": "Team Vitality", "name": "Vitality", "vrs_name": "vitality", "vrs_global_rank": 1,
               "lineup": ["..."], "lineup_source": "liquipedia_event"},
    "team_b": {"title": "Aurora Gaming", "name": "Aurora", "vrs_name": "aurora", "vrs_global_rank": 9,
               "lineup": ["..."], "lineup_source": "last_known"}
  },
  "target": {"type": "series_winner", "map": null, "player": null},
  "forecast": {"p_team_a": 0.61},
  "interval": null,
  "confidence": {"index": 82, "reasons": [{"code": "series_180d_min", "value": 41}]},
  "scope_tier": "global_top30",
  "attribution": ["Valve Regional Standings (event data: HLTV.org)", "Liquipedia (CC BY-SA 3.0), https://liquipedia.net/counterstrike/"],
  "supersedes": null,
  "correction_of": null,
  "reason": null
}
```

</details>

<details>
<summary><b>Result</b> (<code>results/*.jsonl</code>)</summary>

```json
{
  "schema_version": "1.1",
  "match_id": "1f0c3a9e5b7d2c41",
  "settled_at": "2026-10-10T17:17:00+00:00",
  "source": "liquipedia",
  "start_time": "2026-10-10T14:10:00+00:00",
  "teams": {"team_a": "Team Vitality", "team_b": "Aurora Gaming"},
  "outcome": {"winner": "team_a", "score": "2:1", "forfeit": false,
              "maps": [{"map": "Mirage", "score": "13:9"}, {"map": "Nuke", "score": "11:13"},
                       {"map": "Inferno", "score": "13:7"}]},
  "source_fetched_at": "2026-10-10T17:16:41+00:00",
  "attribution": ["Liquipedia (CC BY-SA 3.0), https://liquipedia.net/counterstrike/"],
  "correction_of": null,
  "reason": null,
  "duplicate_of": null
}
```

</details>

| Field | Meaning |
|---|---|
| `match_id` | Journal ID of the match. Liquipedia has no stable match ID, so it is issued at the first forecast and later sightings are linked by tournament, stage, both teams and a start time within 3 days. Since 19.11.2026 a sighting of both teams on the same tournament page or one of its subpages within 2 hours of the start is linked too, whatever the stage is called: a match found on a tournament page and listed later on the matches page keeps one ID. Since 28.11.2026 team names are compared through Liquipedia redirects: a title that redirects to a team page (a renamed team, an alias) is that team |
| `start_time` | In a forecast: the scheduled start. In a result: the actual start |
| `team_a.title` | Liquipedia page of the team. Results are matched by title, so the order in which a source lists the teams does not matter |
| `team_a.vrs_name`, `vrs_global_rank` | The team in Valve's rankings whose points and rank the forecast uses: found by name or by a checked alias. Since 01.12.2026 the players decide when the name does not: on a tournament page where the line-up shares at most one player with the ranked team of that name, the team goes to the ranked team its players match (4 of 5, no other close), or gets no forecast. A renamed team is found by its players the same way |
| `forecast.p_team_a` | Probability that `team_a` wins the series |
| `confidence.index` | Reliability index 0–100. **Version 0:** data volume 50%, line-up stability 30%, rating data available 20%; capped at 90. Checked against outcomes in November 2026, it does not rank forecasts by how far they can be trusted, so the website and the Telegram channel stopped showing it on 20.11.2026; every line still carries it |
| `scope_tier` | Coverage tier for separate calibration: `global_top30`, `global_31_70`, `regional` |
| `map_played` | Optional, Bo3 only, since 1.1: `model` (`map_pool` with its frozen parameters), `p` — the probability that each map of the pool gets played (they add up to the expected number of maps, about 2.4), `p_popularity` — the reference published with it: the map's popularity alone. The pool comes from the data: maps of at least 3% of event Bo3 in 45 days and played in the last 14. Scored with the series' scored line against `outcome.maps`, only when the map list is complete (2:0 → 2 maps, 2:1 → 3) and not a forfeit; a played map outside the pool is not scored but counts against coverage. A new map model version does not re-forecast open matches |
| `lineup_source` | In `model`: where the model takes the five players from. In each team: `liquipedia_event` (the event line-up) or `last_known` |
| `outcome.winner` | `team_a`, `team_b` or `draw`, in the order given by `teams`; `null` if the match was not played |
| `outcome.maps` | Since 0.4: every played map with its round score, in the order given by `teams`, when the tournament page has them. A best-of-one listed with its round score keeps it as `score`; since 28.11.2026 a best-of-one is always scored by its rounds (13:10). Some best-of-one lines settled from a tournament page before that have `score` 1:0, with the round score in `outcome.maps`; the website shows them by the rounds |
| `outcome.not_played` | Since 0.4: `true` if the match was not played as listed (rule 7) |
| `correction_of`, `reason` | In a result: `settled_at` of the line it replaces and why (`result_before_forecast`), or `not_played`. In a forecast, `reason` says why a match was re-forecast: `new_model_version` or `lineup_change` |
| `duplicate_of` | In a result: the `match_id` this journal match duplicates; the real match is scored once |

## Format versions

The format was frozen as **v1.0** on 23.10.2026.

- **1.x adds only:** new optional fields, new forecast types (maps, players), new reasons for re-forecasts or corrections. How past lines are scored does not change, and the script below keeps working.
- **2.0** is any change to the scoring rules or to the meaning of an existing field. It is announced here in advance; older lines are scored by the rules of their version.
- Not part of v1.0: forecast types other than `series_winner`, and the formula of the reliability index (version 0, not validated, marked `index_version`, not used in the metrics).

| Version | Date | Change |
|---|---|---|
| 0.1 | 08.10.2026 | First schema: series-winner forecast, model with parameters |
| 0.2 | 09.10.2026 | Stable `match_id` when matches move; the public journal |
| 0.3 | 11.10.2026 | A result counts only after the first forecast; `correction_of`, `duplicate_of` |
| 0.4 | 23.10.2026 | Map scores `outcome.maps`; matches not played as listed (`not_played`) |
| **1.0** | **23.10.2026** | **0.4 frozen; changes follow the rules above** |
| 1.1 | 01.12.2026 | Optional `map_played` in Bo3 forecasts: which maps get played |

## Known errors

Published lines are never rewritten, so errors stay in the journal and in the track record. They are listed here.

| Date | Lines | What happened |
|---|---|---|
| 28.11.2026 | `c16a8a453838888b` (The One vs Eternal Fire) and `e243af70c34caa11` (1w Team vs Eternal Fire), PGL Singapore Stage 2, Round 1 | One real match (1w Team 1:0 Eternal Fire) was forecast twice. Liquipedia's match list linked 1w Team as "The One", a redirect to the 1w Team page, while the tournament page named it 1w Team; the two names were taken for two matches, and "The One" was matched to another team of that name in Valve's rankings, so `c16a8a453838888b` (17.9% for "The One") was computed for the wrong team. Both lines are scored as published. Fixed on 28.11.2026: team names now go through Liquipedia redirects |
| 04.11–29.11.2026 | `20261104T051851Z-e59f87989b849507`, `20261108T151725Z-f2394642845d3286`, `20261109T011919Z-f2394642845d3286` (Esport Academy Copenhagen vs EYEBALLERS, United21 Season 58); `20261120T162157Z-0db2cc7e8f0ec606` (RUSH Gaming vs MIRA, CCT South America Challengers 4); `20261127T021957Z-6c855ab460b6fd68` (New Legends vs EMPIRE, ESEA Season 59 Advanced North America) | The team was matched to Valve's rankings by name, and the ranked team of that name had other players: Esport Academy Copenhagen played with the five Valve ranks as EAC Extra (464 points) but got the points of EAC (955); MIRA and New Legends shared no player with the ranked teams of their names. The line-ups were right, the points and ranks were another team's. All lines are scored as published. Fixed on 01.12.2026: the players decide when the name does not (`team_a.vrs_name`) |
| 01.12–04.12.2026 | 22 matches of PGL Major Singapore, Stage 3, on the event page `PGL/2026/Singapore` at 00:00 UTC (stages Round 1, High, Mid, Low), e.g. `4604606c…` (MOUZ vs FUT Esports, 02.12) | Liquipedia lists the next Swiss round by day only until its schedule is set. The day was read as 00:00 UTC and the match was forecast as a match of its own; an hour later the same match came with its real time from the Stage 3 page and was forecast again under another `match_id`. The pairs and results are right; each match was shown and posted twice. The scored forecast is the real match's (the latest before its start), so the track record does not change. With the owner's yes of 04.12.2026 the doubles are closed with `duplicate_of` (rule 7), from 05.12. Fixed on 04.12.2026: a match listed by day only is not forecast until its time is known |

## Check it yourself

The commit history shows when every line was added:

```bash
git log --format="%cI %h %s" -- predictions/
```

Recompute the track record with plain Python 3.11+, no packages needed:

```python
import json, math, pathlib
from datetime import datetime

def load(folder):
    for path in sorted(pathlib.Path(folder).glob("*.jsonl")):
        for line in path.read_text(encoding="utf-8").splitlines():
            if line.strip():
                yield json.loads(line)

forecasts, first = {}, {}
for p in load("predictions"):
    m, created = p["match"]["match_id"], datetime.fromisoformat(p["created_at"])
    first[m] = min(first.get(m, created), created)
    if p["target"]["type"] == "series_winner":
        forecasts.setdefault(m, []).append(p)

# The result in force: the last line whose match started after the first forecast.
current = {}
for r in load("results"):
    m = r["match_id"]
    if m not in first or datetime.fromisoformat(r["start_time"]) > first[m]:
        current[m] = r
# A duplicate journal match is scored once, with the match it duplicates.
for m, r in current.items():
    if r.get("duplicate_of") in current:
        forecasts.setdefault(r["duplicate_of"], []).extend(forecasts.get(m, []))

scored = []
for m, r in current.items():
    o = r["outcome"]
    if r.get("duplicate_of") in current:
        continue
    if o["forfeit"] or o["winner"] not in ("team_a", "team_b"):
        continue  # forfeits and draws are not scored
    start = datetime.fromisoformat(r["start_time"])
    valid = sorted((p for p in forecasts.get(m, [])
                    if datetime.fromisoformat(p["created_at"]) < start),
                   key=lambda p: p["created_at"])
    if valid:
        p = valid[-1]  # the last forecast made before the match started
        won = p["match"]["team_a"]["title"].casefold() == r["teams"][o["winner"]].casefold()
        scored.append((p["forecast"]["p_team_a"], won))

n = len(scored)
if n:
    log_loss = -sum(math.log(q if won else 1 - q) for q, won in scored) / n
    brier = sum((q - won) ** 2 for q, won in scored) / n
    picked = sum((q > 0.5) == won for q, won in scored) / n
    print(f"{n} series · log loss {log_loss:.4f} · Brier {brier:.4f} · winners picked {picked:.1%}")
```

For reference, a coin flip scores a log loss of 0.6931 and a Brier score of 0.25.

## Current model

`team_blend_roster` 0.3.1 (since 08.12.2026; 0.3.0 from 01.11.2026, 0.2.2 from 30.10.2026, 0.2.1 from 26.10.2026, 0.2.0 from 18.10.2026, 0.1.0 before) combines two signals:

- **Roster-aware Elo.** Ratings belong to players, not to team names. A team's strength is the average rating of its five players, a newcomer starts at the level of their new teammates, and a player keeps their rating after a transfer. Line-up changes are the norm: in 79% of series at least one team had changed players in the previous 30 days. The five players are the ones the team lists for the event on Liquipedia where it is listed (new in 0.2.0), otherwise its last known line-up. Since 0.2.1 the model also reads what Liquipedia says beyond the list: players marked as substitutes or as having left are not counted, and a stand-in recorded in a note on the team ("X stands in for Y") replaces the missing player from the note's date on. A stand-in recorded nowhere is still missed.
- **Valve Regional Standings points,** calibrated: Valve's own formula is overconfident and loses to a coin flip on log loss until its logit is scaled down.

Parameters were tuned on series up to 30.06.2025 and frozen; they change only with a new model version (0.2.0 and 0.2.1 keep those of 0.1.0; 0.2.2 adds a confidence scale; 0.3.0 learns from round scores; 0.3.1 keeps them and learns from more newer results, see below).

**Backtest of 0.1.0** (method of the first research note): out-of-sample check on Valve's series history, 01.07.2025–30.06.2026, 8,426 series where both teams have VRS points, against simple baselines:

| Model | Log loss | Brier | Calibration error (ECE) | Winners picked |
|---|---|---|---|---|
| Coin flip | 0.6931 | 0.2500 | — | 50.0% |
| Valve VRS formula, as published | 0.6990 | 0.2434 | 0.103 | 61.1% |
| Elo by team name | 0.6285 | 0.2194 | 0.022 | 64.2% |
| **team_blend_roster 0.1.0** | **0.6090** | **0.2105** | **0.017** | **67.0%** |

Matches between two top-30 teams are much harder: about **62%** of winners picked there. Expect numbers in that range for the most visible matches.

**0.1.0 and 0.2.0 compared.** The backtest above gives the model the line-up of each team's previous series, which is almost always fresh. Live, line-ups come from Valve's data with each VRS snapshot, every few weeks, so they are often out of date. The two versions differ only in where the five players come from, so they are compared on the same 15,808 series of the same window (log loss, lower is better):

| Line-up the model knows | 0.1.0 | 0.2.0 |
|---|---|---|
| From the team's previous series (as in the backtest above) | 0.6051 | 0.6048 |
| As known live: at the latest VRS snapshot | 0.6154 | **0.6125** |
| The same, for the 5,670 series with an event line-up on Liquipedia | 0.6130 | **0.6048** |

With a fresh line-up the versions are equal. 0.2.0 wins where the live line-up is out of date: −0.0029 [−0.0042; −0.0016] over all series and −0.0082 [−0.0117; −0.0047] where an event line-up is listed (95% bootstrap intervals). The public track record in this repository is the real test.

**0.2.1** keeps the parameters of 0.2.0 and adds the stand-in rules. On the same 15,808 series they change the line-up in 12, which then matches the players who actually played in 11 of 12 (1 of 12 before). Log loss over all series is unchanged (+0.0000 [−0.0001; +0.0001]): such matches are rare, but each one is a visible mistake, like TYLOO playing with their coach at PGL Masters Bucharest on 26.10.2026.

**0.2.2** multiplies every forecast's logit by 0.9 (`logit_scale`), so 70% becomes about 68% and 80% about 78%. In the backtest the model was about one point over-confident in every tier of teams; the scale was fitted on the year before the validation window and improves its log loss by 0.0014 [−0.0021; −0.0007]. A separate scale per tier did worse.

**0.3.0** lets the ratings learn from round scores. Where Liquipedia's tournament pages give the score of every map, a series counts by the share of rounds each side won (a 13-2, 13-3 win says more than 13-11, 11-13, 16-14), compared with what was expected from the ratings: crushing a much weaker team adds little, crushing an equal one adds a lot. The ratings react faster (K 256 instead of 64), and the blended forecast is compressed at the extremes and scaled, with a separate scale for best-of-one matches. Parameters were chosen on the year before the validation window, with the journal's mix of tiers (top 30, 31–70, regional), and frozen. Against 0.2.2 (log loss, the journal's mix of tiers, 95% bootstrap intervals):

| Check | Difference |
|---|---|
| Validation window 01.07.2025–30.06.2026 | −0.0127 [−0.0175; −0.0082] |
| One check on untouched data, 01.07–04.10.2026, criteria fixed beforehand | −0.0083 [−0.0205; +0.0027] |
| This journal's 189 scored series before the switch, rebuilt | +0.0032 [−0.0120; +0.0175] |

The gain on untouched data is smaller than in the backtest, and the journal has not shown it yet: expect a modest improvement, mostly in matches of top-70 teams.

**0.3.1** keeps every parameter of 0.3.0 and changes what the ratings learn from between Valve's monthly updates. Valve publishes its series once a month; until the next update the ratings catch up only on the newer results this project collects. Until 08.12.2026 those were the results of Liquipedia's match list, about a fifth of the series played: 231 from 01.11 to 04.12.2026. Since 0.3.1 the ratings also learn from the finished series of the tournament pages, which are read for the map scores anyway: only series with a known start time, after Valve's last series, not already on the match list. Nothing was refitted. Log loss, the journal's mix of tiers, 95% bootstrap intervals:

| Check | Difference |
|---|---|
| Backtest replaying Valve's monthly updates: three quarters of the newer series learnt against a fifth, 01–06.2026 | −0.0300 [−0.0377; −0.0227] |
| The same, 07–10.2026 | −0.0144 [−0.0220; −0.0063] |
| This journal's 341 scored series forecast after 01.11.2026, rebuilt with and without the tournament pages | −0.0221 [−0.0346; −0.0111] |
| The same, against the forecasts 0.3.0 published | −0.0059 [−0.0182; +0.0058] |

The gain should show mostly between teams ranked 31–70 and in regional matches: the results of top teams were already on the match list. The backtests above learnt from every newer series, so live forecasts were weaker than they suggested; this closes most of that gap.

## Sources and attribution

- **[Liquipedia](https://liquipedia.net/counterstrike/)** — schedule, teams, results and the line-ups teams list for events, licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Data is read through the public MediaWiki API within its rate limits.
- **[Valve Regional Standings](https://github.com/ValveSoftware/counter-strike_regional_standings)** — rankings, points and series history with line-ups. Event data in it is provided to Valve by HLTV.org.

- **[FACEIT](https://www.faceit.com)** — players' recent FACEIT form, shown on the website as context only: it is not in the journal and not in the forecasts.

Every record names its sources in `attribution`. Raw source data is not republished here.

## License

The journal (everything in `predictions/`, `results/`, `reports/` and `telegram/`) is licensed under [Creative Commons Attribution-ShareAlike 4.0](LICENSE). You may share and adapt it, including commercially, if you credit **I.C.S.Y. (github.com/hoxitoo/I.C.S.Y-predictions)** and the sources above and release adaptations under the same license.
