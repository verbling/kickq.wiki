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

## kickq:state:[state]

**Type**: `List`

A list of job ids for each supported state.