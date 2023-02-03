# Creating an Extension
DESrv supports plugin-like extensions. Here you can see an example for simple Plugin and Addon extensions.

## Prerequesties for all

* [.NET SDK 6.0](https://dotnet.microsoft.com/en-us/download)
* Visual Studio 2022 (17) (optioal, but recommended)

## Plugin: using template
0. Use [this](https://github.com/Blusutils/desrv-pdk-example) template repo through GitHub (optional and not required).
1. Clone template:
```powershell
# replace to link to your generated repo if you made it
git clone https://github.com/Blusutils/desrv-pdk-example.git
```
2. Replace reference to PDK from local DLL to downloaded with DESrv.
  2.1. Also you can add some references to libraries in `libs-shared` directory.
3. Edit project file, namecpace, class names, values of ID and so on in `des-pdk-example/Class1.cs`.
4. Write your plugin.
5. Build project from VS or CLI:
```powershell
dotnet build
```
6. Put out DLL to `extensions` directory.

## Plugin: from a scratch

1. Create `Class Library` project from VS or using CLI:
```powershell
mkdir MyPlugin && cd MyPlugin
dotnet new classlib
```

2. Add reference to PDK:
```powershell
dotnet add reference "./path/to/pdk/in/desrv/PDK.dll"
```
  2.1. Also you can add some references to libraries in `libs-shared` directory.

4. Paste following code to main .cs file (replace namecpace, class names and values of ID and so on). Don't forget to implement your plugin features too!
```csharp
using DESrv.PDK;
namespace DESPDKExamples1 {
    [PDKExtension]
    public class ExamplePlugin : AbstractPDKExtension {
        // Metadata of extension
        public override ExtensionMetadata Metadata { get; set; } = new() {
            // ID of extension. It mustn't contain spaces and special symbols (for example dots)
            ID = "ExamplePlugin",
            // Type of extension: 1 - plugin, 2 - addon, 3 - random provider
            ExtType = 1,
            // Readable name of extension
            Name = "Example Plugin",
            // Description for extension
            Description = "Just an example",
            // Author of extension
            Author = "Blusutils",
            // Version of extension
            Version = "0.1.0",
            // Version of DESrv what this extension supports
            DESVersion= "1.3.0",
            // Array of dependencies for extension
            //Dependencies = new string[] {},
            // ID of extension to which this extension refers (for addons)
            //Reference = ""
        };
        // Main method
        public override void Entrypoint() { Console.WriteLine("Hello DESrv!"); }
        // Event what calls when extension loads
        public override void Load() { }
        // Event what calls when extension unloads
        public override void Unload() { }
        // Load addon to this extension (for plugins)
        public override void LoadSubExtension(AbstractPDKExtension extension) { extension.Load(); }
    }
}
```

5. Build project from VS or CLI:
```powershell
dotnet build
```

6. Put out extension to `extensions` directory.