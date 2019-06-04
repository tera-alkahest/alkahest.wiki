Scripting is the recommended way of extending Alkahest. Currently, with the default plugins shipping with Alkahest, you can write scripts in either C# or Python.

This is a quick guide to getting started with scripting in either language, using an example script package called `simple_test`. Replace that name (and other related names under the Conventions section(s) below) with whatever is appropriate.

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
using Alkahest.Plugins.CSharp;

namespace Alkahest.Scripts.Example
{
    public static class ExampleScript
    {
        public static void __Start__(CSharpScriptContext context, GameProxy[] proxies)
        {
            context.Log.Basic("Started simple_test script");
        }

        public static void __Stop__(CSharpScriptContext context, GameProxy[] proxies)
        {
            context.Log.Basic("Stopped simple_test script");
        }
    }
}
```

You can have as many other C# files as you need, nested arbitrarily in sub-directories. `Main.cs` is special, however, as Alkahest will look for a class containing the `__Start__` and `__Stop__` methods in this file only. So, every script package must have this file at the very least.

`__Start__` is invoked when the proxy server is starting.

The `context` parameter provides functionality such as data center access and logging via the `Data` and `Log` properties, respectively. Logging from script packages should always go through the context object rather than normal console I/O.

The `proxies` parameter contains a list of proxy server objects corresponding to the official game servers. For example, on EU, you would get 4 objects - one for each of Killian, Mystel, Seren, and Yurian. You can register packet handlers through the methods on the `Processor` property of each instance.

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
def __start__(context, proxies):
    log.Basic("Started simple_test script")

def __stop__(context, proxies):
    log.Basic("Stopped simple_test script")
```

You can have as many other Python files as you need, nested arbitrarily in sub-directories. `__init__.py` is special, however, as Alkahest will look for the `__start__` and `__stop__` functions in this file only. So, every script package must have this file at the very least.

The `__start__` and `__stop__` functions serve the same purpose as the `__Start__` and `__Stop__` methods in C# script packages (see above).

# Debugging

If an exception occurs in a script package, whether during startup/shutdown or in a packet handler, Alkahest will catch it and print it to the log. This is usually enough to get an idea of what went wrong. In some cases, though, you may want to inspect the state of your code more closely with a debugger.

To do this, simply attach a debugger (e.g. Visual Studio) to the Alkahest process. When Alkahest detects the presence of a debugger, it will let these exceptions bubble up so the debugger can catch them and suspend the process. You can also insert explicit calls to [`System.Diagnostics.Debugger.Break()`](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.debugger.break?view=netframework-4.7.2) in your code in order to break into the debugger.

# Packaging

If you want to distribute your script package via the Alkahest package registry, you will need to do a few extra steps.

First, your script package must contain a `package.json` file. For the examples above, it would look like this:

```json
{
    "version": "1.0.0",
    "contributors": [
        "your-username",
        "maybe-some-other-username"
    ],
    "files": [
        "LICENSE.md",
        "Main.cs",
        "README.md"
    ],
    "assets": [
        "datacenter"
    ]
}
```

* Replace `Main.cs` with `__init__.py` for Python script packages.
* You will need to list all C#/Python files in your script package within the `files` array.
* `contributors` should contain at least your own GitHub username.
* `version` should be bumped whenever you want to indicate to users that their `update` command should fetch files anew.
* `assets` is optional. It specifies which kinds of assets the package requires, if any.

You will also want to add a `.gitignore` file looking like this:

```
/manifest.json
```

(Alkahest adds `manifest.json` to keep track of installed package files. You do not want this in Git.)

You should also add `README.md` and `LICENSE.md` files for your script package. Which license you use is up to you, but I would recommend the [ISC License](https://spdx.org/licenses/ISC.html).

You can now commit and push everything in your script package to a GitHub repository called `alkahest-simple-test`.

Next, you need to add your package to the [Alkahest package registry](https://github.com/tera-alkahest/alkahest-registry). You do this by forking the repository, editing `manifest.json` with an entry for your package, and sending a pull request.

The entry should look like this:

```json
    {
        "kind": "csharp",
        "name": "simple_test",
        "description": "A simple test script package.",
        "license": "ISC",
        "owner": "your-username",
        "repository": "alkahest-simple-test"
    }
```

* Replace `csharp` with `python` for Python script packages.
* If you decided on a different license, replace `ISC` with the [SPDX identifier](https://spdx.org/licenses/) of that license.
* `owner` and `repository` together should point to the GitHub repository you pushed your script package to.

Once your pull request is merged, you will be able to use Alkahest's package management commands (such as `install` and `update`) to work with it.

# See Also

* [README.md for the `csharp` plugin](https://github.com/tera-alkahest/alkahest/blob/master/Alkahest.Plugins.CSharp/README.md)
* [README.md for the `python` plugin](https://github.com/tera-alkahest/alkahest/blob/master/Alkahest.Plugins.Python/README.md)
* [The `csharp_example` package](https://github.com/tera-alkahest/alkahest-csharp-example)
* [The `python_example` package](https://github.com/tera-alkahest/alkahest-python-example)