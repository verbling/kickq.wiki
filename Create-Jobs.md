## Creating a Job

```js
var kickq = require('kickq');

var data = {some:'stuff'};

// this is delayed by x amount of time from scheduling time
var opts = {delay: 1000 };

kickq.create('job name', data, opts, function(err, job) {
  // err = is something went wrong
  // job = A job item, see bellow.
});
```

Read more about the callback's argument `job` in [The Job Item](#the-job-item).

All Job options marked with **✓ per job option** can be used for each job individually, [check out all the options](#configuration-options).

### Danger Zone

`data`, `opts` and `callback` are all optional, this will work:

```js
kickq.create('job name');
```

But this will result in unexpected behavior:
```js
// DO NOT DO THIS
kickq.create('job name', opts);

// Do this instead if no data:
kickq.create('job name', null, opts);

```




### Create a hotjob

A hotjob is a job that the initiator waits with a callback for the job completion. A timeout ensures that the callback will eventually be called.


```js
/**
 * Callback when the job completes.
 * That includes failed or successfull processing.
 *
 * @param {Kickq.Job} job A response object.
 */
function fnOnJobComplete(job) {};

/**
 * Callback for when the job eventually fails or timeouts.
 *
 * @param  {kickq.error.JSON|kickq.error.Timeout}  err The error object.
 */
function fnOnJobFailed(err) {};

var opts = {
  hotjob: true,
  hotjobTimeout: 10000 // 10 seconds, default set via kickQ.config()
};
kickq.create('job name', data, opts, function(err, job, hotjobPromise) {
  job.hotjobPromise === hotjobPromise; // same reference

  hotjobPromise.then(fnOnJobComplete, fnOnJobFailed);
});
```
Read more about the callback's argument `job` in [The Job Item](#the-job-item).


#### Set hotjob Flag on Job Types

Set a default hotjob flag per job type via config:

```js
var kickq = require('kickq');

kickq.config({
  jobFlags: {
    'job name': {
      hotjob: true,
      hotjobTimeout: 10000 // 10 seconds
    }
  }
});
```


### Create a Job With Retries

```js
var opts = {
  retry: true,
  retryCount: 5 // times, default for job set via kickQ.config()
};
kickq.create('job name', data, opts);
```

Or set a default retry flag per job type via config:

```js
var kickq = require('kickq');

kickq.config({
  jobFlags: {
    'job name': {
      retry: true,
      retryCount: 5,
      retryInterval: 1800 // (half an hour)
    }
  }
});
```

### Job Create Returns a Promise

```js
// data, options and callback are all optional
var createPromise = kickq.create('job name');

createPromise.then(handleResolve, handleFail);

function handleResolve(job) {
  console.log(job.id);
}

function handleFail(err) {
  // do something with err
}
```

Create multiple jobs:

```js
var createPromises = [];

createPromises.push( kickq.create('job one') );
createPromises.push( kickq.create('job two') );
createPromises.push( kickq.create('job three') );
createPromises.push( kickq.create('job four') );

when.all(createPromises).then(function(jobs){
  jobs[0].name === 'job one';
  jobs[1].name === 'job two';
  jobs[2].name === 'job three';
  jobs[3].name === 'job four';
}));

```


