# kodros-lattice-wildfire

Five wildfire apps built on Anduril's Lattice SDK. They turn free public fire data for Los Angeles County into a shared map of tracks and assets, flag possible new fire starts, plan which station checks each one, and write short intel briefs with a local AI model. You can ask questions about the picture from a chat client over MCP.

Written by a firefighter-paramedic as part of [Kodros](https://kodros.ai), using only public data and a self-hosted model.

## On your hardware

- Does: runs five small Python apps on one machine. That machine needs no GPU.
- Needs: Python 3.12 and an OpenAI-compatible model endpoint that you host, set with `KODROS_LLM_URL`. The VRAM you need depends on the model you serve. The checked-in eval ran against DeepSeek-V4.1-Flash-1017 (China-origin) on the author's two-node cluster.
- Stays on-prem: briefs come from your own endpoint, with no hosted models. The feeds app fetches public data from NASA, NIFC, NWS and LA County over the internet, and the build fetches Anduril's spec. Tests run offline on captured data.

## How it works

Public fire data goes in, a shared Lattice picture, a station check and a verified brief come out.

```mermaid
flowchart LR
  subgraph b0["One machine, no GPU needed"]
    feeds["1. Fireline Feeds<br/>fetch, filter to the area, publish entities"]
    fusion["2. Ember Fusion<br/>7-day heat history, flags possible new starts"]
    planner["3. Recon Planner<br/>assigns a station check per candidate"]
    analyst["4. Analyst<br/>brief from gathered facts, every number checked"]
    talk["5. Lattice Talk<br/>MCP tools and a chat CLI"]
    map["lw-map<br/>Leaflet view, loopback only"]
    lattice[("Lattice<br/>entities and tasks, Anduril SDK")]
  end
  public["Public feeds, no keys<br/>NASA FIRMS, NIFC, NWS, CAL FIRE, LA County"]
  llm["Your model endpoint<br/>OpenAI-compatible, self-hosted"]
  user["You<br/>browser, chat client"]
  public -->|"HTTPS, cached by TTL"| feeds
  feeds ==>|"publish entities"| lattice
  lattice ==>|"hotspots, incidents"| fusion
  fusion ==>|"candidate track"| lattice
  lattice -->|"candidates, stations"| planner
  planner -->|"task"| analyst
  analyst -.->|"chat completion"| llm
  analyst -->|"brief entity"| lattice
  lattice -->|"read"| talk
  lattice -->|"read"| map
  talk -->|"MCP, CLI"| user
  map -->|"http://127.0.0.1"| user
```

1. **Feeds.** Fetch NASA FIRMS hotspots (3 satellites), NIFC incidents and perimeters, NWS alerts, CAL FIRE and LA County facilities. No keys. Publish them to Lattice as entities.
2. **Fusion.** Score heat against 7 days of history, hold back steady industrial heat, publish a candidate track for a possible new start.
3. **Planner.** Pick the station that should check each candidate and create a task.
4. **Analyst.** Gather the facts around the task, ask your own model endpoint for a brief, check every number, name and direction against the facts. A failing line is replaced with the raw facts.
5. **Talk and map.** Ask questions over MCP or the CLI; look at the picture on a Leaflet map bound to `127.0.0.1`.

A local harness stands in for a Lattice server and validates every request body against Anduril's published REST OpenAPI spec. Walkthrough with source paths: [docs/architecture.md](docs/architecture.md). Step-by-step build: [BUILD.md](BUILD.md).

## Stack

Python 3.12, `anduril-lattice-sdk` 5.4.0, httpx, jsonschema, MCP 2.x SDK, Leaflet, uv, pytest, ruff, Docker. Model calls go to a self-hosted OpenAI-compatible endpoint (`KODROS_LLM_URL`). No hosted models.

## Run

```bash
uv sync --extra talk --group dev
mkdir -p vendor && curl -fsSL -o vendor/lattice-rest-openapi.json https://developer.anduril.com/openapi/rest.json
uv run pytest -q                                   # captured fixtures plus local harness
uv run lw-run --with-harness 8765 &                # harness, feeds, fusion, analyst, planner
export LATTICE_BASE_URL=http://127.0.0.1:8765 ENVIRONMENT_TOKEN=harness-token
uv run lw-map --port 8770 &                        # open http://127.0.0.1:8770/
uv run lw-talk ask "What is burning in LA County right now?"
```

The OpenAPI spec is Anduril's and is fetched, not shipped here. For a real Lattice Sandbox, copy `.env.example` to `.env`, set `LATTICE_ENDPOINT`, `ENVIRONMENT_TOKEN` and `SANDBOXES_TOKEN`, and unset `LATTICE_BASE_URL`. Per-app docs: [docs/apps/](docs/apps/). Entity vocabulary and data flow: [docs/CONTRACT.md](docs/CONTRACT.md).

## Status and limits

- Verified 2026-11-09 on the local harness with real public data: full chain from feeds to an analyst brief, and `lw-talk ask` answering with entity ids. Analyst eval: 10 of 10 briefs passed the format check over 10 LA County points, median 21.5 s ([evals/analyst/results-20261109.md](evals/analyst/results-20261109.md)).
- Not yet run against a live Lattice Sandbox. No sandbox credentials existed at the time.
- Test fixtures are captured public agency data (NWS, NASA, NIFC, CAL FIRE, LA County). The spec has changed since capture, so a freshly fetched copy can fail a test.
- Research and demo software. It is not a dispatch or warning system. Use official sources for any real fire.

## License

MIT for the code in this repo ([LICENSE](LICENSE)). The Lattice SDK and spec are Anduril's and follow Anduril's SDK license. Not affiliated with or endorsed by Anduril.
