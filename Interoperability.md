[tera-proxy](https://github.com/meishuu/tera-proxy) has support for connecting through Alkahest, allowing you to run both proxies at the same time. This is useful if you'd like to use plugins/scripts for both.

To set this up, you'll need to make some changes to your configuration files for both proxies. In Alkahest's `alkahest-server.exe.config`, you'll need to change these values:

* `enableSls`: Set this to `false`. When running both proxies, tera-proxy will be taking care of the server list proxy.
* `gameAddress`: Change this to some unused IP address where Alkahest will listen for tera-proxy's connections. For example, you can set it to `127.0.1.2`.
* `adjustHostsFile` and `adjustNetworkShell`: Set these to `false` since tera-proxy will take care of this.

In tera-proxy's configuration file (e.g. `config.yml`), you'll need to change the `regions` entry to look like this:

```yaml
regions:
  NA:
    servers:
      all:
        connectHost: 127.0.1.2
        connectPort: listenPort
```

You'll need to do this for every region under `regions` that you plan to play on. You should set `connectHost` should be set to whatever IP address you used for `gameAddress` above.

This will instruct tera-proxy to connect to Alkahest's game proxies instead of connecting directly to the official servers. Since Alkahest and tera-proxy use the same port allocation scheme, you shouldn't need to change anything in that regard.

Once you've configured everything, run Alkahest **first**, then tera-proxy. You should now be able to log in.