This is a guide to migrating from `0.2.x` to `1.x.x`.

## Breaking Changes

No breaking changes happened on the Kickq API, some properties have changed name and type:

#### JobItem Error

The [JobItem][job-item] process items had an error property named `errorMessage` and of type `String`. This has been renamed to `error` and is now of type Error or any type the consumer worker throws.


[job-item]: The-Kickq-Job-Item "The Kickq Job Item Object"
