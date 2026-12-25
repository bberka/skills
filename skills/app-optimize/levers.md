# Performance and cost levers

Where latency and infrastructure spend usually hide. Check each category that applies to the repo's stack; ignore the rest.

## 1. Database and storage trips

- **Repeated / N+1 queries**: queries inside loops, per-item ORM lazy loads, or the same lookup executed multiple times in one request.
- **Over-fetching**: `SELECT *` or wide ORM includes pulling large text/JSON blobs or unused relations; missing pagination or unbounded list queries.
- **Missing or unused indexes**: sequential scans on filtered/sorted/joined columns; low-selectivity indexes slowing writes.
- **Chattiness**: multiple sequential round-trips that can be batched, joined, pipelined, or run concurrently (`Promise.all` / goroutines / pipeline).
- **Redundant writes**: updating unchanged rows, re-writing whole records on small updates, or writing ephemeral state to primary storage instead of memory/cache.

## 2. Caching and recomputation

- **Missing caches**: expensive, read-heavy, slowly changing queries or external API calls computed fresh on every request.
- **Cache misses by design**: unstable cache keys, overly short TTLs, missing HTTP cache headers (`ETag`, `Cache-Control`), or bypassed CDN caching.
- **Repeated work per request**: re-parsing configs/schemas, re-compiling regexes, re-creating HTTP/DB clients instead of pooling/reusing.

## 3. Payloads and network

- **Oversized API/SSR payloads**: returning full DB objects, deeply nested trees, or unused fields to the client; missing compression (`gzip`/`br`).
- **Unoptimized assets**: uncompressed images/fonts, huge JS bundles, eager imports of heavy libraries on initial load.
- **Waterfall requests**: client or server making serial HTTP/RPC calls that do not depend on each other.
- **Third-party API waste**: duplicate calls, polling instead of webhooks/backoff, unbatched requests to metered APIs (LLMs, maps, search, email, SMS).

## 4. Logs, metrics, and observability spend

- **Noisy high-volume logs**: `info`/`debug` logs inside hot loops, full request/response bodies logged on every call, redundant middleware logging.
- **High-cardinality metrics/traces**: unbounded labels (user IDs, raw URLs, timestamps) driving observability ingestion bills.
- **Uncapped retention or 100% sampling** on low-value health checks and static asset requests.

## 5. Background jobs, queues, and compute

- **Idle or over-frequent jobs**: crons running every minute when hourly suffices, polling empty queues aggressively, or scanning whole tables instead of changed rows.
- **Wasted work**: running jobs for inactive/deleted accounts, recomputing unchanged aggregates, or retrying permanent 4xx errors.
- **Hot-path compute and UI**: O(n²) loops, repeated sorting/cloning of large collections, unnecessary React re-renders or layout thrashing, blocking sync I/O on an event loop.
- **Over-provisioned runtimes**: oversized serverless memory/timeouts, cold-start bloat, or idle always-on workers where event-driven scaling fits.
