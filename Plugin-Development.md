This is a quick guide to getting started with Alkahest plugin development in C# or Python. In both examples, the plugin will be called `simple-test`.

# C#

## Conventions

* GitHub repository name: `alkahest-simple-test`
* Project name and namespace: `Alkahest.Plugins.SimpleTest`
* Assembly name: `alkahest-simple-test.dll`
* Plugin class name: `SimpleTestPlugin`
* `IPlugin.Name` property: `"simple-test"`

## Setup

1. Create a `SimpleTestPlugin` C# class library project targeting the .NET Framework.
2. Add a reference to the [`Alkahest.Core` NuGet package](https://www.nuget.org/packages/Alkahest.Core).
3. Go to the project's properties and set the assembly name to `simple-test`.
4. Create a `SimpleTestPlugin.cs` file in your project.

## Basic Structure

Your `SimpleTestPlugin.cs` file should look like this:

```csharp
using Alkahest.Core.Logging;
using Alkahest.Core.Net;
using Alkahest.Core.Plugins;

namespace SimpleTestPlugin
{
    public sealed class SimpleTestPlugin : IPlugin
    {
        public string Name { get; } = "simple-test";

        static readonly Log _log = new Log(typeof(SimpleTestPlugin));

        public void Start(GameProxy[] proxies)
        {
            _log.Basic("Simple test plugin started");
        }

        public void Stop(GameProxy[] proxies)
        {
            _log.Basic("Simple test plugin stopped");
        }
    }
}
```

You don't need to register your plugin class anywhere. Simply by implementing `IPlugin`, Alkahest will be able to find and instantiate your plugin class. Note that if you add a constructor to your plugin class, it must have an empty parameter list.

`Start` and `Stop` are invoked by Alkahest when the server is started and stopped, respectively. `proxies` is an array of `GameProxy` instances, one per game server (e.g. on EU, you'd get four objects - one for each of Killian, Mystel, Seren, and Yurian). You can register packet handlers via each instance's `GameProxy.Processor` property.

The `_log` variable is used for logging rather than sending messages directly to the console or a file. These objects should be instantiated on a per-class basis, not per-object, and so should be `private static readonly`.

## Workflow

After compiling the plugin, copy `alkahest-simple-test.dll` into the `Plugins` directory. You will currently need to restart Alkahest for the new version of the plugin to be loaded.

If an exception occurs in a packet handler and no debugger is attached, Alkahest will print the exception and keep going. If you want to debug the exception, run Alkahest under a debugger; in this case, Alkahest will just let the exception bubble up so the debugger catches it.

# Python

## Conventions

* GitHub repository name: `alkahest-simple-test`
* Package directory name: `simple-test`

## Setup

1. Create a directory for your script package in the `Python` directory
2. Create an `__init__.py` file in your script package directory.

## Basic Structure

Your `__init__.py` should contain, at minimum, these functions:

```python
def __start__(proxies):
    __log__.Basic("Started simple-test script")

def __stop__(proxies):
    __log__.Basic("Stopped simple-test script")
```

These are special functions that correspond to the `IPlugin.Start` and `IPlugin.Stop` methods, respectively, and are invoked by the Python plugin when your script package is loaded.

In Python scripts, `__log__` is a special variable that refers to a `Log` instance configured specifically for your script package. All logging must be done through this object; writing output to the console will not work.

Python scripts can import anything from [`Alkahest.Core`](https://github.com/alexrp/alkahest/tree/master/Alkahest.Core). For example, you can do:

```python
from Alkahest.Core.Net.Protocol.Packets import *

def __start__(proxies):
    for proc in map(lambda x: x.Processor, proxies):
        proc.AddHandler[CCheckVersionPacket](_handle_check_version)

def __stop__(proxies):
    for proc in map(lambda x: x.Processor, proxies):
        proc.RemoveHandler[CCheckVersionPacket](_handle_check_version)

def _handle_check_version(client, direction, packet):
    for ver in packet.VersionValues:
        __log__.Info("Client reported version: {0}", ver.Value)

    return True
```

## Workflow

Since Python is a dynamic programming language, you can just write your scripts directly in Alkahest's `Python` directory. You will currently need to restart Alkahest for script changes to take effect.