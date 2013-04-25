## Process job
```js
// options for what jobs are assigned to the worker and how.
var options = {
  concurrentJobs: 10 // total number of concurent jobs
}

// first argument can be a string or an array of strings.
kickq.process(['job name'], options, processJob);

// options can be ommited
kickq.process(['another job name'], processJob);

function processJob(job, data, cb) {
  // job is an instance of Kickq.Job
  job.id; // the id
  job.name; // the job's name
  job.data === data; // same reference


  cb('error'); // <-- error
  cb(false); // <-- error
  cb(); // <-- no error

  // <-- no error and callback when post-process db ops are done
  cb(null, function(){});
}
```

> **Beware** If you provide an array of job names, sequence matters! Jobs will be fetched in sequence as per [redis' blpop ordering](http://redis.io/commands/blpop).

### Process a Job Using a Promise

```js
kickq.process(['another job name'], processJob);

function processJob(job, data, cb) {
  // Create a deferred object
  var deferred = when.defer();

  anAsyncOperation(function() {

    deferred.resolve(); // complete the job successfully
    deferred.reject('error message'); // fail the job

  });

  return deferred.promise;
}
```
