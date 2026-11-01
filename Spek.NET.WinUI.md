# Spek.NET.WinUI

`SpekView` is a WinUI 3 control that draws a spectrogram with Win2D as the audio decodes. This page uses stable `0.2.0`.

Add the package to a .NET 10 WinUI 3 application built for x64 or ARM64. See [Using the libraries](Using-the-libraries) for installation and FFmpeg requirements.

## Host the control

Add the namespace and control to your existing page or window:

```xml
<Window
    x:Class="MyApp.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:spek="using:Spek.Net.WinUI">
    <Grid>
        <spek:SpekView x:Name="Spectrogram" />
    </Grid>
</Window>
```

Use your application's namespace instead of `MyApp`. In the window constructor, after `InitializeComponent`, configure FFmpeg before setting the file:

```csharp
Spectrogram.FfmpegPath = @"C:\Tools\ffmpeg.exe";
Spectrogram.Palette = Spek.Net.Palette.Sox;
Spectrogram.FilePath = @"C:\Music\Dreams.flac";
```

`FilePath`, `Stream`, `Channel`, `FftBits` and `WindowFunction` trigger analysis. Changing the control's width also triggers analysis. `Palette`, `LowerDb` and `UpperDb` recolor existing results.

The control is implemented in C#, without a compiled XAML resource dictionary for the host to merge.

## Read state and export

`IsAnalyzing` reports loading. `AnalysisCompleted` fires when analysis finishes. `Description`, `StreamCount` and `ChannelCount` help the host display metadata and configure its selectors.

From your application's Save handler, after analysis has completed:

```csharp
await Spectrogram.SaveAsync(@"C:\Pictures\Dreams.png");
```

`SaveAsync` exports the current view with completed zoom detail. It does not wait for pending refinement or start another decode.

## Inspection and zoom

The control handles Ctrl+wheel for pointer-centered zoom, + and - for center zoom, and R to reset. Spek's palette, channel, stream and FFT keyboard shortcuts work when it has focus.

You can also set the view programmatically after a file has loaded:

```csharp
Spectrogram.ZoomToTimeRange(120, 150);
Spectrogram.ZoomToFrequencyRange(400, 2000);
Spectrogram.ResetZoom();
```

`MinimumTime`, `MaximumTime`, `MinimumFrequency` and `MaximumFrequency` expose the bounds. A maximum of zero selects the end of the file or the Nyquist frequency. Readout values are available through `ReadoutText`; handle `InspectionChanged` to update your host's text.

## Spectrum profile and guides

Set `ShowSpectrum` to calculate `SpectrumProfile`. A separate `SpectrumProfileView` displays it. Update the companion view when `InspectionChanged` fires:

```csharp
ProfileView.Profile = Spectrogram.SpectrumProfile;
ProfileView.FrequencyRange = Spectrogram.VisibleFrequencyRange;
```

`ProfileView` is a `Spek.Net.WinUI.SpectrumProfileView` instance added by your host. Give it space alongside the spectrogram. `SelectTimeRange` selects a passage using seconds; `ClearSelection` returns to the whole track.

`ShowCutoffMarker` enables the optional `MeasuredDrop`. Set `ReferenceLines` to `Spek.Net.ReferenceLines.Mp3Lame` for LAME stereo CBR guides. These options are off by default and are not authenticity tests.

## Export without a window

`SpekExporter` still needs the Windows graphics runtime and Win2D even though it does not open a window. It is not part of the UI-free Spek.NET package.

```csharp
using Spek.Net;
using Spek.Net.WinUI;

var ffmpeg = new Ffmpeg(@"C:\Tools\ffmpeg.exe");
var options = new ExportOptions(new AnalysisSettings(), Palette: Palette.Sox);
var info = await SpekExporter.ExportAsync(
    ffmpeg,
    @"C:\Music\Dreams.flac",
    @"C:\Pictures\Dreams.png",
    1200,
    800,
    options);

if (info.Error != AudioError.None)
    throw new InvalidOperationException(SpekDescription.ErrorText(info.Error));
```

## Source-build differences

The current repository adds `SpectrogramOverview`, per-axis zoom factors, split readout properties and configurable profile captions. None of those APIs are in stable `0.2.0` or published preview `0.3.0-preview.1`, so they are not used in this page's examples.
