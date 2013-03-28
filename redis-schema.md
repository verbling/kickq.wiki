This is the schema of how Kickq stores data on Redis. Each Header represents a key-family (table). The default namespace for Kickq is `kickq`, you can change that using the `redisNamespace` option.

## kickq:id
**Type**: `String`

A single key record to use for getting unique job ids.

## kickq:job:[id]

**Type**: `Hash`

The Job item. Each item contains these hash keys:

* **id** `string` The id.
* **name** `string` The name of the job.
* **createTime** `number` JS timestamp.
* **updateTime** `number` JS timestamp.
* **state** `string` state.
* **itemData** `string` JSON serialized the job item data object, (as defined in `JobItem` constructor).

## kickq:queues:[job name]

**Type**: `List`

Each Job Name has its own *queue*. These queues are used to maintain FIFO processing of jobs. The queues are state agnostic and no attempt will be made to remove jobs from the queue that have been canceled, deleted or whatnot. It is the responsibility of the consumer of this list to figure out how the job should be handled once popped.


## kickq:scheduled

**Type**: `Sorted Set`

All delayed, ghost and scheduled jobs will be stored in this key. The scheduled time will be used as range and the value of the set item is the job item id.
