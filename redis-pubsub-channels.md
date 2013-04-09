
## kickq:queue:[job name]

**Type**: `String` **Message**: [job id]

Publishes on each new job item being pushed to the process queue. The job item does not have to be an actually new job, it can be a delayed, ghosted or retrying type.

## kickq:complete:[job name]

**Type**: `String` **Message**: JSON public job item object

Publishes each time a job completes processing successfully. Emits the public job item object.

## kickq:fail:[job name]

**Type**: `String` **Message**: JSON public job item object

Publishes each time a job processing fails. Emits the public job item object.
