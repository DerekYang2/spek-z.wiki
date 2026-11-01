# Using the libraries

The libraries are separate from the standalone app. You can use them without installing Spek-Z.

| Package | Choose it when |
| --- | --- |
| [Spek.NET](https://www.nuget.org/packages/Spek.NET) | You need decoded audio metadata, FFT analysis, spectrogram values or pixels without a UI. |
| [Spek.NET.WinUI](https://www.nuget.org/packages/Spek.NET.WinUI) | You want an interactive spectrogram in a WinUI 3 app, or Win2D-based PNG export. |

`Spek.NET.WinUI` depends on `Spek.NET`; you do not need to add both packages manually.

## Versions and requirements

The examples here use stable `0.2.0`.

- Spek.NET targets .NET 10 and has no UI dependency.
- Spek.NET.WinUI targets Windows and needs a .NET 10 WinUI 3 app built for x64 or ARM64. Its package references Windows App SDK 2.5.1 and Win2D 1.4.0.
- Both packages run FFmpeg as a separate process. Neither package includes it.

`0.3.0-preview.1` is also published on NuGet. Its detailed FFT engine is optional and explained in [FFT settings](FFT-settings). The source-build minimap and split readout APIs were added after that preview and are not available in either published version.

## Install

For the analysis engine:

```powershell
dotnet add package Spek.NET --version 0.2.0
```

For a WinUI 3 application:

```powershell
dotnet add package Spek.NET.WinUI --version 0.2.0
```

Run the command in your consuming project's folder.

## Supply FFmpeg

Pass the FFmpeg executable's path to `new Ffmpeg(...)` or set `SpekView.FfmpegPath` before opening a file. Otherwise the control searches `PATH`.

The repository's [Get-Ffmpeg.ps1](https://github.com/DerekYang2/spek-z/blob/main/scripts/Get-Ffmpeg.ps1) downloads the audio-only Windows build used by Spek-Z. A consuming application can bundle a compatible build instead, with its applicable license notices.

The app's settings-based FFmpeg search is separate from library behavior. Installing Spek-Z does not configure FFmpeg for another application.

## Start here

- [Spek.NET](Spek.NET) explains analysis and reading the output.
- [Spek.NET.WinUI](Spek.NET.WinUI) explains hosting the control and exporting PNGs.

## License

Both packages are GPL-3.0-only, not MIT or LGPL. Review the GPL's requirements for the application you plan to distribute. Public source code alone is not a substitute for checking all distribution obligations.

[Project license](https://github.com/DerekYang2/spek-z/blob/main/LICENSE)
