
In every part throughout Kickq's API when an error occurs, an Error instance will be provided. All Error instances provided have the following properties:

* They are children of `kickq.Abstract` which is a child of `Error`.
* A property `message` exists with the error message.
* A property `name` exists with the error type.
* A full stack trace is available for inspection.

## The Error Types

### kickq.Error.Abstract

The base Error class from which all Kickq Error objects inherit.

### kickq.Error.Database

A database error occurred.

### kickq.Error.InvalidState

This is an error indicating data corruption or failed database operation. Occurs when the [Job Item's][job-item] `state` property does not match any of the expected values.

There are two additional properties in this error object:

* `state` The state of the Job Item.
* `jobId` The id of the Job Item.

### kickq.Error.JSON

A JSON encoding / decoding error occurred.

### kickq.Error.NoRecord

No record was found. E.g. a `get()` operation will return this Error if the record was not found.

There is one additional property in this error object:

* `jobId` The id of the Job Item.


### kickq.Error.QueueFail

An error occurred while adding a Job Item to the proper queue.

There are two additional properties in this error object:

* `state` The state of the Job Item.
* `jobId` The id of the Job Item.

### kickq.Error.Timeout

An operation has timed out. E.g. a *hotjob* has timeout.
