# Data Dictionary

**File:** `ASA All PGA Raw Data - Tourn Level.csv`
**Source:** Advanced Sports Analytics (ASA), PGA Tour raw data
**Grain:** One row per **player per tournament**
**Size:** 36,864 rows × 37 columns
**Coverage:** Seasons 2015–2022 (tournament end dates 2014-10-12 to 2022-06-05), 333 tournaments, 499 players

---

## Identifiers

| Column | Type | Description | Notes |
|---|---|---|---|
| `player id` | int | Unique player identifier | Use this as the player key, not a name column |
| `player` | string | Player's full name (e.g., `Abraham Ancer`) | 499 unique; 1:1 with `player id` |
| `Player_initial_last` | string | First initial + last name (e.g., `A. Ancer`) | **Not unique**: `C. Thompson` and `T. Lee` each map to 2 players |
| `tournament id` | int | Unique tournament-event identifier | 333 unique events |

## Tournament information

| Column | Type | Description | Notes |
|---|---|---|---|
| `tournament name` | string | Event name (e.g., `PGA Championship`) | 80 unique names; recurring events share a name across seasons |
| `course` | string | Host course and location (`Course - City, ST`) | 92 unique |
| `date` | string (YYYY-MM-DD) | Tournament end date | Stored as text; convert with `pd.to_datetime` |
| `season` | int | PGA Tour season (2015–2022) | The season starts in the fall of the prior calendar year, so a 2015 event can have a 2014 date |
| `purse` | float | Total tournament purse, **in millions of USD** | Range 3.0–20.0. This is the event purse, not player earnings |
| `no_cut` | int (0/1) | 1 = event has no cut (e.g., limited-field events) | 6.5% of rows |

## Scoring and results

| Column | Type | Description | Notes |
|---|---|---|---|
| `n_rounds` | int | Number of rounds the player completed (1–4) | 2 usually means a missed cut |
| `hole_par` | int | Total par across all rounds played | ≈ par-per-round × `n_rounds` (70–72 per round) |
| `strokes` | int | Total strokes across all rounds played | Score to par = `strokes - hole_par` |
| `made_cut` | int (0/1) | 1 = player made the cut | Equals 1 for all finishers in no-cut events |
| `pos` | float | Numeric finishing position (1 = winner) | **NaN** for players who missed the cut or didn't finish (15,547 rows). **999** is a sentinel for withdrawals (7 rows); filter it out |
| `Finish` | string | Finishing position as displayed | `1`, `T17` (tied), `CUT`, `WD`/`W/D` (withdrew), `MDF` (made cut, did not finish), `DQ` (disqualified). Missing for 7,683 rows |

## Strokes Gained (SG)

These are **average strokes gained per round** compared to the field. Positive = better than the field. All SG columns are missing for about 7,684 rows (21%), mostly at events without ShotLink tracking. Missing values are most common in early seasons.

| Column | Type | Description |
|---|---|---|
| `sg_ott` | float | Strokes Gained: Off-the-Tee |
| `sg_app` | float | Strokes Gained: Approach the Green |
| `sg_arg` | float | Strokes Gained: Around the Green |
| `sg_putt` | float | Strokes Gained: Putting |
| `sg_t2g` | float | Strokes Gained: Tee-to-Green (= `sg_ott + sg_app + sg_arg`) |
| `sg_total` | float | Strokes Gained: Total (= `sg_t2g + sg_putt`) |

Both identities hold within rounding for more than 98% of rows.

## Daily Fantasy Sports (DFS) points

These are fantasy points the player scored on three DFS platforms: **DK** = DraftKings, **FD** = FanDuel, **SD** = SuperDraft. Each platform has four columns, and the components add up exactly: `total = hole + streak + finish`.

| Column pattern | Type | Description |
|---|---|---|
| `hole_DKP`, `hole_FDP`, `hole_SDP` | float/int | Points from hole-by-hole scoring (birdies, eagles, bogeys, etc.) |
| `streak_DKP`, `streak_FDP`, `streak_SDP` | float/int | Bonus points for streaks (e.g., 3+ birdies in a row, bogey-free rounds) |
| `finish_DKP`, `finish_FDP`, `finish_SDP` | int | Bonus points based on finishing position |
| `total_DKP`, `total_FDP`, `total_SDP` | float/int | Total fantasy points for the tournament |

## Junk columns

| Column | Description |
|---|---|
| `Unnamed: 2`, `Unnamed: 3`, `Unnamed: 4` | Empty export columns (100% null). Drop them |

---

## Data quality notes

- **Duplicate player-tournament rows:** 42 rows (21 pairs) share the same `tournament id` + `player id` but have different `Finish` values. Examples: Si Woo Kim at The CJ Cup in 2021 and 2022, and Zach Johnson at the 2018 PGA Championship. Deduplicate before aggregating.
- **No earnings column:** the dataset has no prize money a player won. `purse` is the event total. Research Question 4 (earnings) needs either an external earnings source or a proxy such as `pos` or `purse`.
- **No birdie, par or bogey counts:** Research Question 5 needs these, but the dataset doesn't have them directly. `hole_*` DFS points are the closest proxy.
- **No driving distance or accuracy:** Research Question 3a needs these, but the dataset doesn't have them. `sg_ott` is the closest available measure.

## Suggested cleaning

```python
df = pd.read_csv("ASA All PGA Raw Data - Tourn Level.csv")
df = df.drop(columns=["Unnamed: 2", "Unnamed: 3", "Unnamed: 4"])
df["date"] = pd.to_datetime(df["date"])
df["pos"] = df["pos"].replace(999, np.nan)
df["score_to_par"] = df["strokes"] - df["hole_par"]
df["Finish"] = df["Finish"].replace({"W/D": "WD"})
df = df.drop_duplicates(subset=["tournament id", "player id"])
```
