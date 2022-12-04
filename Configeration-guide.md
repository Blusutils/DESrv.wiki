# DESrv configuration guide

If you want to change configuration parameters for DESrv, there are three ways:
  * Run `des-config` and follow messages in console to perform configuration.
  * Delete the `config.json` file and then run `des-run` (same effect as in way above).
  * Edit `config.json` directly

All values in this file is overridable on server run. Just pass command line argument with same name as field name in config. In example:

```jsonc
// config file 
{
  "loglevel": "debug",
  "ipaddress": "127.0.0.1",
  // other config params
}
```

```batch
:: in Windows cmd
des-run --loglevel warn
```

In this example loglevel will be overriden for this run of server but IP address will stay 127.0.0.1.

## List of available `config.json` params
| Param name         | Type                   | Is required? | Default value   | Added in version | Description                                                                                      |
|--------------------|------------------------|--------------|-----------------|------------------|--------------------------------------------------------------------------------------------------|
| ipaddress          | string                 | no           | 127.0.0.1       | 1.0.0            | Default host IP to bind it to sockets.                                                           |
| loglevel           | int                    | no           | 0               | 1.0.0            | DESCEndLib logger level.                                                                         |
| randommode         | string                 | no           | dotnet          | 1.2.0            | Sets random integers generator (`dotnet`, `cpp`, `randomorg`, `lava` or any other from plugins). |
| prefersecure       | bool                   | no           | false           | not implemented  | Prefers all sockets to use secured connection (in example WSS instead standard Websockets).      |
| sequredchannel     | bool                   | no           | false           | not implemented  | Enables "SequredChannel" feature (only for Plugins and Add-ons that supports it).                |
| extensionsToLoad   | array<string>          | no           | []              | 1.3.2            | Indicates which extensions will need to be loaded.                                               |
| extensionsSettings | object<string,dynamic> | yes          | {}              | not implemented  | Contains settings for extensions.                                                                |
| mainExtension      | string                 | no           | "DESrvInternal" | 1.4.0            | ID of extension what will capture DESrv's stdio.                                                 |