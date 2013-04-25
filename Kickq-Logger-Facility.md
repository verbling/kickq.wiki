
Kickq uses the [node-logg][] package which is based on [JAVA Logging API](http://download.oracle.com/javase/1.4.2/docs/api/java/util/logging/Logger.html). Kickq exposes the node-logg on the `logg` property:

    kickq.logg

Kickq generates all types of messages from debugging up to severe errors. These logging messages can be consumed on the console, in syslog, in a file or as events. Read more about how you can configure Kickq's Logger Facility in the [Kickq Configuration][config-logger] page.

You can access the logger events by using the exposed `kickq.logg` package.

    kickq.logg.on('', function(logRecord){/* ... */});

[node-logg]: https://github.com/dpup/node-logg#readme "Node Logging"
[config-logger]: https://github.com/verbling/kickq/wiki/Configure-Kickq#logger-options "Configure Kickq's Logger Facility"
