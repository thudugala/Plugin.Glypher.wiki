# Plugin.Glypher.WeatherIcons

- Download Fonts from https://erikflowers.github.io/weather-icons/

## .NET Standard Projest

- Reference `Plugin.Glypher.WeatherIcons` [![NuGet](https://img.shields.io/nuget/v/Plugin.Glypher.WeatherIcons.svg?label=NuGet)](https://www.nuget.org/packages/Plugin.Glypher.WeatherIcons/)
- Install this package into your shared project. There is no need to install it in your platform specific projects.

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        
        GlyphRegister.Current.Init(typeof(Plugin.Glypher.WeatherIcons.GlyphList));

        MainPage = new NavigationPage(new MainPage());
    }
}
```

## Android Project

- Add fonts to `Assets` folder, 
- Font name must be "weathericons-regular-webfont.ttf"
- You can change font name

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();

        var glyphFont = Plugin.Glypher.WeatherIcons.GlyphFont.Current;
        switch (Device.RuntimePlatform)
        {
            case Device.Android:
                WI = "font name.ttf#Weather Icons Regular";
                break;
        };
        GlyphRegister.Current.Init(typeof(Plugin.Glypher.WeatherIcons.GlyphList));

        MainPage = new NavigationPage(new MainPage());
    }
}
```

## iOS Project

- Add fonts to `Resources` folder, 
- Font name must be "weathericons-regular-webfont.ttf"
- Modify `Info.plist` by add below code.

```XML
<key>UIAppFonts</key>
<array>
  <string>weathericons-regular-webfont.ttf</string>
</array>
```
- You can change font name

```XML
<key>UIAppFonts</key>
<array>
  <string>font name.ttf</string>
</arra>
```

[[https://github.com/thudugala/Plugin.Glypher/blob/master/screenshots/fontMap.png|alt=font map]]