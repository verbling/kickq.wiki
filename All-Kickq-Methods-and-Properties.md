
## All Available Methods

### kickq.config()

Configures Kickq, set a key or object with key/value pairs as the first argument.

```js
kickq.config(key [, value])
```

Full documentation at [Configure Kickq][configure-job] page.

### kickq.create()

Creates a new job. The only required argument is the `jobName`.

```js
kickq.create(jobName [, data] [, options] [, callback])
```


* **Arg0** *jobName* {string} The Job Name will effectively create a queue where all the created jobs line up. The Job Name will be used to create keys in redis and files in logs, spaces are ok, be sensible about the value of this argument.
* **Arg1** *optData* {*=} Any type of arbitrary information can be passed on each new job that is created. The `optData` argument can by of any type that can survive *JSON* serialization.
* **Arg2** *optOptions* {Object=} A key/value Object literal containing Job specific options. All the available configuration options can be found in the [Configuring Kickq][configure-job] page. All Job related configuration options can be edited either using the `kickq.config()` method or directly on each job creation.
* **Arg3** *optCallback* {Function(err, jobItem)}

* **returns** {when.Promise} A promise.

Full documentation at [Creating Jobs with Kickq][create-job]

### kickq.delete()

Delete a Job permanently.

> TODO

### kickq.get()

Get a specific [Job Item][job-item].

* **Arg0** *jobId* {string} The job id.
* **Arg1** *optCb* {Function(err, jobItem)=} Optionally define a callback.
* **Arg2** *optSelf* {Object} Context for the callback.

* **returns** {when.Promise} A promise.

The `get` function can be consumed either by using a callback or the returned promise.

example using callback:
```js
function getResponse(err, jobItem) {
  if (err) {
    console.log('Error!', err);
    return;
  }

  jobItem.id === 540;
}

kickq.get('540', getResponse);
```

example using a promise:
```js
function getResponse(jobItem){
  jobItem.id === 540;
}

function getError(err) {
  console.log('Error!', err);
}

kickq.get('540').then(getResponse, getError);
```

### kickq.JobItem()
### kickq.metrics.*
### kickq.process()
### kickq.reset()

## All Available Properties

### kickq.error.*
### kickq.logg
### kickq.LogLevel
### kickq.states.*
### kickq.version

> Kickq exposes a little bit more than documented, please do not rely on undocumented methods or properties.


[configure-job]: Configure-Kickq "Configure Kickq"
[create-job]: Create-Jobs "Create Jobs using Kickq"
[job-item]: The-Kickq-Job-Item "The Kickq Job Item Object"
