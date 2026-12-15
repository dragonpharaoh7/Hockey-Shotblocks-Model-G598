# NCAA Men's Ice Hockey Play-by-Play: Data Access for a Shot-Block Model

Groundwork for a model of shot blocking in NCAA Division I men's ice hockey. This notebook builds a small Python client for the NCAA stats API and walks from the sport list down to a single game's play-by-play feed, which is the raw material a shot-block model needs.

## Report and presentation

- [Expected Goals Saved: report (PDF)](docs/Expected_Goals_Saved_Report.pdf)
- [Expected Goals Saved: slide deck (PDF)](docs/Expected_Goals_Saved_Deck.pdf)

## What the notebook does

1. Opens an authenticated session against the NCAA stats API (`stats.ncaa.org/api/v1`).
2. Pages through every sport and finds men's ice hockey (sport code `MIH`).
3. Pulls the seasons for MIH, then the contests in a season.
4. Pulls the play-by-play for one contest and tabulates every `play_action_type` and sub-type. One sample game has 13 action types, including `shot`, `block`, `save`, `goal`, `faceoff` and `penalty`.
5. Ends with a generic endpoint explorer for any path in the API's Swagger docs.

## Running it

```bash
pip install requests pandas
cp .env.example .env   # then put your own key in .env
export NCAA_API_KEY=your_key_here
jupyter notebook ncaa_stats.ipynb
```

The notebook reads the key from the `NCAA_API_KEY` environment variable. No key is stored in this repository.

## Next steps

- Pull play-by-play for a full season and build a shot-level table (shooter, blocker, game state, score, period).
- Estimate block rates by player and team, adjusted for shot volume and game state.

## Tools

Python, pandas, requests, Jupyter, REST APIs
