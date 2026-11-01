# Spek-Z documentation

Spek-Z is a WinUI 3 audio spectrogram analyzer for Windows. The project also provides two .NET libraries for applications that need spectrogram analysis or a WinUI control.

## App

- [Using the app](Using-the-app) covers opening files, the toolbar, PNG export and keyboard shortcuts.
- [Zoom and inspection](Zoom-and-inspection) explains time and frequency zoom, spectrum profiles and cutoff guides.
- [FFT settings](FFT-settings) explains the tradeoff between time and frequency detail.

The standalone app currently builds from source. No app installer or Microsoft Store listing is available yet. App screenshots show the current source build; they are not screenshots of a Store release.

## Libraries

- [Using the libraries](Using-the-libraries) explains which package to choose and its dependencies.
- [Spek.NET](Spek.NET) has a first analysis example and explains how to read the results.
- [Spek.NET.WinUI](Spek.NET.WinUI) has a control-hosting example, inspection APIs and PNG export.

The examples use stable version `0.2.0`. Version `0.3.0-preview.1` is also available on NuGet; its detailed analysis engine is described separately. APIs added after that preview are not part of the package examples.

## Development

[Building and releasing](Building-and-releasing) covers the repository structure, FFmpeg, tests and NuGet publishing.

[Source repository](https://github.com/DerekYang2/spek-z) · [Releases](https://github.com/DerekYang2/spek-z/releases)
