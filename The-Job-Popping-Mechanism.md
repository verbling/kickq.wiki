This article explains how Kickq safely pops a Job out of the pending queue. Kickq implements a variant of the [Reliable Queue Pattern][] to ensure all Jobs will be processed.

## How Jobs are Queued in Kickq

Each Job Name has its own *Pending Queue*. The [Pending Queue][kickq queue] is a [Redis List][] which as a type, has similar properties to Javascript Arrays. The value stored in these Lists is the Job Id. Using commands equivalent to `push` and `shift` FIFO order is guaranteed. The default namespace for the *Pending Queues* is `kickq:queue:[ job name ]`, so if we have two jobs named "send-email" and "resize-image" these two Redis Lists will be created:

* **kickq:queue:send-email**
* **kickq:queue:resize-image**

## Transactional Job Popping

Kickq uses the [Redis BRPOPLPUSH command][brpoplpush] to atomically get and remove the last Job Id from the *Pending Queue*, and push the Job Id at the head of the *Processing List*. Again, this is an [Atomic Operation][] so Jobs are changing state from *Queued* to *Processing* reliably.

When a job is popped and the worker begins processing, Kickq updates the *Progress* collection. This collection is a [Redis Sorted Set][], using a JS timestamp as the sorting *score*.

When a worker completes processing the job, Kickq will remove the Job Id from the *Processing* collection, update the Job's status and schedule the Job for [purging][].

### Fail Safe Mechanism

If a worker crashes or generally fails to respond, the Job will remain in the *Processing List*. That fact along with the timestamp from the *Progress* record provide a safe way for Kickq to determine which Jobs have failed to process and take appropriate action, move them back to the *Pending Queue* or to the *Failed Collection* depending on the Job's properties.

## The Job Guard

By design, all Kickq worker instances are equal. A robust locking mechanism ensures that only one worker is elected to be the Job Guard. The election process will run every 15 seconds and the worker that win the election will perform a very low cost query to find any "orphaned" jobs.

### The Election Process



[Reliable Queue Pattern]: http://redis.io/commands/rpoplpush "redis RPOPLPUSH Command and the Reliable Queue Pattern"
[Redis List]: http://redis.io/commands#list "Redis List data store type"
[Redis Sorted Set]: http://redis.io/commands#sorted_set "Redis Sorted Set data store type"
[kickq queue]: https://github.com/verbling/kickq/wiki/redis-schema#kickqqueue-job-name- "Kickq Queue Redis Schema"

[brpoplpush]: http://redis.io/commands/brpoplpush "Redis BRPOPLPUSH command"

[atomic operation]: http://en.wikipedia.org/wiki/Atomicity_(database_systems) "Wikipedia: Atomicity in Database Systems"
[purging]: https://github.com/verbling/kickq/wiki/Configure-Kickq#option--purgejobs "Purge Jobs Kickq Option"
