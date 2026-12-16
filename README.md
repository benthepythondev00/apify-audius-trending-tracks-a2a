# Audius Trending Tracks Scraper A2A Agent

An [Agent-to-Agent (A2A) protocol v1.0](https://a2a-protocol.org/latest/) Agent Card and JSON-RPC 2.0 server for the public [Audius Trending Tracks Scraper Apify Actor](https://apify.com/benthepythondev/audius-trending-tracks-scraper).

Audius Trending Tracks Scraper A2A answers one question for AI agents and music workflows: what is trending on Audius right now, and what do those tracks look like as structured rows? Agents discover the card at `/.well-known/agent-card.json`, read the two skills, and send a `maxResults` count to `POST /a2a`. The server runs the Apify Actor, then returns normalized trending track rows or a deterministic chart summary computed from those rows.

Everything uses the Python standard library (Python 3.9 or newer). There are no third-party dependencies.

## What is in this repository

| File | Purpose |
| --- | --- |
| `server.py` | A2A v1.0 HTTP server: `GET /.well-known/agent-card.json`, `GET /.well-known/agents.json`, `POST /a2a` (JSON-RPC 2.0), `GET /health`. |
| `agent-card.json` | Committed A2A v1.0 Agent Card for the Audius Trending Tracks Scraper agent. |
| `agents.json` | `agents.json` catalog entry (array format) with the agent's two capabilities and JSON Schemas. |
| `data/audius-trending-tracks-scraper-actor.json` | Snapshot of the live Apify Store metadata used to build the card. |
| `scripts/generate_card.py` | Regenerates the card, catalog and snapshot from the public Apify Store API (`--write`, `--check`). |
| `tests/test_server.py` | Offline test suite: card schema, JSON-RPC methods, task lifecycle, cancellation, auth, summary calculations and a local mock of the Apify API. |
| `Dockerfile` | Container entry point for the server. |

## Quick start

```bash
git clone https://github.com/benthepythondev00/apify-audius-trending-tracks-a2a.git
cd apify-audius-trending-tracks-a2a
python3 -m unittest discover -s tests -v

export APIFY_TOKEN=<your Apify API token>
export A2A_PUBLIC_URL=https://your-agent-host.example
python3 server.py --host 127.0.0.1 --port 8787
```

`GET /health` returns `{"status": "healthy"}`. The Agent Card is served at `http://127.0.0.1:8787/.well-known/agent-card.json`.

Environment variables:

| Variable | Required | Purpose |
| --- | --- | --- |
| `APIFY_TOKEN` | yes for requests | Apify API token used to run `benthepythondev/audius-trending-tracks-scraper`. |
| `A2A_PUBLIC_URL` | recommended | Public HTTPS origin baked into the served card and catalog URLs. |
| `A2A_BEARER_TOKEN` | when exposed publicly | When set, `POST /a2a` requires `Authorization: Bearer <token>` and the served card declares the bearer scheme. |
| `APIFY_BASE_URL` | no | Override the Apify API base (default `https://api.apify.com`). |
| `A2A_ACTOR_ID` | no | Override the Actor id (default `benthepythondev~audius-trending-tracks-scraper`). |
| `A2A_RUN_TIMEOUT` | no | Seconds to wait for one Actor run (default `240`). |

The committed `agent-card.json` and `agents.json` use the RFC 2606 reserved host `https://apify-audius-trending-tracks-a2a.example.com` as the deployment placeholder. The server replaces that origin at request time with `A2A_PUBLIC_URL` (or the request `Host` header), so the card served at `/.well-known/agent-card.json` always advertises the real endpoint. If you deploy the server at `https://agent.example.org`, set `A2A_PUBLIC_URL=https://agent.example.org` and the served interface URL becomes `https://agent.example.org/a2a`.

## Agent Card

The card at `GET /.well-known/agent-card.json` follows the A2A v1.0 AgentCard shape:

- `supportedInterfaces`: one JSON-RPC interface (`protocolBinding: "JSONRPC"`, `protocolVersion: "1.0"`) at `/a2a`.
- `provider`: `benthepythondev`, `https://apify.com/benthepythondev`.
- `documentationUrl`: the live product page on apify.com.
- `capabilities`: `streaming`, `pushNotifications` and `extendedAgentCard` are `false`.
- `skills`: `audius.trending_tracks` and `audius.trending_summary`.
- Caching headers: `Cache-Control: public, max-age=3600` and an `ETag` (conditional `If-None-Match` returns 304).

The same server serves `GET /.well-known/agents.json`, an array-based multi-agent catalog entry with each capability's `input_schema` and `output_schema` (see the [agents.json spec](https://www.a2a-registry.org/resources/agents-json-spec)).

## Skills

Both skills map directly to the Apify Actor input:

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `maxResults` | integer | no | 1 to 1000 trending tracks. Default 3, matching the Actor default. |

### `audius.trending_tracks`

Fetches the current Audius trending tracks chart and returns one row per track. Each row includes `id`, `user_id`, `name` (artist), `title`, `url`, `created_at`, `user_created_at`, `updated_at`, `user_updated_at`, `slug`, `bpm`, `genre`, `user_id_2`, `duration`, `source` and `scraped_at`.

Output artifact: JSON with `skill`, `input`, `count`, `items` and the `runId`, `datasetId` and `source` (the apify.com product URL), plus a plain-text summary part.

### `audius.trending_summary`

Runs the same trending tracks fetch and computes findings from the returned rows only:

- `track_count`, `unique_artists` and `no_results_rows`
- `bpm` statistics (count, min, max, mean, median) over numeric BPM values
- `duration_seconds` statistics and `total_duration_seconds`
- `genres`: lowercased genre frequency with track counts and share (missing genres are counted as `unknown`)
- `artists`: per-artist track counts with `artist` and `user_id`
- `missing_fields`: core output fields with at least one null or empty value
- `created_at_range`: earliest and latest track `created_at` timestamps in the returned rows

No figure is estimated or invented.

## JSON-RPC endpoint

Send JSON-RPC 2.0 requests to `POST /a2a` with the A2A `A2A-Version: 1.0` header. Methods implemented: `SendMessage`, `GetTask`, `ListTasks`, `CancelTask`. Unsupported capabilities return the A2A error codes: `-32004` for streaming and extended card requests, `-32003` for push notification configuration, `-32001` for unknown tasks, `-32002` for canceling a finished task, `-32009` for an unsupported `A2A-Version`.

Trending tracks example:

```bash
curl -s -X POST http://127.0.0.1:8787/a2a \
  -H 'Content-Type: application/json' \
  -H 'A2A-Version: 1.0' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "SendMessage",
    "params": {
      "message": {
        "messageId": "msg-1",
        "role": "ROLE_USER",
        "parts": [
          {"data": {"maxResults": 10}}
        ]
      }
    }
  }'
```

The response is `{"result": {"task": {...}}}` with `status.state` set to `TASK_STATE_COMPLETED` and the rows in `artifacts[0].parts[0].data`. A plain-text part also works: `"Get the top 10 trending tracks on Audius"` maps to `maxResults=10`. Add `configuration.returnImmediately: true` to return the task before the Actor finishes, then poll `GetTask` or call `CancelTask`.

Summary example: include `"skill": "audius.trending_summary"` in the data part, or write a request such as `"Summarize the top 25 trending tracks on Audius by genre and BPM"`.

A task is kept in process memory (last 500 tasks) and is not persisted across restarts. Use `historyLength` and `includeArtifacts` on `GetTask` and `ListTasks` to control response size.

## Deploying

Run behind an HTTPS reverse proxy and set `A2A_PUBLIC_URL` to the public origin. Set `A2A_BEARER_TOKEN` whenever the endpoint is reachable from the public internet, because every successful request runs the paid Apify Actor on the server's Apify account.

```bash
docker build -t audius-trending-tracks-a2a .
docker run --rm -p 8787:8787 \
  -e APIFY_TOKEN=<your Apify token> \
  -e A2A_PUBLIC_URL=https://your-agent-host.example \
  -e A2A_BEARER_TOKEN=<random token> \
  audius-trending-tracks-a2a
```

## Registry discovery

- Agent Card: `https://<your-host>/.well-known/agent-card.json`
- Multi-agent catalog: `https://<your-host>/.well-known/agents.json`
- Public A2A registries can index the card URL once the server is reachable; the A2A protocol discovery guide lists well-known URI and registry mechanisms: https://a2a-protocol.org/latest/topics/agent-discovery/

## Keeping the card current

```bash
python3 scripts/generate_card.py --check   # compares live Apify Store metadata with the committed files
python3 scripts/generate_card.py --write   # refreshes data/audius-trending-tracks-scraper-actor.json, agent-card.json and agents.json
```

The generator reads the public Apify Store API and needs no key. `--check` exits non-zero if the Actor title, description, version, icon, categories, pricing model or example input drifts from the committed snapshot.

## Pricing and terms

The Audius Trending Tracks Scraper Actor is pay-per-event on Apify; the live prices, limits and terms are on the product page: https://apify.com/benthepythondev/audius-trending-tracks-scraper

This project is an independent A2A wrapper around the public Apify Actor. It is not endorsed by Apify. The Actor page on apify.com is the authoritative source for pricing and terms.

## License

MIT. See `LICENSE`.
