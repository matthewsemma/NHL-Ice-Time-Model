# Predicting NHL Ice Time Before Puck Drop

Emma Matthews · DATA 497, Willamette University · Fall 2026

A linear regression that predicts each NHL skater's ice time per game before the season starts, using only public data. It's the first piece of a larger project: predicting each player's expected goals (xG) for a single game before puck drop. A player's pregame xG will be his predicted minutes times his expected goals per minute, so the minutes come first.

## Results

Each version was tested by training on past seasons and predicting the next one (2020-21 through 2025-26). The typical miss is root mean squared error in minutes per game.

| Model | Inputs added | Typical miss | Better than baseline |
|---|---|---|---|
| Baseline | Last season's minutes per game | 1.78 | |
| Version 1 | Last 3 seasons, position | 1.73 | 2.5% |
| Version 2 | Game score, power play and penalty kill minutes | 1.69 | 4.7% |
| Version 3 | Team change, age group | 1.64 | 7.6% |

During the 2026-27 season, the model was also tested against players' averages so far, on individual games across the league, and on 14 Tampa Bay Lightning games predicted before puck drop. The main finding: once a player has a handful of games, his current season average predicts his next games better than the model, and the best fixed blend gives the model about 20% of the weight.

## Files

- `toi_model_v3.Rmd`: data prep, the rolling test of all versions, the final v3 model, and game-day predictions for Tampa Bay

## Data

The `data/` folder holds the MoneyPuck files used in the model, downloaded from [MoneyPuck](https://moneypuck.com/data.htm):

```
data/
  allPlayersLookup.csv      player bios (birth dates)
  skaters/                  one skater summary file per season, 2015-16 through 2026-27
```

The 2026-27 file is the November 29, 2026 snapshot. 

## How to run

1. Open `toi_model_v3.Rmd` and knit it, or run the chunks in order.
2. For a game, edit `dressed` to that night's 18 skaters and run the last chunk. To predict another team, change `"TBL"` to its abbreviation. Predictions are scaled so the lineup adds up to 300 regulation minutes.

## Notes and limitations

- **Who gets predicted:** a player needs at least 20 games last season. If one or both of the two seasons before that are missing, the most recent season fills in.
- **Players the model can't cover:** on game day they get their season average so far. A player with no games yet, like a rookie in his first game, has to be added by hand with the league average for players without a full season (12.4 minutes for forwards, 14.8 for defensemen).
- **Traded players:** a player traded mid-season is assigned to his last team, so his season average mixes two roles. This also means `new_team` is based on his team at the end of the target season, not the start.
- **Game day testing:** it covers only one team (Tampa Bay) so far.
- **Game-day blend:** the 0.5/0.5 blend is the equal blend used for the Tampa games in the paper. Testing across the league suggests about 0.2 on the model once players have a few games.

## Sources

- MoneyPuck. (2026). Skater season summaries and player bios [Data sets]. https://moneypuck.com/data.htm
- National Hockey League. (2026). Time on ice reports, 2026-27 regular season [Data set]. https://www.nhl.com
- Shmakov, N. (2025). Developing an analytical tool to support the transfer decision-making process in ice hockey. *SN Computer Science, 6*(2), Article 152. https://doi.org/10.1007/s42979-025-03675-1
