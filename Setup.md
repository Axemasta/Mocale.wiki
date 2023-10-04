# Install

The following packages are available on NuGet:

| Package                                                                                    | NuGet                                                                                                                                                                  |
|--------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Mocale](https://www.nuget.org/packages/Mocale/)                                           | [![Mocale NuGet Shield](https://img.shields.io/nuget/v/mocale)](https://www.nuget.org/packages/Mocale/)                                                                |
| [Mocale.Cache.SQLite](https://www.nuget.org/packages/Mocale.Cache.SQLite/)                 | [![Mocale.Cache.SQLite NuGet Shield](https://img.shields.io/nuget/v/mocale.cache.sqlite)](https://www.nuget.org/packages/Mocale.Cache.SQLite/)                         |
| [Mocale.Providers.Azure.Blob](https://www.nuget.org/packages/Mocale.Providers.Azure.Blob/) | [![Mocale.Providers.Azure.Blob NuGet Shield](https://img.shields.io/nuget/v/mocale.providers.azure.blob)](https://www.nuget.org/packages/Mocale.Providers.Azure.Blob/) |
| [Mocale.Providers.GitHub.Raw](https://www.nuget.org/packages/Mocale.Providers.Github.Raw/) | [![Mocale.Providers.GitHub.Raw NuGet Shield](https://img.shields.io/nuget/v/mocale.providers.github.raw)](https://www.nuget.org/packages/Mocale.Providers.Github.Raw/) |
| [Mocale.SourceGenerators](https://www.nuget.org/packages/Mocale.SourceGenerators/)         | [![Mocale.SourceGenerators NuGet Shield](https://img.shields.io/nuget/v/mocale.sourcegenerators)](https://www.nuget.org/packages/Mocale.SourceGenerators/)             |

The following packages **MUST** be installed:
- [Mocale](https://www.nuget.org/packages/Mocale/)
- [Mocale.Cache.SQLite](https://www.nuget.org/packages/Mocale.Cache.SQLite/)   

Currently there is only 1 cache provider and there is no default in memory cache provider therefore the sqlite cache is mandatory.

It is recommended to install the [Mocale.SourceGenerators](https://www.nuget.org/packages/Mocale.SourceGenerators/) package if you are using Json resources.

If you want to use the external provider functionality, install the corresponding package for your external storage solution.

# Host Builder

Use the host builder extension in your `MauiProgram.cs`:
```csharp
var builder = MauiApp.CreateBuilder();
builder
    .UseMauiApp<App>()
    .UseMocale(mocale =>
    {
        
    }
```

# Configure MocaleBuilder

The host builder extension provides a `MocaleBuilder` which can be used to configure the library. There are a number of builder extensions which you can call, depending on the features you wish to use some setup calls are mandatory.

## WithConfiguration

This is the general config for Mocale, the following properties are available:

### DefaultCulture

The culture to treat as the default, this value will be used when your Maui app loads and will be displayed in the app until this locale is changed in code.

### ShowMissingKeys

Whether translation keys should be displayed in the app when the corresponding value could not be found.

```csharp
var translation = translationManager.Translate("ThisKeyDoesntExist");

// translation = "$ThisKeyDoesntExist";
```

| Value | Returns                                                           |
|-------|-------------------------------------------------------------------|
| true  | translation key, formatted with [NotFoundSymbol](#NotFoundSymbol) |
| false | empty string                                                      |

### NotFoundSymbol

If [ShowMissingKeys](#ShowMissingKeys) is `true`, this value will be used to format the missing key

```csharp
// NotFoundSymbol = "££"

var translation = translationManager.Translate("ThisKeyDoesntExist");

// translation = "££ThisKeyDoesntExist££";
```

### UseExternalProvider

Whether to use an external localization provider. This value defaults to `true` and Mocale expects you to install and configure an external provider. If you don't wish to use this functionality, set this value to `false` and only the local provider will be used.

### SaveCultureChanged

When the localization culture changes, whether this change should be persisted.

| Value | Returns                                                                              |
|-------|--------------------------------------------------------------------------------------|
| true  | When locales change, this value is saved & subsequent sessions will use this culture |
| false | The default culture is always loaded at app startup                                  |

## UseEmbeddedResources (Local Json Provider)

This method registers the local localization provider for Json files.
> If you are using local json files, install the [source generator](https://www.nuget.org/packages/Mocale.SourceGenerators/)  so that translation keys are source generated.

The embedded resource provider scans for json files in your app assembly registered as `EmbeddedResource`. The recommended folder for these files is within the Maui `Resources` folder, by default the subfolder `Locales` is used, this can be configured.

It is recommended to add the following csproj `ItemGroup`:
```xml
<ItemGroup>
    <EmbeddedResource Include="Resources\Locales\*.json" />
</ItemGroup>
```

Files in this directory should be named according to their language & regions [ISO 639-1](https://en.wikipedia.org/wiki/ISO_639-1) language codes:

For example:
- `en-GB.json`
- `en-US.json`
- `fr-FR.json`

![image](https://github.com/Axemasta/Mocale/assets/33064621/03061703-39c5-4228-8dd2-669ffede9590)

## UseAppResources (Local Resx Provider)

This method registers the local localization provider for Resx files.

TODO