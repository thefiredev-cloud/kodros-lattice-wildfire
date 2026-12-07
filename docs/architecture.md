# How the wildfire apps work

Five small Python apps turn free public fire data for Los Angeles County into a shared Lattice picture, flag possible new fire starts, plan a station check for each, and write short briefs with a model you host.

![Lattice wildfire architecture](architecture.svg)

The diagram is generated with [Archify](https://github.com/tt-a1i/archify) from [architecture.archify.json](architecture.archify.json). Every box cites the source lines it describes, pinned to one commit.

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
