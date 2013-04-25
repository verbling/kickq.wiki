
## kickq.create(jobName, optData, optOptions, optCallback)

The `kickq.create()` method requires an argument, the `jobName` a string and accepts 3 optional arguments. It returns a [Promise/A+][promises] compatible Object (The [When.js][when] library is used).

### The Arguments

#### Arg0 :: `jobName`
**Type**: `string` **Default**: **Required!**

The Job Name will effectively create a queue where all the created jobs line up. The Job Name will be used to create keys in redis and files in logs, spaces are ok, be sensible about the value of this argument.

#### Arg1 :: `optData`
**Type**: `*` **Default**: `null`

Any type of arbitrary information can be passed on each new job that is created. The `optData` argument can by of any type that can survive *JSON* serialization.

#### Arg2 :: `optOptions`
**Type**: `Object` **Default**: `null`

A key/value Object literal containing Job specific options. All the available configuration options can be found in the [Configuring Kickq][configure-job] page. All Job related configuration options can be edited either using the `kickq.config()` method or directly on each job creation.

#### Arg3 :: `optCallback`
**Type**: `Function(err, jobItem)` **Default**: `null`

An optional callback when the operation finishes. The callback gets invoked with two arguments, `err` and `jobItem`:

* `err` *{null | Error}* The error argument can null or an instance of the Error Object. Kickq provides *Error Objects* as error items and __not__ *strings*! Read more about it in the [Kickq Errors][] page.
* `jobItem` *{kickq.JobItem}* The Job Item is an Object Literal containing a specific structure of key/value pairs. Read more about it on the [Kickq Job Item][jobitem] page.

### The Returned Promise

`kickq.create()` will return a promise which exposes the `.then(onResolve, onReject)` function. The resolved function gets a [Job Item][jobitem] as an argument and the rejected function gets a [Kickq Error Object][kickq errors].

    kickq.create('a job')
      .then(
        function(jobItem){ /* success */},
        function(err){ /* fail */}
      );

### Danger Zone

`optData`, `optOptions` and `optCallback` are all optional, this will work:

    kickq.create('job name');

But this will result in unexpected behavior:

    // DO NOT DO THIS
    kickq.create('job name', opts);

    // Do this instead if no data:
    kickq.create('job name', null, opts);



### Examples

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

#### Create a hotjob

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


#### Create a Job With Retries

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

#### kickq.create() Returns a Promise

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


[promises]: http://promises-aplus.github.io/promises-spec/ "Promises/A+ specification"
[when]: https://github.com/cujojs/when#readme "when.js"
[configure-job]: Configure-Kickq
[Kickq Errors]: Kickq-Errors
[jobitem]: The-Kickq-Job-Item
