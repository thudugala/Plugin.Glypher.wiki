
# Plugin.Glypher.FontAwesome5Pro

- Download Fonts from https://fontawesome.com/

## .NET Standard Projest

- Reference `Plugin.Glypher.FontAwesome5Pro` [![NuGet](https://img.shields.io/nuget/v/Plugin.Glypher.FontAwesome5Pro.svg?label=NuGet)](https://www.nuget.org/packages/Plugin.Glypher.FontAwesome5Pro/)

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

- Add fonts to `Assets` folder, font names must be "Font Awesome 5 Brands-Regular-400.otf", "Font Awesome 5 Pro-Light-300.otf", "Font Awesome 5 Pro-Regular-400.otf", "Font Awesome 5 Pro-Solid-900.otf"

## iOS Project

- Add fonts to `Resources` folder, font names must be "Font Awesome 5 Brands-Regular-400.otf", "Font Awesome 5 Pro-Light-300.otf", "Font Awesome 5 Pro-Regular-400.otf", "Font Awesome 5 Pro-Solid-900.otf"

- Modify `Info.plist` by add below code.

```XML
<key>UIAppFonts</key>
<array>
  <string>Font Awesome 5 Brands-Regular-400.otf</string>
  <string>Font Awesome 5 Pro-Light-300.otf</string>
  <string>Font Awesome 5 Pro-Regular-400.otf</string>
  <string>Font Awesome 5 Pro-Solid-900.otf</string>
</array>
```

[[https://github.com/thudugala/Plugin.Glypher/blob/master/screenshots/fontMap.png|alt=font map]]