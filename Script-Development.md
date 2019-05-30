Scripting is the recommended way of extending Alkahest. Currently, you can write scripts in either C# or Python.

This is a quick guide to getting started with scripting in either language, using an example script package called `simple_test`.

# C#

## Conventions

* GitHub repository name: `alkahest-simple-test`
* Script package directory: `simple_test`
* Script namespace: `Alkahest.Scripts.SimpleTest`
* Script class name: `SimpleTestScript`

## Setup

1. Navigate to the `CSharp` directory in your Alkahest directory.
2. Create a directory called `simple_test` and open it.
3. Create a file called `Main.cs`.

## Basic Structure

Your `Main.cs` should look like this:

```csharp
using Alkahest.Core.Logging;
using Alkahest.Core.Net.Game;

namespace Alkahest.Scripts.Example
{
    public static class ExampleScript
    {
        public static void __Start__(GameProxy[] proxies, Log log)
        {
            _log.Basic("Started simple_test script");
        }

        public static void __Stop__(GameProxy[] proxies, Log log)
        {
            log.Basic("Stopped simple_test script");
        }
    }
}
```

You can have as many other C# files as you need, nested arbitrarily in sub-directories. `Main.cs` is special, however, as Alkahest will look for a class containing the `__Start__` and `__Stop__` methods in this file only. So, every script package must have this file at the very least.

`__Start__` is invoked when the proxy server is starting. The `proxies` parameter contains a list of proxy server instances corresponding to the official game servers. For example, on EU, you would get 4 instances - one for each of Killian, Mystel, Seren, and Yurian. You can register packet handlers through the methods on the `Processor` property of each instance. The `log` parameter should be used for all logging in the script package, rather than relying on console I/O.

`__Stop__` is invoked when the proxy server is stopping. The parameters are the same as the ones passed to `__Start__`.

# Python

## Conventions

* GitHub repository name: `alkahest-simple-test`
* Script package directory: `simple_test`

## Setup

1. Navigate to the `Python` directory in your Alkahest directory.
2. Create a directory called `simple_test` and open it.
3. Create a file called `__init__.py`.

## Basic Structure

Your `__init__.py` should look like this:

```python
def __start__(proxies, log):
    log.Basic("Started simple_test script")

def __stop__(proxies, log):
    log.Basic("Stopped simple_test script")
```

You can have as many other Python files as you need, nested arbitrarily in sub-directories. `__init__.py` is special, however, as Alkahest will look for the `__start__` and `__stop__` functions in this file only. So, every script package must have this file at the very least.

The `__start__` and `__stop__` functions serve the same purpose as the `__Start__` and `__Stop__` methods in C# script packages (see above).

# Debugging

If an exception occurs in a script package, whether during startup/shutdown or in a packet handler, Alkahest will catch it and print it to the log. This is usually enough to get an idea of what went wrong. In some cases, though, you may want to inspect the state of your code more closely with a debugger.

To do this, simply attach a debugger (e.g. Visual Studio) to the Alkahest process. When Alkahest detects the presence of a debugger, it will let these exceptions bubble up so the debugger can catch them and suspend the process. You can also insert explicit calls to [`System.Diagnostics.Debugger.Break()`](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.debugger.break?view=netframework-4.7.2) in your code in order to break into the debugger.