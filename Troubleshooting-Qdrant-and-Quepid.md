# Connecting Qdrant to Quepid

Qdrant isn't a native engine type in Quepid the way Solr/Elasticsearch/OpenSearch are — you connect it via the generic **Search API** (`Custom Search API`) engine type, which lets you paste in a small JavaScript mapper that translates Qdrant's response shape into what Quepid expects. The wizard's **Qdrant** tile is a convenience preset pointed at our own read-only TMDB demo (see below); to use *your own* Qdrant cluster, pick **Custom Search API** in the wizard and follow the setup below — it's the same mapper code either way.

For a full walkthrough of standing up a Qdrant collection from scratch (BM25 + dense vectors, loading documents, issuing both kinds of search), see [docs/endpoints_qdrant.md](https://github.com/o19s/quepid/blob/main/docs/endpoints_qdrant.md) in the repo. This page focuses on wiring an existing collection into Quepid and the mistakes people hit doing that.

## Search API + Mapper Code

- Search engine: `Custom Search API`
- API method: `POST`
- Endpoint URL: your collection's **query** endpoint — note the shape, it's collection-scoped:

  ```
  https://<cluster-id>.<region>.cloud.qdrant.io/collections/<collection>/points/query
  ```

  Pasting the cluster root (without `/collections/<collection>/points/query`) is the most common setup mistake — the root doesn't answer that path, so the wizard's validation step reports "we're not getting any search results from your Search API" even though the cluster is healthy.

- Query Pattern: a **JSON** body (it has to parse as JSON — Quepid decides how to substitute `#$query##`/curator vars based on whether this string starts with `{`) with `#$query##` as the placeholder Quepid substitutes with each query's text. The default preset uses Qdrant's [`qdrant/bm25`](https://qdrant.tech/documentation/cloud/inference/) model, which runs locally inside the cluster and works on self-hosted Qdrant too, not just Cloud:

  ```json
  {"query": {"nearest": {"text": "#$query##", "model": "qdrant/bm25"}},
   "using": "bm25", "with_payload": true, "limit": 10}
  ```

- Test query: deliberately query-less. With no `query` and no `prefetch`, `/points/query` degrades to returning points ordered by id, so validation succeeds against any collection whether or not it has a `bm25` vector:

  ```json
  {"with_payload": true, "limit": 1}
  ```

- Mapper code — paste this in as-is. It only relies on Qdrant's fixed response envelope (`result.points[].id`/`.score`/`.payload`), so it works against any collection's schema without editing:

  ```js
  numberOfResultsMapper = function (data) {
    return data.result.points.length;
  };

  docsMapper = function (data) {
    const docs = [];

    if (data.result?.points) {
      data.result.points.forEach(function (point) {
        const fields = Object.assign({}, point.payload);
        fields.score = point.score;
        docs.push(Object.assign({ fields }, fields, { id: String(point.id) }));
      });
    }

    return docs;
  };

  ratedDocsQueryParamsMapper = function (ratedIds, idField) {
    const condition = idField === 'id' ?
      {
        has_id: ratedIds.map(function (id) {
          return /^\d+$/.test(id) ? Number(id) : id;
        })
      } :
      {
        key:   idField,
        match: { any: ratedIds.map(function (id) { return String(id); }) }
      };

    return JSON.stringify({
      filter:       { must: [ condition ] },
      with_payload: true,
      limit:        Math.max(ratedIds.length, 1)
    });
  };
  ```

  Every raw payload field Qdrant returns ends up available both at the top level of the mapped doc (`title`, `overview`, ...) and nested under `fields` (`fields.title`, `fields.overview`, ...) — use whichever your case's **field_spec** is easiest with, e.g. `id:id title:title sub:overview thumb:poster_path`.

## BM25 vs. Dense Retrieval

Quepid doesn't care which vector your `query_params` body searches — it's all one opaque JSON blob to Quepid, POSTed verbatim, and Qdrant returns the same response envelope either way. To run a case against dense retrieval instead of BM25, edit the query in the **Query Sandbox** and swap the model and the `using` name to match a named vector on your collection:

```json
{"query": {"nearest": {"text": "#$query##", "model": "sentence-transformers/all-minilm-l6-v2"}},
 "using": "dense", "with_payload": true, "limit": 10}
```

Two cases pointed at the same endpoint with these two query params, side by side, is the straightforward way to compare lexical against semantic retrieval on your own judgements. Scores are not comparable across the two — BM25 is unbounded and corpus-dependent, cosine similarity is bounded by 1.0 — so any scorer that thresholds on a raw score has to be retuned when you switch a case between them.

## Authentication

Qdrant authenticates with its own `api-key` header rather than HTTP Basic, so the wizard tile ships `supports_basic_auth: false` and expects the key in **Custom Headers**:

```json
{"api-key": "<your-qdrant-api-key>"}
```

**Give Quepid a read-only key.** The key used to create and load a collection normally has manage scope — it can drop collections and overwrite points. Quepid only ever reads, so issue a separate, narrower key. Qdrant's granular access control (available when the cluster reports `jwt_rbac: true` in `GET /telemetry`) lets a key be scoped to read access and, optionally, a single collection — in Qdrant Cloud, create one under **Cluster → API Keys** and choose read-only access plus the specific collection where offered. The resulting token carries a claim of the shape:

```json
{ "access": [ { "collection": "<collection>", "access": "r" } ] }
```

Decode any key you're unsure about at [jwt.io](https://jwt.io), or simply try a write with it — a properly scoped key answers `403 Forbidden`:

```bash
curl -X DELETE "$QDRANT_URL/collections/scratch" -H "api-key: $QDRANT_READONLY_KEY"
```

Quepid stores whatever you paste into Custom Headers on the search endpoint record and does not hide it again — the endpoint page renders it in a read-only editor and `GET /api/search_endpoints` serves it verbatim. Search endpoints are shared with Teams, so everyone on the team holds whatever that key can do — one more reason to scope it down before pasting it in.

## Browser (CORS) vs Proxy Requests

Qdrant Cloud enables CORS by default, but a self-hosted cluster is routinely on plain `http://host:6333` while Quepid is on `https` (mixed content), and the `api-key` header above is a real credential you don't want sitting in browser-visible JS. The wizard tile enables Quepid's **Proxy Requests** option for exactly this reason — the request is made from Quepid's server rather than the browser, sidestepping both CORS and mixed-content issues and keeping the key off the client.

### Setup SSH Port Forwarding to a Locked Down Cluster

Running self-hosted Qdrant on a private network? Use a local SSH port forward into the cluster and point Quepid at `http://localhost:6333/collections/<collection>/points/query`:

```
ssh -i ~/.ssh/<gateway-machine-security-file>.pem -L6333:<qdrant-host>:6333 <user>@<gateway-machine>
```

The `-L` parameter is critical, the `-i` is machine-dependent.

## Common Issues

- **"We're not getting any search results" against a healthy cluster.** Almost always the endpoint URL is missing `/collections/<collection>/points/query` — see above.
- **`limit` must be a number.** Change it to `"10"` (a string) in the Query Sandbox and Qdrant's API rejects the request with a deserialization error.
- **No "Peek at the next page of results" button.** Qdrant's response envelope (`{status, time, result: {points: [...]}}`) carries no total hit count, so `numberOfResultsMapper` can only ever report the documents already on screen. That's why the preset sets `supports_pagination: false` and page size is baked into the query params instead of driven by pagination params.
- **Rated-docs lookup returns nothing / errors.** `ratedDocsQueryParamsMapper` behaves differently depending on the case's id field: `id` (the default) filters on Qdrant's own point id via `has_id`, anything else filters on a payload key via `match`/`any`. Point ids are an untagged unsigned-integer-or-UUID union — a natural key that's a string (e.g. a SKU) belongs in the payload with the case's id field pointed at that payload key, not at `id`.
- **Vector name mismatch.** `using` in the query params must name a vector that actually exists on the collection (e.g. `bm25` or `dense`). Vector names are fixed at collection-creation time — Qdrant can't add a new named vector to an existing collection, so retrofitting one means recreating the collection and reindexing.

## Demo Qdrant Index with the TMDB Dataset

We have a small Qdrant Cloud collection loaded with popular movies from the TMDB dataset — this is what the wizard's **Qdrant** tile connects to with zero setup, using a shared, purpose-scoped, read-only key (query access on the `tmdb` collection only, no write/delete).

* `https://e23a5023-4f5c-492e-baa4-5b8dccf08dca.europe-west6-0.gcp.cloud.qdrant.io/collections/tmdb/points/query` — collection `tmdb` (`title`, `overview`, `cast`, `thumb:poster_path`, ...)

Sample query pattern used by the demo (POST body, BM25 over the `bm25` sparse vector):

```json
{"query": {"nearest": {"text": "#$query##", "model": "qdrant/bm25"}},
 "using": "bm25", "with_payload": true, "limit": 10}
```

See [docs/endpoints_qdrant.md](https://github.com/o19s/quepid/blob/main/docs/endpoints_qdrant.md) if you want to stand up your own copy of this collection, including how to add a dense vector alongside BM25.
