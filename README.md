# Game Insight

[![CI](https://github.com/gkhnelbstn/end-to-end-video-game-ml/actions/workflows/ci.yml/badge.svg)](https://github.com/gkhnelbstn/end-to-end-video-game-ml/actions/workflows/ci.yml)

<p>
<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/hero-tall-dark.svg"><source media="(max-width: 600px)" srcset="docs/img/hero-tall-light.svg"><source media="(prefers-color-scheme: dark)" srcset="docs/img/hero-wide-dark.svg"><img src="docs/img/hero-wide-light.svg" width="100%" alt="The Metacritic scores of about 5,100 games by release date. The games scored 90 and above or below 50, which the model finds hardest, are marked."></picture>
</p>

A video game database that estimates a game's Metacritic score before the reviews are in. New games arrive from Steam every week, the model retrains itself, and a dashboard shows both the real scores and the estimates.

## An estimate is a range

Before release, there is not much to go on: the title, genres, platforms, tags and date. On games it had never seen, the model is off by about 7 points on average, 18% better than always guessing the mean. So the dashboard never shows a bare number. It shows a range, and says in words what kind of reception to expect.

It pulls towards the middle. Games scored 90 or above are off by about 11 points, and the few below 50 by 26. [What I tried to fix that](docs/details.md#machine-learning) is written down, including the ideas that did not work.

A new model goes live only if it beats the current one on the same held-out games.

## How it works

```mermaid
flowchart LR
    S["Steam + SteamSpy"] --> W["Celery worker"]
    C["Bundled game data"] --> DB
    W --> DB[("PostgreSQL")]
    DB -->|"trains every week"| M["MLflow<br/>model registry"]
    M -->|"best model"| A["FastAPI"]
    DB --> A
    A --> R["React dashboard"]
```

## Run it

You need Docker. The clone is large, about 500 MB of game data.

```bash
git clone https://github.com/gkhnelbstn/end-to-end-video-game-ml.git
cd end-to-end-video-game-ml
docker compose up --build
```

The first start loads about 16,500 games and trains the first model, which takes a few minutes. Then open:

- <http://localhost:8080>, the dashboard
- <http://localhost:8000/docs>, the API
- <http://localhost:5000>, every training run in MLflow

The default passwords are for local use only. Change them before you put this anywhere else.

## Read more

- [How everything fits together](docs/architecture.md), with a diagram for each part
- [Services, API, accounts and common tasks](docs/details.md)
- [The analysis behind the model](notebooks/metacritic-analysis.ipynb)
- [Development and tests](docs/details.md#development) and the [changelog](CHANGELOG.md)

Game data comes from [RAWG](https://rawg.io), [Steam](https://store.steampowered.com), [SteamSpy](https://steamspy.com) and optionally [IGDB](https://www.igdb.com), whose client has not been run against the live API yet. Check their terms before you redistribute it. Code: MIT.
