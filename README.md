# Mealee

**Melee, but meals.** Photograph your plate, and your day's nutrients become a fighter. Then battle your friends.

Built in a weekend at **HackCMU 2026** for the Food track.

## How it works

1. **Snap a plate.** Put a fork or credit card in frame for scale and take a photo.
2. **Measure the food.** A YOLO segmentation model outlines each food. The scale reference turns pixel area into grams, and curated USDA data turns grams into nutrients. The whole photo-to-stats path is designed to return in under 4 seconds.
3. **Get a fighter.** The day's nutrients become six fighter stats, each with a short reason you can read.
4. **Fight.** Players battle in a deterministic auto-battle with a replayable turn log. The same simulation runs in Swift and Python, and tests pin them to identical results. Fights stream live to a projector arena page.

No language model makes any decision. The stats come from computer vision, geometry and real nutrient data, and the fight is a simulation we wrote.

## Stack

| Layer | Choice |
|---|---|
| App | SwiftUI, iOS 17+, async/await |
| Server | FastAPI, Python 3.11, uv |
| Computer vision | Ultralytics YOLO segmentation, OpenCV for the scale reference |
| Game state | SQLite via SQLAlchemy |
| Player identity | MongoDB Atlas, Auth0 login |
| Realtime | Redis pub/sub behind FastAPI WebSockets, with an HTTP polling fallback |
| Nutrition | Curated USDA data, plus live FoodData Central search for manual corrections |
| Arena | One static HTML page served at `/arena/{code}` |

## Repository layout

```
ios/        SwiftUI app and tests (see ios/README.md)
server/     FastAPI app, all computer vision code, pytest suite
arena/      Projector page for live fights
data/       Food classes, nutrient tables, USDA build script
spikes/     Standalone experiments and SPIKE_RESULTS.md
```

`DESIGN.md` covers the visual system, and `DECISIONS.md` records the main technical tradeoffs.

## Running it

### Server

```
cp .env.example .env            # fill in Redis, Atlas, IFM if you have them; all optional
make install                    # uv sync
make seed                       # DEMO league, 3 players, a week of fights
make dev                        # http://localhost:8000, arena at /arena/DEMO
make test
```

`data/usda.sqlite` is built once with `make usda` on a machine that can reach USDA.
Until then the server uses `data/nutrients_fallback.yaml` and says so in the log.
The meal editor searches FoodData Central for foods outside the curated detector list.
Set `USDA_API_KEY` to a data.gov key for regular use; the default `DEMO_KEY` is rate-limited.

### iOS

See [`ios/README.md`](ios/README.md). For an offline demo with no server, set `API_BASE_URL = mock` in `Config.xcconfig`.

### Deploy

`railway.toml` builds `server/Dockerfile`. Set `REDIS_URL`, `MONGODB_URI` and `IFM_API_KEY`
as Railway variables. The health check is `/health`. Copy `data/usda.sqlite` into the
repo before deploying, or the image ships with the fallback table.

### Spikes

`spikes/SPIKE_RESULTS.md` records what has and has not been verified. Run `make spikes`
with photos in `spikes/photos/`.
