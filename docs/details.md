# Game Insight: the details

The short version is in the [README](../README.md).

[![CI](https://github.com/gkhnelbstn/end-to-end-video-game-ml/actions/workflows/ci.yml/badge.svg)](https://github.com/gkhnelbstn/end-to-end-video-game-ml/actions/workflows/ci.yml)

A small end-to-end data and ML platform for video games. Celery tasks collect games from
**Steam + SteamSpy** (and optionally **IGDB**) into PostgreSQL, a model predicts a game's
**Metacritic score** from its metadata, **MLflow** tracks every training run and serves the
promoted model through the registry, a FastAPI service exposes data and predictions, and
a React dashboard browses both, with sign-in through Rauthy. The whole stack starts with
one command.

**How it all fits together:** [docs/architecture.md](architecture.md) walks through
every flow with diagrams: the services, startup order, ingestion, merging sources,
training, serving estimates, sign-in, the database and CI. Release notes are in
[CHANGELOG.md](../CHANGELOG.md).

> **Data sources.** The original source, the RAWG API, was unreachable when this was
> written (HTTP 522 from `api.rawg.io` on 2026-11-10). The bundled CSVs in `data/raw` are
> a RAWG snapshot and seed the database; live ingestion now uses Steam + SteamSpy, which
> need no API key. An IGDB client is included and unit-tested against mocked responses,
> but it has **not been run against the live IGDB API yet**.

## Quickstart

Requires Docker with Compose v2.

```bash
git clone https://github.com/gkhnelbstn/end-to-end-video-game-ml.git
cd end-to-end-video-game-ml
docker compose up --build
```

No configuration is needed for a first run. On an empty database the stack loads a
bundled sample of about 16,500 games (`data/raw/games.csv`), which takes a few minutes.
Then the one-shot `train` service trains the first Metacritic model, logs it to MLflow and
promotes it to `champion`; from then on the API serves predictions.

| What | URL |
| --- | --- |
| Dashboard (React) | http://localhost:8080 |
| API docs (Swagger UI) | http://localhost:8000/docs |
| Admin panel (SQLAdmin), `admin` / `adminpass` | http://localhost:8000/admin |
| Sign-in admin (Rauthy), `admin@localhost` / `DevOnlyAdminPassword1!` | http://localhost:8080/auth/v1/admin |
| Mail catcher (registration e-mails) | http://localhost:8025 |
| Scheduled-task manager | http://localhost:8000/task-management |
| Flower (Celery monitoring) | http://localhost:5555 |
| MLflow (runs, model registry) | http://localhost:5000 |

To change ports, credentials or secrets, copy `.env.example` to `.env` and edit it.
The defaults are for local development only: change `SECRET_KEY`, `ADMIN_PASSWORD`, the
`RAUTHY_*` secrets and the database password before exposing the stack anywhere.

The repository is large to clone (about 500 MB of CSV exports under `data/raw`).

### Data sources and keys

| Source | Key needed | What it adds | Scheduled by default |
| --- | --- | --- | --- |
| Bundled CSVs (RAWG snapshot) | no | ~16,500 games seeded on first start (~139,000 in all CSVs) | one-shot `seed` |
| Steam store + SteamSpy | no | name, release date, genres, platforms (PC/macOS/Linux), Metacritic score, image, Steam categories; SteamSpy adds community tags | Mondays: newest releases and top sellers (100 each) |
| IGDB | yes (Twitch app) | every platform, IGDB critic average (`critic_rating`), cover, trailer | 1st of the month, only when credentials are set |
| RAWG API | yes | legacy client, kept working in code | only when `RAWG_API_KEY` is set |

Steam allows roughly 200 app-detail requests per 5 minutes, so the client pauses 1.5 s
between calls (`STEAM_REQUEST_INTERVAL`); in testing, 20 games took about 3 minutes.
SteamSpy is often overloaded; when it fails, the game is saved without SteamSpy tags.

**IGDB credentials.** Register an application in the
[Twitch developer console](https://dev.twitch.tv/console/apps) (see the
[IGDB guide](https://api-docs.igdb.com/#account-creation)), then put the client id and
secret in `.env` (git-ignored; never commit real credentials) and restart:

```bash
cp .env.example .env
# set IGDB_CLIENT_ID=... and IGDB_CLIENT_SECRET=... in .env
docker compose up -d
```

IGDB's `aggregated_rating` is an average of critic reviews, not a Metacritic score, so it
is stored in its own `critic_rating` column and is not used as a training label.

**One game, several sources.** Each source's id is stored (`steam_appid`, `igdb_id`; RAWG
ids are the row ids). An incoming game is matched by its source id, then by slug or exact
name with the same release year. A match from the same source is refreshed; a match from
another source only fills empty fields and adds genres, platforms and tags, so one source
never overwrites another. Games and look-up rows created by Steam or IGDB get ids from
100,000,000 up so they cannot collide with RAWG ids.

## Architecture

```mermaid
flowchart LR
    STEAM[Steam + SteamSpy] -->|httpx| W[Celery worker]
    IGDB[IGDB, optional] -->|httpx| W
    CSV[(data/raw/*.csv)] -->|seed script| DB
    B[FastAPI backend<br/>+ APScheduler] -->|enqueue tasks| R[(Redis)]
    R --> W
    W -->|SQLAlchemy| DB[(PostgreSQL)]
    W -->|train: runs, metrics,<br/>model versions| M[MLflow server]
    B -->|load champion model| M
    M -->|backend store| DB
    B -->|SQLAlchemy| DB
    F[React dashboard<br/>nginx] -->|/api proxy| B
    F -->|/auth proxy| A[Rauthy<br/>sign-in]
    B -->|signing keys| A
    FL[Flower] --> R
```

The [architecture walk-through](architecture.md) has a diagram for each part.

| Compose service | Role |
| --- | --- |
| `db` | PostgreSQL 17. Data persists in the `postgres_data` volume. |
| `redis` | Celery broker and result backend. |
| `migrate` | One-shot: runs `alembic upgrade head`, then exits. |
| `seed` | One-shot: loads `data/raw/games.csv` if the `games` table is empty. |
| `mlflow` | MLflow tracking server and model registry. Metadata in an `mlflow` database on the same Postgres server, artifacts in the `mlflow_artifacts` volume, served over HTTP. |
| `train` | One-shot: trains the Metacritic model after `seed` and registers it (see [Machine learning](#machine-learning)). |
| `backend` | FastAPI app: REST API, predictions, SQLAdmin panel, and an in-process APScheduler that enqueues the periodic Celery tasks. |
| `worker` | Celery worker: ingestion (Steam, IGDB, RAWG) and scheduled retraining. |
| `flower` | Celery monitoring UI. |
| `rauthy` | [Rauthy](https://github.com/sebadob/rauthy), the OpenID Connect provider for dashboard accounts: sign-in, registration, password reset, passkeys. Its embedded database lives in the `rauthy_data` volume. |
| `rauthy-bootstrap` | One-shot: fills the dashboard's port into Rauthy's client definition (`deploy/rauthy/clients.json`). |
| `mailcrab` | Catches the e-mails Rauthy sends (registration, password reset); nothing leaves the machine. |
| `frontend` | React dashboard (`frontend/`), served by nginx, which also proxies `/api` to the backend and `/auth` to Rauthy. |
| `backfill` | Opt-in (`--profile backfill`): queues ingestion for a range of years. |

`backend`, `worker`, `flower`, `migrate`, `seed` and `train` share one image
(`Dockerfile`, target `app`); MLflow has its own target (`mlflow`). Both are multi-stage
builds that install the locked dependencies with uv and run as a non-root user. The
dashboard is built with Node and served by unprivileged nginx (`frontend/Dockerfile`).

### Data flow

- **Scheduled jobs** (backend's APScheduler, defaults in `src/backend/task_scheduler.py`):
  Steam newest releases and top sellers every Monday, model retraining every Monday
  afterwards, IGDB last month's releases on the 1st (only with credentials), RAWG jobs
  only with a RAWG key. Schedules live in memory: changes made through the task manager
  are lost when the backend restarts, and the defaults are recreated.
- **Manual runs.** Any task can be run, paused or edited from `/task-management` or the
  `/api/tasks/...` endpoints, for example
  `POST /api/tasks/run/src.worker.tasks.fetch_steam_games_task` with
  `{"list_name": "new", "limit": 50}` (lists: `topsellers`, `new`, `top_rated`).
- **Bulk loads.** `seed` imports the RAWG CSV snapshot; `backfill` queues one RAWG fetch
  per month for a range of years (needs a working RAWG API).

### Database

Defined in `src/backend/models.py`, migrated with Alembic (`src/backend/alembic`):

- `games` with many-to-many links to `genres`, `platforms`, `stores` and `tags`; RAWG
  rows keep RAWG's ids, `steam_appid` and `igdb_id` link rows to the other sources
- `users` and their `user_favorite_games`; the accounts themselves live in Rauthy, and a
  `users` row is keyed by the account's id (`sub`)
- `admin_users` for the admin panel

A test (`tests/test_migrations.py`) fails CI if the migrations and the models drift apart.

### API overview

| Endpoint | Purpose |
| --- | --- |
| `GET /api/games` | List games. Query: `search`, `genre`, `platform` (slugs), `rating` (minimum), `scored` (`true`: only games with a Metacritic score, `false`: only games without), `released_from` / `released_to` (inclusive dates), `sort_by` (`name`, `released`, `rating`, `ratings_count`, `metacritic`), `sort_order`, `skip`, `limit` (1 to 100). Unscored games that have genres, platforms and tags carry `expected`: the champion model's estimate as `{score, low, high, reception}`, computed in one model call per page. |
| `GET /api/games/{id}` | One game with genres, platforms, stores and tags. |
| `GET /api/genres`, `GET /api/platforms` | Filter options. |
| `GET /api/stats/...` | `summary`, `games-per-year`, `metacritic-distribution`, `avg-rating-by-genre` (unrated games excluded), `rating-distribution`, `top-genres`, `top-platforms`, `top-stores`, `esrb-ratings`. |
| `GET /api/games/{id}/predicted-metacritic` | The champion model's prediction for a stored game, next to its actual score, with the same `expected` range. |
| `POST /api/predictions/metacritic` | Prediction for a hypothetical game; every field is optional: `{"name": "Starfall III", "release_year": 2025, "release_month": 11, "esrb_rating": "Mature", "genres": ["RPG"], "platforms": ["PC"], "stores": ["Steam"], "tags": ["Singleplayer"]}`. |
| `GET /api/ml/model`, `POST /api/ml/reload` | Which model version is served and its metrics; re-check the `champion` alias now. |
| `GET /api/me` | The signed-in user. Needs `Authorization: Bearer <access token from Rauthy>`. |
| `GET /api/me/favorites`, `PUT`/`DELETE /api/me/favorites/{game_id}` | List, add and remove the signed-in user's favourite games. |
| `/api/tasks/...` | Inspect workers, run Celery tasks, manage scheduled tasks. |

Full, interactive reference: http://localhost:8000/docs.

### Accounts and sign-in

Dashboard accounts are handled by Rauthy, a small OpenID Connect provider, so the app
keeps no passwords. The dashboard signs in with the authorization code flow and PKCE
(`oidc-client-ts`). *Create account* opens Rauthy's registration page, which e-mails a
link to set a password (open it in the mail catcher at http://localhost:8025). Your name
in the header links to Rauthy's account page for password changes and passkeys.

The backend checks each access token's signature against Rauthy's published keys, plus
its issuer, audience (`game-insight`) and expiry, and creates the `users` row on the
account's first request. A user from before Rauthy is linked to the account with the same
verified e-mail, so their favourites carry over.

The browser reaches Rauthy through the dashboard's nginx under `/auth/`, so the issuer is
`http://localhost:<FRONTEND_PORT>/auth/v1/`. Rauthy reads `deploy/rauthy/clients.json` and
the admin account only when its database is empty: after changing `FRONTEND_PORT`, remove
the `rauthy_data` volume so the redirect addresses are written again. With `npm run dev`,
set `VITE_OIDC_AUTHORITY=http://localhost:8080/auth/v1/` to sign in against the compose
stack.

**Limitations to know about.** Rauthy runs over plain HTTP with insecure cookies, which
only suits localhost. The `/api/tasks/...` endpoints are unauthenticated. This is fine on
a laptop and not suitable for a public deployment as is.

## Machine learning

**Task.** Predict a game's Metacritic score (0 to 100) from what is known before reviews
come in: the title, release year and month, ESRB rating, genres, platforms, stores and
tags. Labels are the games in the database that have a Metacritic score (5,116 of the
16,520 games in `games.csv`; loading every CSV and the Steam ingestion add more).
User ratings, ratings counts and playtime are deliberately not used: they are only known
after release, and Steam and IGDB rows do not have them.

**Pipeline** (`src/ml`):

- `features.py`: one-hot genres, platforms, stores and tags with their counts; the release
  year (with a missing-year flag) and quarter; the ESRB rating (only the RAWG data has
  one, so Steam and IGDB rows get "unknown"); and signals from the title: a sequel number
  ("Halo 3", "Final Fantasy VII", "Diablo II: ..."), a subtitle, re-release words
  (Remastered, HD, Collection, Definitive, ...) and its words, which pick up franchises.
  Indicators present in fewer than ~0.5% of games are dropped.
- `train.py`: holds out ~20% of games as a test set chosen by a hash of the game id (a
  game never moves between train and test as data grows, so model versions are compared
  fairly), compares a mean-score baseline, Ridge regression and histogram gradient
  boosting by 5-fold cross-validated MAE, refits the best on the training part and scores
  it on the test set. Gradient boosting uses settings found by a randomised search
  (`HGB_PARAMS`); `python -m src.ml.train --tune 30` runs the search again (on the
  training part only) and logs it as its own nested run.
- `serving.py`: the API loads `models:/metacritic-predictor@champion` lazily and re-checks
  the alias every 60 seconds (`MODEL_REFRESH_SECONDS`), so a newly promoted version is
  served without a restart. Without a model, prediction endpoints answer 503, and game
  lists simply come without estimates.
- In the product, an estimate is never shown as a bare number. It is a range (the
  estimate give or take the champion's test MAE) with Metacritic's wording for the band it
  falls in (acclaim 90+, favourable 75+, mixed 50+, unfavourable below), drawn as a
  hatched range on the same 0-100 strip where real scores are a solid mark. Lists only
  show one when a game has genres, platforms and tags; most unscored games have none of
  these, and their estimate would just be the average score.
- Older model versions keep working after the inputs grew: MLflow passes a model only the
  columns in its signature, so a champion trained on fewer inputs is still served and is
  still compared fairly against a new candidate.

**What MLflow records for every training run** (experiment `metacritic-prediction`):
one parent run with dataset size per source, the logged training dataset, the best
model's CV and test metrics (MAE, RMSE, R², and per reception band: the MAE for games
truly in each band and the balanced accuracy of landing in the right band), the
baseline's test MAE, permutation
importance per input, the 25 largest test errors (`largest_test_errors.csv`), and one
nested run per candidate. The best model is logged with its signature and an input
example and registered as a new version of `metacritic-predictor`. The `champion` alias
moves to it only if it beats both the baseline and the current champion on the same test
set; otherwise it stays registered with the tag `promoted=false`.

**Results** on the seeded sample (`data/raw/games.csv`; 4,099 training and 1,017 test
games), from `notebooks/metacritic-analysis.ipynb`:

| Model | CV MAE | Test MAE | Test R² |
| --- | --- | --- | --- |
| Mean baseline | 8.62 | 8.28 | 0.00 |
| Ridge | 7.72 | 7.62 | 0.15 |
| Histogram gradient boosting (selected) | 7.06 | 6.81 | 0.28 |

The model is 18% better than always guessing the mean, but metadata explains only a small
part of the score: it is off by about 7 points on average and pulls extreme scores toward
the middle (games scored 90 or above are off by about 11 points, games below 50 by 26).
Tags are the most informative input, then platforms, stores, release year, genres and the
title; the ESRB rating and release month add almost nothing. With only release year,
genres, platforms and tags and the earlier hand-picked settings, gradient boosting had a
test MAE of 7.13 and R² of 0.23.

![Predicted vs actual Metacritic on held-out games](../reports/figures/predicted_vs_actual.png)

The [analysis notebook](../notebooks/metacritic-analysis.ipynb) also covers score coverage
by year, the score distribution, genre and tag associations, and permutation importance
(figures in `reports/figures`). Re-run it with:

```bash
uv run jupyter nbconvert --to notebook --execute --inplace notebooks/metacritic-analysis.ipynb
```

**On the full catalogue** (every CSV seeded: 7,056 scored games, 5,649 for training and
1,407 for testing, same hash split), the served champion has a test MAE of 7.65 and R² of
0.24, against 9.05 for the mean baseline and 7.80 for gradient boosting with the earlier
hand-picked settings.

**The extremes are the hard part.** Fewer than 5% of scored games are below 50, and fewer
than 5% are 90 or above, and the model's estimates spread half as wide as the real scores (standard
deviation 6.0 against 11.8). Per band, the champion is off by 6.7 points for mixed games
(50-74) and 6.0 for favourable ones (75-89), but by 13.0 for acclaimed games and 25.5 for
the few below 50. These ideas were measured on the same split and not adopted:

| Tried | Test MAE | Balanced band accuracy | Per-band MAE: <50 / 90+ | Verdict |
| --- | --- | --- | --- | --- |
| Champion (tuned gradient boosting) | 7.65 | 0.34 | 25.5 / 13.0 | served |
| Weighting rare bands up (inverse square-root frequency) | 7.85 | 0.37 | 22.8 / 11.3 | better at the extremes, worse for most games |
| Weighting rare bands up (inverse frequency) | 8.81 | 0.36 | 19.4 / 13.3 | too costly overall (earlier settings) |
| Predicting the band directly (balanced classifier) | – | 0.42 | – | lands in the right band more often, but gives no score or range |
| Developer, publisher, series and engine from Wikidata, as indicators | 7.75 | – | – | earlier settings; most studios are too rare to survive the indicator filter |
| The same, as each studio's/series' cross-fitted average score | 7.68 | – | – | no gain over the tuned model |

Oversampling in the style of SMOTE was not used: it interpolates between examples, which
means nothing for sets of genre, platform and tag indicators, and weighting rare cases
does the same job without inventing games. Review text is left out on purpose too: it
only exists after release and is the label in other words, so a model that read it
would not be estimating anything. The numbers above suggest the limit is information,
not the learner: before release, a game's metadata says little about whether it will be
a classic or a flop.

**Retraining.** Every Monday after the Steam ingestion, from the task manager
(`train_metacritic_model`), or by hand:

```bash
docker compose run --rm train
```

Every `docker compose up` also runs `train` once, so each start registers a new model
version; on unchanged data it is not promoted and the champion stays as it was.

Training outside Docker works too; point it at the stack's database and MLflow:

```bash
DATABASE_URL=postgresql+psycopg://game_insight:game_insight@127.0.0.1:5433/game_insight \
MLFLOW_TRACKING_URI=http://localhost:5000 uv run python -m src.ml.train
```

## Common tasks

```bash
# Load every bundled CSV (about 139,000 games; takes a while)
docker compose run --rm seed python -m src.scripts.seed_from_csv

# Fetch 50 of the newest Steam releases now
curl -X POST http://localhost:8000/api/tasks/run/src.worker.tasks.fetch_steam_games_task \
  -H "Content-Type: application/json" -d '{"list_name": "new", "limit": 50}'

# Retrain the model (promoted only if it is better)
docker compose run --rm train

# Create another admin panel account
docker compose exec backend python -m src.backend.create_admin

# Create a migration after changing the models, then apply it
docker compose run --rm -v ./src:/app/src migrate \
  alembic -c src/backend/alembic.ini revision --autogenerate -m "describe the change"
docker compose up -d --build

# Back up / restore the database
docker compose exec -T db pg_dump -U game_insight game_insight > backup.sql
docker compose exec -T db psql -U game_insight game_insight < backup.sql

# Stop the stack (data is kept). Add -v to also delete the database and MLflow volumes.
docker compose down
```

## Development

Requires [uv](https://docs.astral.sh/uv/); it installs Python 3.12 if needed.

```bash
uv sync                      # create .venv from uv.lock
uv run pytest                # API, worker, source-client and ML tests (no services needed)
uv run ruff check .          # lint
uv run ruff format .         # format
uv run pre-commit install    # run ruff on every commit
```

The migration test needs PostgreSQL and is skipped unless `TEST_DATABASE_URL` is set.
It wipes the database it is pointed at, so give it a scratch one:

```bash
docker compose up -d db
docker compose exec db createdb -U game_insight scratch
TEST_DATABASE_URL=postgresql+psycopg://game_insight:game_insight@127.0.0.1:5433/scratch uv run pytest
```

The tests mock all HTTP calls (Steam, SteamSpy, IGDB, RAWG) and train real models against
a throwaway SQLite-backed MLflow, so they need no network or services.

CI (GitHub Actions) runs ruff, the test suite against a PostgreSQL service, the dashboard's
type check, tests and build, and a
`docker compose` end-to-end check on every push and pull request: it starts the stack,
seeds the 2000 to 2004 CSVs, trains and registers a model in the MLflow service, and
calls the prediction endpoints.

### Dashboard development

Requires Node.js 22.12 or newer. The Vite dev server proxies `/api` to the backend on port 8000 (set
`BACKEND_URL` to point it elsewhere), so start the stack or just `backend` first:

```bash
cd frontend
npm ci
npm run dev        # http://localhost:5173 with hot reload
npm test           # component tests (Vitest, API mocked)
npm run build      # type check + production build into dist/
```

Pages: games (title search, a genre rail, platform and sort controls, a "reviewed only"
toggle; filters live in the URL; without filters, shelves for upcoming games, recent
games critics never scored, and recently reviewed games), a page per game (the critics'
score, or the expected reception when there is none; for scored games, how the score
compares with what the model would have said), the catalogue in numbers, an
"estimate a game that isn't out yet" page (`/estimate`, linked from the footer and from
"How estimates work"), and a favourites list for signed-in users (sign-in and
registration happen on Rauthy's pages). When the API
cannot be reached the dashboard says so and offers a retry. It follows the OS light/dark
setting.

### Project layout

```
├── compose.yaml            # the whole stack
├── Dockerfile              # multi-stage; targets: app, mlflow
├── pyproject.toml, uv.lock # dependencies (uv)
├── CHANGELOG.md            # release notes
├── docs/architecture.md    # how everything works, with diagrams
├── deploy/rauthy/          # Rauthy's client definition (sign-in)
├── frontend/               # React + Vite + TypeScript dashboard, nginx config, Dockerfile
├── data/raw/               # RAWG CSV snapshot used by the seed script
├── notebooks/              # metacritic-analysis.ipynb, plus early exploration notebooks
├── reports/figures/        # figures written by the analysis notebook
├── src/
│   ├── backend/            # FastAPI app, models, Alembic migrations, admin, scheduler
│   ├── worker/             # Celery tasks; sources/ has the Steam, IGDB clients; RAWG client
│   ├── ml/                 # features, training with MLflow, model serving
│   └── scripts/            # seed_from_csv.py, backfill_data.py, ensure_database.py
└── tests/
```

## Roadmap

- Verify the IGDB client against the live API.
- Richer model inputs: store-page descriptions (pre-release text) and pre-release
  signals such as wishlists. Developer and publisher history from Wikidata was tried and
  did not help (see Machine learning).
- Per-game uncertainty (quantile models) instead of one range width for every game.
- Authentication for the task endpoints.
- Persistent schedules for the task manager.

## License

MIT. See [LICENSE](../LICENSE). Game data comes from [RAWG](https://rawg.io) (the CSV
snapshot), [Steam](https://store.steampowered.com), [SteamSpy](https://steamspy.com) and
optionally [IGDB](https://www.igdb.com); check their terms of use before redistributing it.
