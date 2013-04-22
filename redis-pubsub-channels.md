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
