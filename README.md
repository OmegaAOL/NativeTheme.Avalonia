# NativeTheme.Avalonia

Avalonia styles that paint common controls with the current Windows UxTheme visual style. Uncovered controls fall through to Avalonia's `SimpleTheme`.

<img width="1908" height="762" alt="image" src="https://github.com/user-attachments/assets/3107673d-5c81-4f71-8564-5532365c40c8" />

Constructing the theme also installs a DirectWrite/GDI compatibility patch so text metrics and hinting match the native Windows rendering used by the controls.

> Originally built for [Skymu](https://skymu.app).

> The GDI patch modifies COM v-tables at runtime. It is applied automatically when `NativeTheme` is constructed, before the theme reads system fonts and metrics.

## Install

```sh
dotnet add package NativeTheme.Avalonia
```

## Apply the theme in XAML

`NativeTheme` derives from `Avalonia.Styling.Styles` and has a parameterless constructor, so it can be used like any other Avalonia theme:

```xml
<Application
    x:Class="MyApp.App"
    xmlns="https://github.com/avaloniaui"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:native="clr-namespace:NativeTheme.Avalonia;assembly=NativeTheme.Avalonia">

    <Application.Styles>
        <native:NativeTheme />
    </Application.Styles>
</Application>
```

By default, `NativeTheme` adds `SimpleTheme` underneath itself as a fallback for controls it does not paint natively. If the application already has a base theme, disable the fallback:

```xml
<native:NativeTheme IncludeSimpleTheme="False" />
```

Colors, metrics, fonts, and control sizes are read from Windows when the theme is constructed. For that reason there is no static `.axaml` file to load with `StyleInclude`.

## Code usage

If you build styles in code, instantiate the theme directly:

```csharp
using NativeTheme.Avalonia;

Styles styles = new NativeTheme();
```

To omit the `SimpleTheme` fallback:

```csharp
Styles styles = new NativeTheme(includeSimpleTheme: false);
```

## GDI font patch

The patch is installed by the `NativeTheme` constructor, so no extra call in `Main` is required:

```csharp
var theme = new NativeTheme();
```

Explicit entry points remain available if you want the patch without creating the theme:

```csharp
using NativeTheme.Avalonia;

NativeTheme.InstallGdiPatch(); // same as GdiPatch.Install()
```

Both are idempotent, best-effort, and no-ops on non-Windows platforms. Installation failures are written to `Debug` rather than preventing the theme from loading. `GdiPatch.KeepKerning` is reserved for an optional shaped-buffer adjustment that is not installed by this package.

## Reacting to system theme changes

When the Windows visual style or DPI changes, clear the native bitmap cache and repaint:

```csharp
NativeTheme.Invalidate();
```

`ThemePart` controls subscribe to `NativeTheme.Changed` and repaint themselves automatically.

## Platform notes

The native control rendering requires Windows with an active visual style. On other platforms, the theme has no native styles to apply and the `SimpleTheme` fallback remains available.

## Build and pack

```sh
dotnet build NativeTheme.Avalonia.sln
dotnet pack src/NativeTheme.Avalonia/NativeTheme.Avalonia.csproj -c Release
```

The NuGet package is written to `src/NativeTheme.Avalonia/bin/Release`.

## License

MIT. See [LICENSE](LICENSE).
