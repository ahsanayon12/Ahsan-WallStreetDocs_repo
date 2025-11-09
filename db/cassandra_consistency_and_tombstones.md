## Cassandra: Stale/Deleted Rows Still Visible — Why & How to Avoid

**Likely reason**: Query consistency level too low and/or replicas out-of-sync; plus tombstoned rows not compacted yet.
- Writes produce multiple replicas. With CL=ONE, reads may hit a replica that hasn't applied the delete/TTL and return stale data.
- Deletes in Cassandra create **tombstones**; until compaction + `gc_grace_seconds` elapse and repair aligns replicas, stale data can surface.
- Mixed client timestamps (clock skew) can resurrect older versions.

**How to avoid**:
1. Use **QUORUM** (or LOCAL_QUORUM) for reads/writes where correctness matters.
2. Run regular **`nodetool repair`**; ensure `gc_grace_seconds` is sufficient (typically 10 days).
3. Keep clocks in sync (NTP), avoid client-side timestamping unless strictly monotonic.
4. Monitor tombstone metrics; consider **LWT** for critical compare-and-set semantics; model data to minimize wide partitions.
