Use the host builder extension in your `MauiProgram.cs`:
```csharp
var builder = MauiApp.CreateBuilder();
builder
    .UseMauiApp<App>()
    .UseMocale(mocale =>
    {
        
    }
```

This method will provide a `MocaleBuilder` which can be used to configure the library. There are a number of builder extensions which you can call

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