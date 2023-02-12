# DESrv configuration guide

If you want to change configuration parameters for DESrv, there are three ways:
  * Run `DESrv --config` and follow messages in console to perform configuration.
  * Delete the `config.json` file and then run `DESrv` (same effect as in way above).
  * Edit `config.json` directly

All values in this file is overridable on start. Just pass command line argument with same name as field name in config. In example:

```jsonc
// config file 
{
  "logLevel": 0, // debug
  "ipAddress": "127.0.0.1",
  // other config params
}
```

```batch
:: in Windows cmd :: 4 is "warn"
des-run --c:loglevel:4
```

In this example loglevel will be overriden for this run of server but IP address will stay 127.0.0.1.

## List of available `config.json` params
| ↘  | Param               | Type            | Required? | Default value        | Description                                                                                                                 |
| -- | ------------------- | --------------- | --------- | -------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| 🌐 | locale              | string          | no        | en-US/system culture | Current DESrv locale. Depending on it, you can see translated texts in logs.                                                |
| 🔂 | autoCheckUpdates    | bool            | no        | true                 | Is DESrv need to check for new updates.                                                                                     |
| 🔁 | autoUpdate          | bool            | no        | false                | Is DESrv need to automatically install new updates.                                                                         |
| ✉  | ipAddress           | string          | yes       | 127.0.0.1            | Default host IP to bind it to sockets.                                                                                      |
| 📋 | logLevel            | int             | yes       | 0 ()                 | DESrv logger level.                                                                                                         |
| 📟 | useConsoleLogging   | bool            | no        | true                 | Is DESrv logger uses console to display logs.                                                                               |
| 📃 | useFileLogging      | bool            | false     | true                 | Is DESrv logger uses `.log` files to display logs.                                                                          |
| ⌨  | simConsoleKeys      | {string:string} | no        | *as in your console* | Keys to control simulatenous console input.                                                                                 |
| 🔒 | preferSecure        | bool            | no        | false                | Prefers all sockets to use secured connection (in example HTTPS instead of HTTP, WSS instead of standard Websockets, etc.). |
| 📂 | extensionsDir       | string          | yes       | ./extensions         | Path to directory where is all extensions stored.                                                                           |
| 🔎 | extensionsFindDepth | int             | no        | 2                    | How deeply will extensions in subfolders be searched.                                                                       |
| ✅  | extensionsWhitelist | string[]        | no        | []                   | Indicates which extensions is allowed to load.                                                                              |
| 📥 | mainExtension       | string          | yes       | DESrvInternal        | ID of extension what will capture DESrv's stdio.                                                                            |
| 🔁 | sharedLibsDir       | strng           | yes       | ./libs-shared        | Path to directory with shared libraries and packages.                                                                       |
| 🔍 | sharedLibsFindDepth | int             | no        | 2                    | How deeply will shared libraries and packages in subfolders be searched.                                                    |
| 🗄 | staticResourcesDir  | string          | yes       | ./static-rsrc        | Path to directory with shared static resources.                                                                             |