# Troubleshooting Qdrant and Quepid

This page covers the **Qdrant** tile in Quepid's Create a Case wizard: connecting it to your own Qdrant cluster, and fixing the problems people run into most often.


## Try the demo first

Pick the **Qdrant** tile and leave everything as-is — it's already pointed at a small, read-only demo movie collection we host (Qdrant Cloud, collection `tmdb`), so it works with zero setup:

```
https://e23a5023-4f5c-492e-baa4-5b8dccf08dca.europe-west6-0.gcp.cloud.qdrant.io/collections/tmdb/points/query
```

It's shared and locked to read-only, so search it as much as you like. Its API key is visible in the wizard's pre-filled **Custom Headers** field if you want to query it directly with `curl` instead of through Quepid.

**NOTE:** You'll notice the demo uses bm25 instead of dense vector.  We are currently evaluating how to create the dense vector embeddings from a query string in Quepid and then pass that into Qdrant.


## Connecting your own Qdrant cluster

| Field | What to put there |
|---|---|
| **Endpoint URL** | Your collection's own query address: `https://<cluster-id>.<region>.cloud.qdrant.io/collections/<collection-name>/points/query`. Pasting just the cluster address (without `/collections/<name>/points/query`) is the #1 setup mistake. |
| **Custom Headers** | `{"api-key": "<your-qdrant-api-key>"}`. See [Getting an API key](#getting-an-api-key-for-quepid) below. |
| **Test Query** | Leave the default as-is — it just confirms Quepid can reach your collection. |
| **Title Field** / **ID Field** / **Additional Display Fields** | The names of fields in *your* documents (e.g. `title`, `id`, `overview`). |

## Common problems

**"We're not getting any search results," even though your cluster is up.** Check your Endpoint URL ends in `/collections/<collection-name>/points/query` — the wizard's "ping it" link opens the URL directly so you can confirm.

**`401`/`403` error.** Your API key is missing, mistyped, or lacks access to that collection — recheck what's pasted into **Custom Headers**.

**No "Peek at the next page of results" button.** Expected — Qdrant doesn't report a total result count, so Quepid has nothing to page from.

**"Already Rated Documents" comes up empty.** The **ID Field** doesn't match how documents are identified in Qdrant. Leave it at the default for Qdrant's own point IDs, or point it at your own id field (e.g. `movie_id`) if you assigned one.

**"Deserialization error" from a Query Sandbox edit.** A number got typed as text — e.g. `"10"` instead of `10`. Qdrant rejects that.

**Self-hosted cluster returns nothing / errors on the demo-style query, but Cloud works fine.** The default query (`{"nearest": {"text": "#$query##", "model": "..."}}`) relies on Qdrant Cloud's **Cloud Inference** to turn query text into a vector on the fly — self-hosted Qdrant doesn't do this (same limitation exists on other vector search backends, not just Qdrant). The workaround is to pre-vectorize your queries yourself and substitute the vector, not the raw text: embed each query's text offline with whatever model you're using, then use a per-query curator var to swap in that literal vector (e.g. `"nearest": ##query_vector##`, with `##query_vector##` set to `[0.013, -0.072, ...]` for that query) instead of `{"text": ..., "model": ...}`.

**Switching between keyword and semantic search.** Edit the query in the **Query Sandbox** and change which vector it searches (e.g. `bm25` vs. a dense vector name) — same collection, same endpoint. Don't compare scores across the two directly; they're on different scales.

## Getting an API key for Quepid

Give Quepid a **read-only** key, not the one you used to load data — whatever you paste into Custom Headers is visible in plain text to your whole team. In Qdrant Cloud, create one under **Cluster → API Keys** with read-only access, scoped to one collection if offered.

## Connecting through a firewall or private network

If your cluster isn't reachable directly from the browser, turn on the wizard's **Proxy Requests** option — Quepid's server makes the request instead, which also keeps your API key off the client. For a fully private cluster, have whoever manages it set up an SSH tunnel and point Quepid at `http://localhost:<port>/collections/<collection-name>/points/query`.

## Still stuck?

For a full walkthrough of standing up a Qdrant collection from scratch — creating it, loading documents, setting up keyword and semantic search side by side — see [docs/endpoints_qdrant.md](https://github.com/o19s/quepid/blob/main/docs/endpoints_qdrant.md) in the repo.
