# Plugin.Glypher.FontAwesome5Free

- Download Fonts from https://fontawesome.com/

## .NET Standard Projest

- Reference `Plugin.Glypher.FontAwesome5Free` [![NuGet](https://img.shields.io/nuget/v/Plugin.Glypher.FontAwesome5Free.svg?label=NuGet)](https://www.nuget.org/packages/Plugin.Glypher.FontAwesome5Free/)

```csharp
public partial class App : Application
    {
        public App()
        {
            InitializeComponent();

            GlyphRegister.Current.Init(typeof(GlyphList));

            MainPage = new NavigationPage(new MainPage());
        }
    }
```

## Android Project

- Add fonts to `Assets` folder, font names must be "Font Awesome 5 Brands-Regular-400.otf", "Font Awesome 5 Free-Regular-400.otf" and "Font Awesome 5 Free-Solid-900.otf"

## iOS Project

- Add fonts to `Resources` folder, font names must be "Font Awesome 5 Brands-Regular-400.otf", "Font Awesome 5 Free-Regular-400.otf" and "Font Awesome 5 Free-Solid-900.otf"

- Modify `Info.plist` by add below code.

```XML
<key>UIAppFonts</key>
<array>
  <string>Font Awesome 5 Brands-Regular-400.otf</string>
  <string>Font Awesome 5 Free-Regular-400.otf</string>
  <string>Font Awesome 5 Free-Solid-900.otf</string>
</array>
```

[[https://github.com/thudugala/Plugin.Glypher/blob/master/screenshots/fontMap.png|alt=font map]]