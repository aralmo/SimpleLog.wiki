# Usings

If some of the configuration extensions are not found add the following usings to your class.

//for the addsimplelog services extension.

using SimpleLog;

//for console target configuration extensions

using SimpleLog.ConsoleTarget;

//for filetarget configuration extensions.

using SimpleLog.FileTarget;


# Dependency Injection

Add a reference to SimpleLog in your project.

Use services.AddSimpleLog extension to configure your log targets and other options related to the framework, like enabled log levels.

Add a using directive to SimpleLog namespace if you cannot see the extension.

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddSimpleLog();
}
```
If you do not configure any target it will be initialized by default with a ConsoleLogger target.

# LogBuilder

You can also use SimpleLog without dependency injection in the same way. Just instantiate a LogBuilder, use the same extensions to configure targets and call the Build method to get the ILogger instance.

```
var logger = new LogBuilder() 

    .AddConsoleTarget(
        condition: (c) => c.LogLevel == LogLevel.Trace) 

    .AddFileTarget(
        condition: (c) => c.LogLevel != LogLevel.Trace)

    .Build();
```

# Setting up targets

SimpleLogger allows for multiple conditional targets that will be triggered in order.

Use the configuration overload for AddSimpleLog to setup your targets.

By default the ConsoleLogger target will log all entries to the Standard output of your application, in the next example you can see a two conditional targets that will output errors to the Standard error and all other log levels to Standard output.

```
//Adds two targets filtered by loglevel
services.AddSimpleLog(configuration =>
{
    //Writes non error logs to stdOut
    configuration.AddConsoleTarget(
        condition: (e) => e.LogLevel < LogLevel.Error,
        output: ConsoleOutputs.StandardOutput);
    
    //Writes errors to stdErr
    configuration.AddConsoleTarget(
        condition: (e) => e.LogLevel >= LogLevel.Error,
        output: ConsoleOutputs.StandardError);
});
```
# Target buffering

To avoid locks on log bursts, all targets allow you to use buffering. You can tune all SimpleLog targets buffer with the following parameters.

**enableBuffering** True or false, enables or disables buffering for the current target.

**maxBufferSize** Maximum number of elements in the queue before buffer exceeded behavior is triggered

**bufferExceededBehavior** Discard or Lock; Sets the behavior when the logging buffer is full. Discard will discard additional log events, Lock will lock the calling thread until there is enough room to accommodate new log events.

 

In the next example you can see a configuration for a console target that buffers a maximum of 100 log events and locks the thread after that number. This configuration helps with log bursts and will not miss any additional log event but bear in mind that it can slowdown your application if the buffer fills up.

```
services.AddSimpleLog(configuration =>
{
    configuration.AddConsoleTarget(
        enableBuffering: true,
        maxBufferSize: 100,
        bufferExceededBehavior: BufferExceededBehaviors.Lock);
});
```
You can fine-tune how your log behaves by using these options, in the next example the target buffers any log event without a buffer limit, so the buffer exceeded conditions are never meet. This can eat up your memory but will make sure the application never slowdowns and no log events are lost.
```
services.AddSimpleLog(configuration =>
{
    configuration.AddConsoleTarget(
        enableBuffering: true,
        maxBufferSize: BufferSize.Infinite);
});
```
Discard behavior is especially useful for trace events. The next example is a bit more complex and uses a discard behavior for traces and a lock buffer for every other log event. Remember that target conditions are ran in order.
The HasBeenLogged property indicates if the current event has been logged by another target before.
```
services.AddSimpleLog(configuration =>
{
    configuration.AddConsoleTarget(
        condition: (e) => e.LogLevel == LogLevel.Trace,
        maxBufferSize: 100,
        bufferExceededBehavior: BufferExceededBehaviors.Discard);
 
    configuration.AddConsoleTarget(
        condition: (e) =>e.HasBeenLogged == false,
        enableBuffering: true,
        maxBufferSize: 100,
        bufferExceededBehavior: BufferExceededBehaviors.Lock);
});
```
# Formatting

You can format targets by using the formatter parameter in the configuration extensions.
```
services.AddSimpleLog(configure =>
{
    configure.AddConsoleTarget(
        formatter: (e) => $"{e.Date},{e.CorrelationId},{e.Message}");
});
```
More complex examples may be adding conditions to format log entries depending on the scope or state object types, event id, or any other logic and then fallback to default with a HasBeenLogged == false condition.
```
services.AddSimpleLog(configure =>
{
    configure.AddConsoleTarget(
        condition: (c) => c.Scope is Thread,
        formatter: (f) => $"[{(f.Scope as Thread).ManagedThreadId}] ...");
 
    configure.AddConsoleTarget(
        condition: (c) => !c.HasBeenLogged && c.Scope != null,
        formatter: (f) => $"[{f.Scope}] {f.Date} {f.Message}");
 
    configure.AddConsoleTarget(
        condition: (c) => c.HasBeenLogged == false,
        formatter: (f) => $"{f.Date} {f.Message}");
});
```
# File Target

Use the AddFileTarget extension to add a new file output target to the log.

**condition**; Condition that an entry must met to output through this target

**formatter**; Function to format log entries.

**folderPath**; Path where this target logs should be created

**filename**; Function to determine the name of the files that would be created by this target.

**maxFileSize**; Maximum file size after wich the sequence parameter of the filename function will be increased, note that sequence must be added to the filename function for this to work.

**enableBuffering**; Enables or disables buffering for this target as shown in the examples before

**maxBufferSize**; Maximum number of entries that would be buffered before applying the buffer exceeded behavior.

**bufferExceededBehavior**; Behavior that this target should have when then buffer is full and new entries are logged.

In the next example, all entries except errors and critical will be logged to the default \log\{loglevel}.log file and each error will be logged to a new file.
```
configuration.AddFileTarget(
    condition: (c) => c.LogLevel < LogLevel.Error); 

configuration.AddFileTarget(
    maxFileSize: 0,
    condition: (c) => c.LogLevel >= LogLevel.Error);
```
When setting the fileName parameter of a file target make sure that you are adding the sequence to it unless you don’t want to Split files by using the maxFileSize parameter otherwise the System will always determine the same name for the file and won’t split by size.

This is the previous example with a filename function that would never split by size.
```
services.AddSimpleLog(configuration =>
            {
                configuration.AddFileTarget(
                    condition: (c) => c.LogLevel < LogLevel.Error);                

                configuration.AddFileTarget(
                    fileName: (f) => "error.log", //never will be split
                    maxFileSize: 0,
                    condition: (c) => c.LogLevel >= LogLevel.Error);
            });
```
You can also use other parameters to split the file like the current date or even organize your files in folders by log level as shown in the next example.
```
services.AddSimpleLog(configuration =>
{
    configuration.AddFileTarget(
            fileName: (fn) => $"{fn.LogLevel}\\{DateTime.Now.ToString("yyyy-MM-dd")}_{fn.Sequence}.log");
});
```
# Using the logger

SimpleLog uses Microsoft.Logging interfaces and the extension will add an ILogger implementation to your services container.