# Concept: CAE ingest from Dataverse

**What it is.** A `dataverse://` source in clio-core's CAE, written for this
dataset. It lists the dataset through the Dataverse API and reads chosen members
out of the remote zips with HTTP range requests: the zip directory first, then
each member, inflated and CRC-checked.

**Numbers** ([cae_stage_cold.log](../bench/golf/runs/cae_stage_cold.log)).
- 1,560 members and 1.52 GB staged in 189.8 s cold, with 2,760 HTTP requests.
- 0.94 GB received, against 49 GB for the full archives: 52× less.
- With a warm cache, 36–64 s.

**Lesson: resolve redirects once.** The first version asked Dataverse once or
more per member, about 3,000 requests in a minute. Harvard's load balancer then
blocked the host with 403 for about 20 minutes. Now each zip's redirect is
resolved once and reused, so the range reads go to S3. A whole run makes about
35 Dataverse requests.

**Upstream.** Proposed as
[iowarp/clio-core#1429](https://github.com/iowarp/clio-core/pull/1429). The code
is in upstream `dev` and `main` (checked 2026-12-28).

Source: [sensor report](../doc/20261122_golf_clio_cae_dataverse.md) §1.

Related: [source-omni.md](source-omni.md),
[concept-performance.md](concept-performance.md).
