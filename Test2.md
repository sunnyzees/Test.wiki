export KRB5CCNAME=$(klist | grep "FILE:" | awk '{print $3}')
podman run -d \
  -p 2222:22 \
  -p 3306:3306 \
  --privileged \
  --env-file ./env.list \
  -e KRB5CCNAME=$KRB5CCNAME \
  -v /tmp:/tmp:Z \
  --entrypoint /bin/bash \
  smarts -c "
      usermod -u $(id -u) smarts && groupmod -g $(id -g) smarts &&
      exec /usr/sbin/sshd -D
  "


Phase 1: EV Ingestion Pipeline Optimization (Estimated Timeline: 2–3 Weeks)

Objective: Improve performance, scalability, and memory efficiency of the EV ingestion process.

1. Code & Memory Optimizations

Goal: Reduce memory footprint and improve runtime performance.

Actions:

Eliminate unnecessary memory allocations (e.g., string concatenation creating garbage).

Replace high-overhead data structures with efficient alternatives (e.g., use Dictionary or Span<T> where applicable instead of List).

Profile and optimize hotspots in algorithmic logic to reduce CPU cycles and GC pressure.



2. Discovery Message Processing Enhancements

2.1 Improve GetDiscoveryMessages Performance

Current: Expands large JSON blobs in SQL Server using OpenJSON and performs joins.

Planned: Shift parsing and joins to C# for better control, leveraging native memory-efficient JSON handling (e.g., System.Text.Json).


2.2 Implement True Streaming for EV Message Publishing

Avoid holding all messages in memory before dispatch.

Refactor message creation logic to operate in a chunked streaming fashion—construct and send messages incrementally.


2.3 Stream JSON Parsing

Develop a flexible, streaming JSON reader to handle both compressed and decompressed payloads.

Initial Focus: Support decompressed format first, allowing seamless future upgrade to support compressed data without major refactor.




---

Phase 2: Slack Data Ingestion Optimization

Objective: Accelerate ingestion from Slack Discovery APIs and optimize persistence to the database.

1. Parallelize Slack Message Downloads

Current: Messages are downloaded sequentially across teams and channels.

Planned Enhancements:

Implement parallelization using task batching or channel-based pipelines.

Respect Slack API rate limits via intelligent throttling/backoff and token-aware parallelism.



2. Data Compression & Partitioning in Database

Goal: Reduce storage footprint and improve query performance.

Actions:

Compress stored JSON blobs where possible (e.g., using GZIP or SQL Server COMPRESS).

Partition message tables by date to enhance insert and query speed (especially useful for backfills and archival).



3. Optimize Database Upserts

Goal: Minimize write amplification and transaction contention.

Actions:

Use batched MERGE or efficient UPSERT strategies to reduce row-level locks.

Evaluate use of SqlBulkCopy with deferred index updates for high-volume imports.

