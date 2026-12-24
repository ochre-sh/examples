# Ochrebin

A small, file-backed **URL Shortener & Paste JSON HTTP API** built in **Ochre (`0.1.0-alpha.8`)** using `@slug` and `@uuid`.

## Run & Test

```bash
# Type-check & run tests
ochre check src/main.och
ochre test src/main.och

# Start the server (defaults: port 18780, store ./ochrebin.json)
ochre run src/main.och

# Or customize port & store path
OCHREBIN_PORT=19000 OCHREBIN_DB=data.json ochre run src/main.och
```

## Endpoints

- `GET /` — Service info and endpoint list
- `GET /health` — Health check
- `GET /stats` — Aggregate link/paste counts, hits, and views
- `GET /links` — List all short links
- `POST /links` — Create a short link (`{"url", "code"?, "title"?}`)
- `GET /links/:code` — Fetch link metadata
- `GET /go/:code` — Resolve link and increment `hits`
- `DELETE /links/:code` — Delete a short link (`204 No Content`)
- `GET /pastes` — List all pastes
- `POST /pastes` — Create a paste (`{"content", "title"?, "language"?, "slug"?}`)
- `GET /pastes/:slug` — Fetch paste JSON and increment `views`
- `GET /pastes/:slug/raw` — Fetch plain-text paste content and increment `views`
- `DELETE /pastes/:slug` — Delete a paste (`204 No Content`)

## Quick Examples

```bash
# Create a short link
curl -X POST -H 'Content-Type: application/json' \
  --data '{"url":"https://ochrelang.org/docs","code":"Ochre Docs","title":"Docs"}' \
  http://127.0.0.1:18780/links

# Resolve it (increments hit counter)
curl http://127.0.0.1:18780/go/ochre-docs

# Create a paste
curl -X POST -H 'Content-Type: application/json' \
  --data '{"title":"Hello Ochre","language":"ochre","content":"fn main() => say(\"hi\")"}' \
  http://127.0.0.1:18780/pastes

# Fetch raw paste text
curl http://127.0.0.1:18780/pastes/hello-ochre/raw

# Check stats
curl http://127.0.0.1:18780/stats
```
