Scripting is the recommended way of extending Alkahest. This is a quick guide to getting started with scripting in C#, using an example script package called `simple_test`. Replace that name (and other related names under the Conventions section below) with whatever is appropriate.

# Conventions

* GitHub repository name: `alkahest-simple-test`
* Script package directory: `simple_test`
* Script namespace: `Alkahest.Scripts.SimpleTest`
* Script class name: `SimpleTestScript`

# Setup

1. Navigate to the `Packages` directory in your Alkahest directory.
2. Create a directory called `simple_test` and open it.
3. Create a file called `Main.cs`.

# Basic Structure

Your `Main.cs` should look like this:

```csharp
using Alkahest.Plugins.CSharp;

namespace Alkahest.Scripts.SimpleTest
{
    public static class SimpleTestScript
    {
        public static void __Start__(CSharpScriptContext context)
        {
            context.Log.Basic("Started simple_test script");
        }

        public static void __Stop__(CSharpScriptContext context)
        {
            context.Log.Basic("Stopped simple_test script");
        }
    }
}
```

You can have as many other C# files as you need, nested arbitrarily in sub-directories. `Main.cs` is special, however, as Alkahest will look for a class containing the `__Start__` and `__Stop__` methods in this file only. So, every script package must have this file at the very least.

`__Start__` is invoked when the proxy server is starting. This is where a script package should do its startup work such as loading configuration, registering packet handlers, adding commands, etc. `__Stop__` is invoked when the proxy server is stopping. Here, a script package should clean up any resources it acquired in `__Start__`.

The `context` parameter provides core functionality used by most script packages:

* Access to a list of proxy server objects, one for each official server, via the `Proxies` property.
* Packet handler registration via the `Dispatch` property.
* Logging via the `Log` property (which should be used instead of normal console I/O).
* Data center access via the `Data` property, which has full support for [LINQ](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq).
* Management of configuration data in a `config.<region>.json` file (initially created from `config.json.default`) via the `LoadConfiguration` and `SaveConfiguration` methods, with support for simple migration between versions.
* Registration of in-game commands via the `AddCommand` and `RemoveCommand` methods. For example, a command registered as `foo` can be invoked as `/!foo` or `/@foo` in the game, and can optionally receive arguments which the handler can parse.
* Displaying formatted/colored in-game system messages via the `Message` method.

# Debugging

If an exception occurs in a script package, whether during startup/shutdown or in a packet/command handler, Alkahest will catch it and print it to the log. This is usually enough to get an idea of what went wrong. In some cases, though, you may want to inspect the state of your code more closely with a debugger.

To do this, simply attach a debugger (e.g. Visual Studio) to the Alkahest process. When Alkahest detects the presence of a debugger, it will let these exceptions bubble up so the debugger can catch them and suspend the process. You can also insert explicit calls to [`System.Diagnostics.Debugger.Break()`](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.debugger.break?view=netframework-4.7.2) in your code in order to break into the debugger.

# Packaging

If you want to distribute your script package via the Alkahest package registry, you will need to do a few extra steps.

First, your script package must contain a `package.json` file. For the example above, it would look like this:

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

* You will need to list all C# files in your script package within the `files` array.
* `contributors` should contain at least your own GitHub username.
* `version` should be bumped whenever you want to indicate to users that their `update` command should fetch files anew.
* `assets` is optional. It specifies which kinds of assets the package requires, if any.

You will also want to add a `.gitignore` file looking like this:

```
/config.*.json
/manifest.json
```

(Alkahest adds `manifest.json` to keep track of installed package files. `config.<region>.json` files are created if your script package saves configuration data. You do not want these in Git.)

To ensure consistent line endings, you can also add a `.gitattributes` file looking like this:

```
* text
```

You should also add `README.md` and `LICENSE.md` files for your script package. Which license you use is up to you, but I would recommend the [ISC License](https://spdx.org/licenses/ISC.html).

You can now commit and push everything in your script package to a GitHub repository called `alkahest-simple-test`.

Next, you need to add your package to the [Alkahest package registry](https://github.com/tera-alkahest/alkahest-registry). You do this by forking the repository, editing `manifest.json` with an entry for your package, and sending a pull request.

The entry should look like this:

```json
    {
        "name": "simple_test",
        "description": "A simple test script package.",
        "license": "ISC",
        "owner": "your-username",
        "repository": "alkahest-simple-test"
    }
```

* If you decided on a different license, replace `ISC` with the [SPDX identifier](https://spdx.org/licenses) of that license.
* `owner` and `repository` together should point to the GitHub repository you pushed your script package to.

Once your pull request is merged, you will be able to use Alkahest's package management commands (such as `install` and `update`) to work with it.

# See Also

* [README.md for the `csharp` plugin](https://github.com/tera-alkahest/alkahest/blob/master/Alkahest.Plugins.CSharp/README.md)
* [The `example` package (works as a GitHub template)](https://github.com/tera-alkahest/alkahest-example)