# Plugin.Glypher.WeatherIcons

- Download Fonts from https://erikflowers.github.io/weather-icons/

## .NET Standard Projest

- Reference `Plugin.Glypher.WeatherIcons` [![NuGet](https://img.shields.io/nuget/v/Plugin.Glypher.WeatherIcons.svg?label=NuGet)](https://www.nuget.org/packages/Plugin.Glypher.WeatherIcons/)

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

- Add fonts to `Assets` folder, font name must be "weathericons-regular-webfont.ttf"

## iOS Project

- Add fonts to `Resources` folder, font name must be "weathericons-regular-webfont.ttf"

- Modify `Info.plist` by add below code.

```XML
<key>UIAppFonts</key>
<array>
  <string>weathericons-regular-webfont.ttf</string>
</array>
```
[[https://github.com/thudugala/Plugin.Glypher/blob/master/screenshots/fontMap.png|alt=font map]]