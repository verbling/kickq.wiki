This article explains how Kickq safely pops a Job out of the pending queue. Kickq implements a variant of the [Reliable Queue Pattern][] to ensure all Jobs will be processed.

## How Jobs are Queued in Kickq

Each Job Name has its own *Pending Queue*. The [Pending Queue][kickq queue] is a [Redis List][] which as a type, has similar properties to Javascript Arrays. The value stored in these Lists is the Job Id. Using commands equivalent to `push` and `shift` FIFO order is guaranteed. The default namespace for the *Pending Queues* is `kickq:queue:[ job name ]`, so if we have two jobs named "send-email" and "resize-image" these two Redis Lists will be created:

* **kickq:queue:send-email**
* **kickq:queue:resize-image**

## Transactional Job Popping

Kickq uses the [Redis BRPOPLPUSH command][brpoplpush] to atomically get and remove the last Job Id from the *Pending Queue*, and push the Job Id at the head of the *Processing* List. Again, this is an [atomic operation][] so Jobs are changing state from *Queued* to *Processing* reliably.



[Reliable Queue Pattern]: http://redis.io/commands/rpoplpush "redis RPOPLPUSH Command and the Reliable Queue Pattern"
[Redis List]: http://redis.io/commands#list "Redis List data store type"

[kickq queue]: https://github.com/verbling/kickq/wiki/redis-schema#kickqqueue-job-name- "Kickq Queue Redis Schema"

[brpoplpush]: http://redis.io/commands/brpoplpush "Redis BRPOPLPUSH command"

[atomic operation]: http://en.wikipedia.org/wiki/Atomicity_(database_systems) "Wikipedia: Atomicity in Database Systems"
