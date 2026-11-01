# Spek.NET.WinUI quickstart

This guide uses stable **0.2.0** in an existing .NET 10 WinUI 3 application. For signatures and property defaults, see the [WinUI API reference](Spek.NET.WinUI-api).

## Host the spectrogram

Add `Spek.NET.WinUI` to a Windows x64 or ARM64 project. The package brings Spek.NET with it. Your application supplies FFmpeg.

Add the control and a bound hover readout to your existing window:

```xml
<Window
    x:Class="MyApp.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:spek="using:Spek.Net.WinUI">
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="*" />
            <RowDefinition Height="Auto" />
        </Grid.RowDefinitions>
        <spek:SpekView x:Name="Spectrogram" />
        <TextBlock
            Grid.Row="1"
            Margin="12"
            Text="{x:Bind Spectrogram.ReadoutText, Mode=OneWay}" />
    </Grid>
</Window>
```

Use your application's namespace instead of `MyApp`. Configure the control after `InitializeComponent`:

```csharp
Spectrogram.FfmpegPath = @"C:\Tools\ffmpeg.exe";
Spectrogram.Palette = Spek.Net.Palette.Sox;
Spectrogram.ShowFullPath = false;
Spectrogram.AnalysisCompleted += OnAnalysisCompleted;
Spectrogram.FilePath = @"C:\Music\Dreams.flac";
```

The control starts when it is loaded and has a drawable width. Setting `FilePath` does not return a task. Subscribe to events before setting it if the host needs to observe the analysis.

The `OneWay` binding updates the hover readout as its dependency property changes. Do not use `InspectionChanged` to track hover in stable `0.2.0`; that event reports selection, zoom and profile changes.

## Observe the analysis

```csharp
private void OnAnalysisCompleted(object? sender, EventArgs e)
{
    string description = Spectrogram.Description;
    int streams = Spectrogram.StreamCount;
    int channels = Spectrogram.ChannelCount;
    // Update your application's metadata display or selectors here.
}
```

`AnalysisCompleted` is not a success flag. It can fire after a handled decode failure, while some early failures return before the event. `Description` contains display diagnostics, but the control does not expose a typed `AudioError` result or an awaitable load operation in this version.

If your workflow needs typed errors and explicit completion, probe or analyze with Spek.NET instead of converting this event into a universal success task.

## Zoom after loading

```csharp
Spectrogram.ZoomToTimeRange(120, 150);
Spectrogram.ZoomToFrequencyRange(400, 2000);
```

Call these only after valid file metadata is available. Time bounds are absolute seconds; frequency bounds are Hz. These example bounds must fit the loaded file. Reset with `ResetZoom`.

The control already supports pointer-centered Ctrl+wheel zoom, + and - around the center, R to reset and the original Spek setting shortcuts when it has focus.

## Add a spectrum profile

Add a `SpectrumProfileView` to a separate row or pane in your host and name it `ProfileView`. Then wire its state:

```csharp
Spectrogram.InspectionChanged += OnInspectionChanged;
Spectrogram.ShowSpectrum = true;

private void OnInspectionChanged(object? sender, EventArgs e)
{
    ProfileView.Profile = Spectrogram.SpectrumProfile;
    ProfileView.FrequencyRange = Spectrogram.VisibleFrequencyRange;
    ProfileView.MeasuredDrop = Spectrogram.ShowCutoffMarker
        ? Spectrogram.MeasuredDrop
        : null;
}
```

The subscription and `ShowSpectrum` assignment go in your initialization code; the method goes in the host class. A profile can be null while it recalculates. `InspectionChanged` fires when the new profile arrives.

With no selection, the profile covers the whole file. `SelectTimeRange` selects a passage in seconds and `ClearSelection` clears it. Zooming changes the display, not the passage used for the profile.

## Export the current view

From your Save handler on the UI thread:

```csharp
await Spectrogram.SaveAsync(@"C:\Pictures\Dreams.png");
```

The output uses the view's physical pixel size. It contains the visible zoom, finished refinement and enabled guides, without the cursor or selection highlight. It does not wait for pending refinement or a new analysis.

For fixed output dimensions or a windowless export, use `SpekExporter.ExportAsync`. That still requires Windows and Win2D; it is not a cross-platform PNG encoder in Spek.NET.

## Host lifetime

Create and update the controls on the UI thread. The view owns its child canvas, timers, decoder runs and refinement work. Unloading cancels its analysis and refinement.

If your host attaches event handlers to a control that outlives a page, detach those handlers when the page is removed. The control does not save application settings for you.
