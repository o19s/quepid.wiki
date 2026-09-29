# Troubleshooting Qdrant and Quepid

This page covers the **Qdrant** tile in Quepid's Create a Case wizard: connecting it to your own Qdrant cluster, and fixing the problems people run into most often.

## Try the demo first

If you just want to explore Quepid, pick the **Qdrant** tile and leave everything as-is — it's already pointed at a small, read-only demo movie collection we host, so it works with zero setup. Use this to get a feel for Quepid before wiring up your own data.

**Demo account:** the tile connects to a Qdrant Cloud collection called `tmdb`, loaded with a few hundred movies from [The Movie Database](https://www.themoviedb.org/) (title, overview, cast, poster, etc.):

```
https://e23a5023-4f5c-492e-baa4-5b8dccf08dca.europe-west6-0.gcp.cloud.qdrant.io/collections/tmdb/points/query
```

It's shared by everyone who picks the tile and is locked to read-only, so feel free to search it as much as you like — you can't affect anyone else's data. Here's the read-only API key, if you want to poke at the collection directly (e.g. with `curl`) instead of going through Quepid:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhY2Nlc3MiOlt7ImNvbGxlY3Rpb24iOiJ0bWRiIiwiYWNjZXNzIjoiciJ9XSwic3ViamVjdCI6ImFwaS1rZXk6MTE0MjFhOTgtMGYzZi00YWFhLWI0MzYtMDg1YWJlODhhYmY3In0.sHTEd9DDdXirQ2MiY-OMAm5y5-bW5LJAtNFWezqUbfI
```

For example:

```bash
curl -X POST "https://e23a5023-4f5c-492e-baa4-5b8dccf08dca.europe-west6-0.gcp.cloud.qdrant.io/collections/tmdb/points/query" \
  -H "api-key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhY2Nlc3MiOlt7ImNvbGxlY3Rpb24iOiJ0bWRiIiwiYWNjZXNzIjoiciJ9XSwic3ViamVjdCI6ImFwaS1rZXk6MTE0MjFhOTgtMGYzZi00YWFhLWI0MzYtMDg1YWJlODhhYmY3In0.sHTEd9DDdXirQ2MiY-OMAm5y5-bW5LJAtNFWezqUbfI" \
  -H 'Content-Type: application/json' \
  -d '{"query": {"nearest": {"text": "space rebels", "model": "qdrant/bm25"}}, "using": "bm25", "with_payload": true, "limit": 5}'
```

## Connecting your own Qdrant cluster

When you pick the **Qdrant** tile and choose "Create a new Search Endpoint," you'll fill in a few fields:

| Field | What to put there |
|---|---|
| **Endpoint URL** | Your collection's query URL — see the shape below. This is the one field almost everyone gets wrong the first time. |
| **Custom Headers** | `{"api-key": "<your-qdrant-api-key>"}` — your Qdrant API key. See [Getting an API key](#getting-an-api-key-for-quepid) below. |
| **Test Query** | Leave the default as-is — it's a lightweight check that just confirms Quepid can reach your collection at all. |
| **Title Field** / **ID Field** / **Additional Display Fields** | The names of fields in *your* documents — whatever you stored when you loaded data into Qdrant (e.g. `title`, `id`, `overview`, `poster_path`). Quepid just displays whatever you tell it to look for. |

**Endpoint URL shape** — this must be your collection's own query address, not just your cluster's address:

```
https://<cluster-id>.<region>.cloud.qdrant.io/collections/<collection-name>/points/query
```

Pasting just the cluster address (without `/collections/<collection-name>/points/query` on the end) is the #1 setup mistake — see the first item below.

## Common problems

**"We're not getting any search results from your Search API," even though your cluster is up.**
Check your Endpoint URL includes `/collections/<collection-name>/points/query` at the end. Pasting the cluster's root address alone looks fine but doesn't actually answer search requests. Use the wizard's "ping it" link to open the URL directly and confirm.

**You're seeing a `401` or `403` error.**
Your API key is missing, mistyped, or doesn't have access to that collection. Double-check what you pasted into **Custom Headers** — it should look exactly like `{"api-key": "..."}`, quotes included. If you recently rotated or scoped down the key in Qdrant Cloud, make sure you copied the new one in.

**There's no "Peek at the next page of results" button.**
This is expected, not a bug. Qdrant doesn't report how many total results exist for a query, only the ones it actually returned — so Quepid has nothing to offer a next page from. What you see is everything Qdrant sent back.

**"Already Rated Documents" or "Show only rated" comes up empty.**
This usually means the **ID Field** in your case doesn't match how your documents are actually identified in Qdrant. If your collection uses its own generated point IDs, leave ID Field as the default. If you gave each document your own ID (e.g. a `movie_id` field in the payload), make sure ID Field is set to that field's name instead.

**A query in the Query Sandbox gives a "deserialization error" or similar 400 error from Qdrant.**
Check for a number that got typed as text — e.g. a result limit written as `"10"` (with quotes) instead of `10`. Qdrant is strict about this and will reject the request.

**Switching between keyword search and semantic ("AI"/vector) search.**
Both are just different queries against the same collection — open the **Query Sandbox** for your case, and change which vector the query searches. If you're not sure what vector names your collection has, ask whoever set it up, or check the collection's settings in Qdrant Cloud. Running two cases side by side — one for keyword, one for semantic — against the same endpoint is a good way to compare them, but don't compare their scores directly: the two search modes score results on totally different scales, so a "high score" from one doesn't mean the same thing as a "high score" from the other.

## Getting an API key for Quepid

Whatever key you paste into Quepid's Custom Headers is visible, in plain text, to everyone on your team who can see that search endpoint — so it's worth giving Quepid a key that can only **read**, not one that can also delete or overwrite your data.

In Qdrant Cloud, create a new key under **Cluster → API Keys**, choose read-only access, and (if offered) scope it to the one collection Quepid needs. That's the key to paste into Custom Headers — not the key you used to originally load your data.

## Connecting through a firewall or private network

If your Qdrant cluster isn't reachable directly from the browser (a private network, a locked-down VPC, etc.), turn on the wizard's **Proxy Requests** option — this routes the search request through the Quepid server instead of your browser, which also keeps your API key from ever reaching browser-visible JavaScript.

For a cluster on a genuinely private network with no public access at all, ask whoever manages it to set up an SSH tunnel for you, and point Quepid's Endpoint URL at `http://localhost:<port>/collections/<collection-name>/points/query` instead.

## Still stuck?

If your setup calls for something beyond a single existing collection — creating one from scratch, loading documents, or setting up both keyword and semantic search side by side for testing — see [docs/endpoints_qdrant.md](https://github.com/o19s/quepid/blob/main/docs/endpoints_qdrant.md) in the Quepid repo for a full walkthrough.
