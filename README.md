# tsv-jobs

Durable delayed jobs for TSX-VM. `JobQueue` depends only on `JobStore` (put, claim, settle). PostgreSQL and Redis implement the same contract; application handlers do not open sockets, write SQL or decide retry deadlines.

```ts
import { Delivery, JobQueue, JobStore } from "./index"

async function start(store: JobStore, signal: AbortSignal): Promise<void> {
  const queue = new JobQueue(store, "notifications")
  await queue.enqueue("welcome:42", "42", 5000, 3, 1000)
  await queue.run(async (job: Delivery): Promise<void> => {
    console.log(job.id, job.payload)
  }, signal, 4)
}
```

`enqueue` accepts delay in milliseconds, total attempts and initial backoff. A handler signals failure by throwing. Retries use exponential backoff capped at one minute. Aborting stops new claims and waits for in-flight work; a handler that never returns prevents graceful shutdown. The concurrency limit applies per `run`, not globally across replicas.

Delivery is at least once: a process can perform an external side effect and stop before confirming it. Use an idempotency key at the destination. Set the lease longer than normal handler execution and synchronize worker clocks. The settlement token prevents an older delivery from acknowledging a newer one; it does not undo a side effect. Successful jobs are removed; terminal failures retain their ID.

For PostgreSQL, pass an open TDBC connection to `new PostgresJobStore(db)` and call `await store.init()` before starting workers. For standalone Redis, pass the command executor from `tsv-redis`: `new RedisJobStore(async (args: string[]) => (await client.command(args)).text)`. Keep the connection open until the worker drains. Redis must allow `EVAL`; reserve `tsv-jobs:data:*` and `tsv-jobs:due:*` for the queue.

From the package root: `tsv test .`, `tsv build --lib index.tsv`, and `tsv publish --dry-run`. The tag workflow targets GHCR; a local build is not a release.

Integration checks are opt-in. With a sibling `tsv-redis` checkout and disposable Redis on port 16379, run `tsv run --verify --allow-net=127.0.0.1:16379 redis.integration.tsv`. With a sibling `tsv-pg` checkout and `TSV_TEST_DATABASE_URL` pointing to a disposable PostgreSQL database, run `tsv run --allow-env=TSV_TEST_DATABASE_URL --allow-net=127.0.0.1 postgres.integration.tsv`.
