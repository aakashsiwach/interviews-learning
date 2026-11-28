# Backend & API Development Interview Questions

## 1. API response time is slow. How would you identify and resolve it?

I would measure the full request path first: application logs/traces, endpoint latency, database query time, external calls, CPU, memory, and network. Then isolate the bottleneck.

Typical fixes include query/index optimization, pagination, caching, reducing payload size, connection pooling, parallelizing independent calls, and moving non-critical work to a background queue. I would validate the improvement with load tests and production metrics.

## 2. How would you optimize a database?

- Inspect slow-query logs and query plans.
- Add indexes based on actual filters, joins, and sort patterns.
- Select only required columns and avoid N+1 queries.
- Use pagination and appropriate query shapes.
- Normalize for correctness; denormalize selectively for measured read-heavy workloads.
- Tune connection pools and transaction scope.
- Archive or partition large tables where justified.
- Monitor query latency, locks, CPU, I/O, and index usage.

## 3. How would you optimize the complete database?

Start with workload analysis and baselines. Review schema and data types, query patterns, indexes, constraints, transactions, connection pooling, storage, backups, replication, and capacity. Test changes against representative traffic and monitor for regressions. Database optimization is iterative, not a one-time change.

## 4. What is SQL Injection?

SQL injection occurs when untrusted input is concatenated into SQL text and interpreted as part of the query. An attacker may alter query logic or access/modify data.

Prevent it with parameterized queries or prepared statements, least-privilege database accounts, input validation, and safe ORM/query-builder usage. Escaping alone is not a reliable primary defense.

## 5. What is Redis?

Redis is an in-memory data store supporting data structures such as strings, hashes, lists, sets, sorted sets, and streams. It is commonly used for caching, sessions, counters, rate limits, and lightweight coordination or queues.

## 6. What are Redis eviction policies?

When Redis is configured with a max-memory limit and needs to free memory, its eviction policy determines which keys may be removed. Common policies include:
- `noeviction`: reject writes that need more memory.
- `allkeys-lru`: evict least-recently-used keys across all keys.
- `volatile-lru`: evict least-recently-used keys among keys with TTL.
- `allkeys-lfu`: evict least-frequently-used keys across all keys.
- `volatile-lfu`: LFU among keys with TTL.
- `allkeys-random` / `volatile-random`: random eviction.
- `volatile-ttl`: prefer keys with the shortest remaining TTL.

## 7. What is the difference between LRU and LFU?

- **LRU (Least Recently Used):** prioritizes how recently a key was accessed.
- **LFU (Least Frequently Used):** prioritizes how often a key is accessed.

LRU is useful when recent access predicts near-future access. LFU can be useful when a stable group of keys is consistently popular.

## 8. How would you use Redis in an Invoice Management System?

I could cache frequently requested invoice summaries or customer invoice lists, with a short TTL; use Redis for rate limiting or temporary workflow state; and use a durable database as the source of truth.

Example Node.js caching pattern (illustrative, using the `redis` package):

```js
const { createClient } = require("redis");

const redis = createClient({ url: process.env.REDIS_URL });
redis.on("error", (err) => console.error("Redis error", err));

async function getInvoice(invoiceId, db) {
  const key = `invoice:${invoiceId}`;

  try {
    const cached = await redis.get(key);
    if (cached) return JSON.parse(cached);
  } catch (error) {
    // Cache failure should not prevent the database fallback.
    console.error("Redis read failed", error);
  }

  const invoice = await db.invoice.findUnique({
    where: { id: invoiceId }
  });
  if (!invoice) return null;

  try {
    await redis.set(key, JSON.stringify(invoice), { EX: 300 });
  } catch (error) {
    console.error("Redis write failed", error);
  }

  return invoice;
}
```

For invoice updates, invalidate or refresh the relevant cache after the database transaction commits. Never rely on cache as the only copy of financial records.

## 9. What happens if Redis becomes unavailable?

The application should degrade gracefully. For cache reads, fall back to the database where safe, with timeouts and circuit breaking to prevent a Redis outage from overwhelming the database. For critical queues or state, use durable infrastructure and recovery procedures rather than silently dropping work.

## 10. What is a cache hit and cache miss?

- **Cache hit:** requested key exists and can be returned from cache.
- **Cache miss:** key is absent or expired, so the application loads the value from its source, often the database, and may cache it.

## 11. What is TTL in Redis?

TTL means time to live: how long a key remains before it expires automatically. It helps keep cached data fresh and controls memory usage.

Example: `SET invoice:123 <value> EX 300` sets a 300-second expiration.

## 12. What is cache invalidation?

Cache invalidation removes or refreshes cached data when the underlying source changes. Common patterns include TTL-based expiration, explicit delete/update after writes, and event-driven invalidation. The strategy must account for stale reads and race conditions.
