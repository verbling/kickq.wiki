## kickq:create

**Type**: `String` **Message**: JSON public job item object

Publishes each time a new job has been created.

This channel is also available per *Job Name*:
```
kickq:create:[Job Name]
```

## kickq:queued

**Type**: `String` **Message**: JSON public job item object

Publishes on each job item being pushed to the process queue. The job item can be a delayed, ghosted or retrying type.

This channel is also available per *Job Name*:
```
kickq:queued:[Job Name]
```

## kickq:success

**Type**: `String` **Message**: JSON public job item object

Publishes each time a job completes processing successfully. Emits the public job item object.

This channel is also available per *Job Name*:
```
kickq:success:[Job Name]
```


## kickq:fail

**Type**: `String` **Message**: JSON public job item object

Publishes each time a job processing fails. Emits the public job item object.
```
kickq:fail:[Job Name]
```

## kickq:delete

**Type**: `String` **Message**: JSON Delete Item (see bellow)

Publishes when a job item has been permanently deleted from the database. The `message` after deserialization using `JSON.parse()` will have this structure:

```js
{
  id: '1', // the Job's id
  queue: 'job name', // the Job's name used in "create()"
  jobItem: { /* the job item */ }, // The Job Item Object
  status: true // if the delete operation was a success (redis reported ok)
}
```
