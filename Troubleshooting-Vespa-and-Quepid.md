# Connecting Vespa to Quepid

Vespa isn't a native engine type in Quepid the way Solr/Elasticsearch/OpenSearch are — you connect it via the generic **Search API** (`Custom Search API`) engine type, which lets you paste in a small JavaScript mapper that translates Vespa's response shape into what Quepid expects. The wizard's **Vespa** tile is a convenience preset pointed at our own read-only TMDB demo (see below); to use *your own* Vespa app, pick **Custom Search API** in the wizard and follow the setup below — it's the same mapper code either way.

## Search API + Mapper Code

- Search engine: `Custom Search API`
- Endpoint URL: your Vespa query endpoint, e.g. `https://<app>.<tenant>.z.vespa-app.cloud/search/` (Vespa Cloud) or `http://<host>:8080/search/` (self-hosted)
- API method: `POST` — a JSON request body, not a query string. This matters once queries grow long (e.g. an "Already Rated Documents" ID-filter lookup with many ratings), which a GET's URL-length limit would eventually break.
- Query Pattern: a **JSON** body (it has to parse as JSON — Quepid decides how to substitute `#$query##`/curator vars based on whether this string starts with `{`) with `#$query##` as the placeholder Quepid substitutes with each query's text, e.g.:

  ```json
  {"yql": "select * from <your_schema> where title contains \"#$query##\" or overview contains \"#$query##\"", "ranking.profile": "bm25"}
  ```

  This uses YQL, but Vespa's [JSON Query Language](https://docs.vespa.ai/en/reference/querying/json-query-language.html) works too — see below.

- Mapper code — paste this in as-is. It only relies on Vespa's fixed response envelope (`root.fields.totalCount`, `root.children[].id`/`.relevance`/`.fields`), so it works against any Vespa schema without editing:

  ```js
  numberOfResultsMapper = function (data) {
    return data.root.fields.totalCount;
  };

  docsMapper = function (data) {
    var docs = [];
    var count = data.root.fields.totalCount;

    if (count > 0 && data.root.children) {
      data.root.children.forEach(function (child) {
        var fields = Object.assign({}, child.fields);
        fields.score = child.relevance;
        docs.push(Object.assign({
          id: child.id,
          fields: fields
        }, fields));
      });
    }

    return docs;
  };
  ```

  Every raw field returned by Vespa ends up available both at the top level of the mapped doc (`title`, `overview`, ...) and nested under `fields` (`fields.title`, `fields.overview`, ...) — use whichever your case's **field_spec** is easiest with, e.g. `id:id title:title sub:overview`.

## YQL vs. JSON Query Language

Quepid doesn't care which query language your `query_params` body uses — it treats the whole thing as an opaque JSON blob (curator-var/`#$query##` substitution, then a plain `JSON.parse`), POSTs it to your endpoint verbatim, and Vespa returns the exact same response envelope either way. So if you'd rather build queries programmatically instead of hand-writing YQL strings, swap the `"yql"` key for Vespa's [JSON Query Language](https://docs.vespa.ai/en/reference/querying/json-query-language.html)'s `"select"` key — same result, different syntax:

```json
{
  "select": {
    "where": {
      "or": [
        {"contains": ["title", "#$query##"]},
        {"contains": ["overview", "#$query##"]}
      ]
    }
  },
  "ranking.profile": "bm25"
}
```

This is exactly equivalent to the YQL example above (same movies, same result counts, same `bm25` ranking) — verified against the demo endpoint below. `hits`/`offset` (pagination) and `ranking.profile` are independent top-level request params in both cases, so nothing else about your setup changes.

## Authentication

Quepid can't do Vespa's default mTLS client-certificate auth from the browser or its own proxy — you'll need a **token-based data-plane client** instead.

**Vespa Cloud**: add a token client to `services.xml`'s `<container>` and create the token's secret once in the Vespa Cloud console (Tenant → Account → Auth → Tokens):

```xml
<clients>
  <client id="quepid-readonly" permissions="read">
    <token id="your_token_id"/>
  </client>
</clients>
```

Then redeploy so the token client activates, and paste the console's one-time bearer secret into Quepid's **Custom Headers** field:

```json
{"Authorization": "Bearer <token-secret-from-console>"}
```

**Self-hosted Vespa**: token-based clients work the same way on recent Vespa versions (`<token>` client auth isn't Cloud-exclusive) — configure one in `services.xml` and use the resulting secret the same way. If you're on an older Vespa version without token support, front it with a reverse proxy that injects the header, or restrict the query port at the network level instead (see SSH tunneling below).

## Browser (CORS) vs Proxy Requests

Vespa Cloud doesn't expose a simple CORS toggle to tenants the way self-hosted Elasticsearch/OpenSearch do. The simplest path — and what our own demo uses — is enabling Quepid's **Proxy Requests** option, so the request is made from Quepid's server rather than the browser, sidestepping CORS entirely and keeping your bearer token off the client.

If you're self-hosting Vespa and want the browser to talk to it directly instead, add a CORS filter chain to your `<container>` cluster in `services.xml` — see [Vespa's HTTP server/filter docs](https://docs.vespa.ai/en/jdisc/http-server-and-filters.html). This isn't something Vespa Cloud tenants can configure themselves.

### Setup SSH Port Forwarding to a Locked Down Cluster

Running self-hosted Vespa on a private network? Use a local SSH port forward into the query container and point Quepid at `http://localhost:8080/search/`:

```
ssh -i ~/.ssh/<gateway-machine-security-file>.pem -L8080:<vespa-host>:8080 <user>@<gateway-machine>
```

The `-L` parameter is critical, the `-i` is machine-dependent.

## Demo Vespa Index with the TMDB Dataset

We have a small Vespa Cloud app deployed with ~500 popular movies from the TMDB dataset — this is what the wizard's **Vespa** tile connects to with zero setup, using a shared, purpose-scoped, read-only token (query access only, no write/delete).

* `https://a119b8dc.eb5f2dd2.z.vespa-app.cloud/search/` — schema `movies` (`title`, `overview`, `tagline`, `directors`, `cast`, `genres`, `release_date`, `poster_path`, `vote_average`, `vote_count`)

Sample query pattern used by the demo (POST body, `id_field: movie_id` — Vespa's own envelope id like `id:movies:movies::603` isn't itself filterable, so the case's id field points at the schema's own `movie_id` attribute instead):

```json
{"yql": "select * from movies where title contains \"#$query##\" or overview contains \"#$query##\"", "ranking.profile": "bm25"}
```
