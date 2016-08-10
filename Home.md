### CSharp

```csharp

var config = SandboxConfig.FromCurrentDomain();

var sandbox = new Sandbox(config);

var writer = sandbox.CreateInstance<StreamWriter>(@"C:\Temp\app.config");

```