Kickq does not store any metrics or stats. This is by design, kickq focuses on being a robust job queueing system. However Kickq does emit the total of information you will ever need to generate your own metrics, stats and charts. The metric events emitted are split into two major sections, *vital biometrics* and *metric events*.

## Vital Biometric Events

These type of events inform you about the health of the system as a whole. Given a configurable period, kickq will emit events about the following vitals:

* Average processing time. (per job and total)
* Errors occured.
* New Jobs created.
* Jobs queued to be processed. (per job and total)
* Jobs completed successfully.
* Jobs completed with error.
* Jobs timing out and becoming ghosts.

### The API

```js
kickq.metrics.on('vitals', callback);
```
### Metrics Configuration

Using `kickq.config(key, value)` metrics can be configured with the following options:

#### Option :: `vitalsPeriod`

**Type**: `number` **Default**: `300000` milliseconds (5 minutes)

Configure the period using the `vitalsPeriod` option, default is `300000` ms (5 minutes):

```js
kickq.config('vitalsPeriod', 60000); // emit event every 1 minute
```

#### Vitals Data Object

The event callback will contain an Object literal with the following structure:

```js
{
  time: 1364226587925, // {number} JS timestamp.
  period: 300000, // {number} the period in ms.
  errors: {
    db: 0, // {number} database error count
    app: 0 // {number} kickq application errors
  },

  // states measure all jobs
  states: {
    queued: 0,
    delayed: 0,
    processing: 0,
    retry: 0,
    ghost: 0,
    success: 0,
    fail: 0
  },

  // jobStats measure only the jobs created during the period.
  jobStats: {
    created: 0,
    processed: 0,
    success: 0,
    failed: 0,
    ghosts: 0,
    avgProcessingTime: 0.0
  },
  jobQueues: {
    // The Job's name as key
    "a job": {

      // the same object struct as "jobStats"
      created: 0,
      processed: 0,
      success: 0,
      failed: 0,
      ghosts: 0,
      avgProcessingTime: 0.0
    }
  }
}
```
## Metrics Events

Typical events to use for metrics, triggered throughout the lifetime of a job.

There are a number of event types, all of them have the same callback signature:

```js
kickq.metrics.on('metrics', function(eventType, jobItem){});
```
* **eventType** **{string}** The name of the event.
* **jobItem** **{kickq.JobItem}** The job item that triggered the event.

### Event Types

* `metrics` Catchall event for all the following.
* `create` A new job has been created.
* `queued` A job has been queued for processing.
* `success` A job completed successfully.
* `fail` A job completed but has failed.


## Notes

Redis Namespace: `kickq:metrics:`
