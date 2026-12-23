# ARAM Analysis

A study of ARAM, a League of Legends game mode, using match data I collected from the Riot Games API. It covers 91,962 matches and 919,620 player records.

![Win rate by number of deaths](docs/win_rate_vs_deaths.png)

Players who died three times won about 83% of their games. From ten deaths on, the win rate drops below 50%. The bars at the far right rest on very few games.

## What it does

1. **Collects:** starts from one player, reads their recent matches, then moves on to everyone they played with. It waits when the API's rate limit is reached and skips matches already saved (`main.py`, `apiCalls.py`).
2. **Stores:** writes players, matches and each player's match stats to three PostgreSQL tables (`insert.py`).
3. **Analyzes:** explores the data in two notebooks.

| Notebook | Covers |
| --- | --- |
| `myAramAnalyticsExpanded.ipynb` | Distributions, win rates, PCA, t-SNE, three clustering methods, a network of who plays with whom, and my games compared with everyone's |
| `patchAnalysis.ipynb` | Champion win rates by game version |

## Some findings

- The two sides are not even: team 100 won 52.3% of matches.
- Four principal components explain at least 70% of the variance in the clustering features.
- My solo games differ from the general population on every stat tested (Mann-Whitney U, p < 0.05), although the distributions look similar. With this much data, even small differences test as significant.

## Run it

Needs Python 3, PostgreSQL and a [Riot API key](https://developer.riotgames.com/).

1. `pip install -r requirements.txt`
2. Copy `config.example.py` to `config.py` and fill it in.
3. Put your API key in `api_key.txt`. Git ignores both files.
4. Create the `player`, `matches` and `playerMatches` tables. Their columns are listed in the `INSERT` statements in `insert.py`.
5. Run `python main.py`, then open the notebooks.

The code dates from 2023 and early 2024, so some Riot endpoints may have changed since. Outputs that showed player names or IDs have been removed from the notebooks.

This project isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties.
