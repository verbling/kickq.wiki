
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
var promise = kickq.create(jobName [, data] [, options] [, callback])
```

Full documentation at [Creating Jobs with Kickq][create-job]

### kickq.delete()

Delete a Job permanently.

> TODO

### kickq.get()

Get a specific [Job Item][job-item]. The `get` function can be consumed either by using a callback or the returned promise.

```js
var promise = kickq.get(jobId [, callback])
```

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
