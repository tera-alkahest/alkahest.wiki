Plugins are an alternative to [[script packages|Script Development]] for extending Alkahest. A plugin is a compiled .NET assembly. There are pros and cons to using plugins instead of scripting.

Pros:

* You can use any .NET programming language (C#, F#, etc).
* Compilation is done ahead of time, making startup time faster.
* Compiler diagnostics are available before running Alkahest.
* You have full control over compiler options.
* Arbitrary third-party .NET assemblies can be referenced (e.g. via NuGet).
* Native compilation (e.g. `Ngen.exe`) is a possibility.

Cons:

* The Alkahest package registry does not support distribution of plugins.
* Users will not be able to easily see or modify the source code.
* Sharing code between plugins is more difficult than with scripting.

In general, it is recommended to use scripting wherever possible.

This is a quick guide to getting started with plugin development in C#, using an example plugin called `simple-test`.

# Conventions

* GitHub repository name: `alkahest-simple-test`
* Project name and namespace: `Alkahest.Plugins.SimpleTest`
* Assembly name: `alkahest-simple-test.dll`
* Plugin class name: `SimpleTestPlugin`
* `Alkahest.Core.Plugins.IPlugin.Name` property: `"simple-test"`

# Setup

1. Create a C# class library project targeting .NET Framework 4.7.2 called `Alkahest.Plugins.SimpleTest`.
2. Go to the project's properties and set the assembly name to `alkahest-simple-test`.
3. Add a reference to the [`Alkahest.Core` NuGet package](https://www.nuget.org/packages/Alkahest.Core).
4. Create a `SimpleTestPlugin.cs` file in your project.

# Basic Structure

Your `SimpleTestPlugin.cs` file should look like this:

```csharp
using Alkahest.Core.Logging;
using Alkahest.Core.Net.Game;
using Alkahest.Core.Plugins;

namespace Alkahest.Plugins.SimpleTest
{
    public sealed class SimpleTestPlugin : IPlugin
    {
        public string Name { get; } = "simple-test";

        static readonly Log _log = new Log(typeof(SimpleTestPlugin));

        readonly PluginContext _context;

        SimpleTestPlugin(PluginContext context)
        {
            _context = context;
        }

        public void Start()
        {
            _log.Basic("Simple test plugin started");
        }

        public void Stop()
        {
            _log.Basic("Simple test plugin stopped");
        }
    }
}
```

You do not need to register your plugin class anywhere; simply implementing `Alkahest.Core.Plugins.IPlugin` and adding a constructor taking an `Alkahest.Core.Plugins.PluginContext` parameter is enough for Alkahest to find and instantiate your plugin class. The `context` parameter provides functionality such as data center access and a list of server proxy (`Alkahest.Core.Net.Game.GameProxy`) instances, each corresponding to an official server. For example, on EU, you would get 4 instances - one for each of Killian, Mystel, Seren, and Yurian. You can register packet handlers through the methods on the `Processor` property of each instance.

`Start` is invoked when the proxy server is starting. This is where a plugin should do its startup work; do not perform significant work in the constructor as a plugin will be instantiated even if it is disabled.

`Stop` is invoked when the proxy server is stopping. Here, a plugin should clean up any resources it acquired in `Start`.

The `_log` field is used for logging rather than sending messages directly to the console or a file. These objects should be instantiated on a per-class basis, not per-object, and so should be `private static readonly`.

# Workflow

After compiling the plugin, copy `alkahest-simple-test.dll` into the `Plugins` sub-directory in your Alkahest directory. Start Alkahest and your plugin should be loaded.

# Debugging

Unlike in script packages, exceptions that occur during startup/shutdown of a plugin will *not* be caught by Alkahest; instead, they will cause the whole proxy server to terminate. This is intentional: Plugins are held to a higher standard of correctness than script packages. Exceptions that occur in packet handlers are treated the same as in script packages, however.

To debug a plugin, simply attach a debugger (e.g. Visual Studio) to the Alkahest process. When Alkahest detects the presence of a debugger, it will let all exceptions bubble up so the debugger can catch them and suspend the process. You can also set breakpoints in your plugin's code, or insert explicit calls to [`System.Diagnostics.Debugger.Break()`](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.debugger.break?view=netframework-4.7.2), in order to break into the debugger.