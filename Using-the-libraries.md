# Using the libraries

Spek-Z provides two libraries. You do not need to install the standalone app to use either one.

| Package | What your application gets |
| --- | --- |
| [Spek.NET](https://www.nuget.org/packages/Spek.NET) | Audio metadata, mono PCM decoding, FFT analysis, spectrogram values, pixel buffers and spectrum profiles. No UI dependency. |
| [Spek.NET.WinUI](https://www.nuget.org/packages/Spek.NET.WinUI) | The interactive `SpekView` control, a companion spectrum graph, Win2D rendering and PNG export. Depends on Spek.NET. |

## Choose a starting point

- For a service, command-line tool or custom renderer, start with [Spek.NET](Spek.NET).
- For an existing WinUI 3 application, start with [Spek.NET.WinUI](Spek.NET.WinUI).
- For method signatures, property defaults and behavior, use the [engine API reference](Spek.NET-api) or [WinUI API reference](Spek.NET.WinUI-api).

## Versions

The guides and API references below describe stable **0.2.0** unless a section says otherwise.

| Version | Documentation scope |
| --- | --- |
| `0.2.0` | The stable package used by the quickstarts and API references. |
| `0.3.0-preview.1` | A published preview that adds an analysis-quality setting and a dense FFT engine. See [the preview notes](Preview-analysis). |
| Current repository source | Can contain newer APIs. The minimap, split readout properties and configurable profile caption are not in either published package. |

Source code from `main` is not a reference for an older NuGet package. The stable signatures here were checked against the [`v0.2.0` source](https://github.com/DerekYang2/spek-z/tree/v0.2.0/src).

## Install and configure

For the engine, use a .NET 10 project:

```powershell
dotnet add package Spek.NET --version 0.2.0
```

For the control, use a .NET 10 WinUI 3 project targeting Windows and x64 or ARM64:

```powershell
dotnet add package Spek.NET.WinUI --version 0.2.0
```

The WinUI package references Windows App SDK 2.5.1 and Win2D 1.4.0. Do not build the host as AnyCPU. The engine alone does not require WinUI or Win2D.

## FFmpeg is a separate dependency

Neither NuGet package includes FFmpeg. Supply its executable path through `new Ffmpeg(path)` or `SpekView.FfmpegPath`. Set the control's FFmpeg path before setting `FilePath`.

`Ffmpeg.Find` searches supplied candidates and then `PATH`. It checks that the executable exists, not that it can run or decode a particular format. Supported formats depend on your FFmpeg build.

For a Windows application that bundles FFmpeg, use an architecture-matched build and distribute its applicable license notices. The repository's [Get-Ffmpeg.ps1](https://github.com/DerekYang2/spek-z/blob/main/scripts/Get-Ffmpeg.ps1) downloads the audio-only build used by Spek-Z.

The library does not read Spek-Z's settings or borrow its bundled FFmpeg installation.

## What belongs to the host

The libraries do not provide an Open button, file picker, settings storage or installer. Your application supplies those. `SpekView` provides the plot and its keyboard and pointer interactions; its host supplies any toolbar, readout display and spectrum graph.

Use Spek.NET when you need explicit `Task` results and cancellation tokens. `SpekView` starts analysis through property changes and reports state through properties and events. Those are different integration patterns.

## License

Both packages are GPL-3.0-only, not MIT or LGPL. Review the GPL requirements for the application you intend to distribute. FFmpeg has its own license obligations, which depend on the build you supply.

[Project license](https://github.com/DerekYang2/spek-z/blob/main/LICENSE)
