# Getting started: Dependency Injection

Add a reference to CloudIO.Logging in your project.

Use services.AddCloudIOLogging extension to configure your log targets and other options related to CloudIO logging framework, like enabled log levels.

Add a using directive to CloudIO.Logging namespace if you cannot see the extension.

`public void ConfigureServices(IServiceCollection services)`
`{`
    `services.AddCloudIOLogging();`
`}`