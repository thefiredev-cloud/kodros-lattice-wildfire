# How the wildfire apps work

Five small Python apps turn free public fire data for Los Angeles County into a shared Lattice picture, flag possible new fire starts, plan a station check for each, and write short briefs with a model you host.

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

## 1. Feeds: public data in, entities out

`feeds` fetches NASA FIRMS hotspots from three satellites, NIFC incidents and perimeters, NWS red flag alerts, CAL FIRE incidents and LA County facilities. No API keys. Each batch is filtered to the area of interest, deduplicated and published to Lattice as entities. A `ready` document records what was published.

Source: `src/lattice_wildfire/feeds/sources.py`, `feeds/publisher.py`.

## 2. Fusion: which heat is new

`fusion` reads hotspots and incidents back from Lattice, scores clusters against seven days of history, holds back steady industrial heat (refineries), and publishes a candidate track for a possible new start. Stale candidates are retired.

Source: `src/lattice_wildfire/fusion/fuser.py`.

## 3. Planner: who checks it

`planner` takes a snapshot of candidates and stations, picks the station that should check each candidate, and creates a Lattice task.

Source: `src/lattice_wildfire/planner/runner.py`, `planner/model.py`.

## 4. Analyst: a brief you can trust

`analyst` registers as a Lattice agent, gathers the facts around a task (hotspots, weather, facilities, perimeters) and asks your OpenAI-compatible endpoint for a short brief. Every number, date, direction and facility name in the reply is checked against the gathered facts. A line that fails is replaced with the raw facts.

Source: `src/lattice_wildfire/analyst/agent.py`, `analyst/gather.py`, `analyst/brief.py`, `core/llm.py`.

## 5. Talk and map: ask and look

`talk` exposes the picture as MCP tools and a chat CLI (`lw-talk ask`). `map` serves a Leaflet view on `127.0.0.1` and refuses any other bind.

Source: `src/lattice_wildfire/talk/mcp_server.py`, `talk/tools.py`, `map/server.py`.

## Testing without a sandbox

`lw-run --with-harness` starts a local stand-in for a Lattice server that validates every request body against Anduril's published REST OpenAPI spec, then runs feeds, fusion, analyst and planner against it. Tests use captured public data and run offline.

Source: `src/lattice_wildfire/run/__main__.py`, `docs/CONTRACT.md`.
