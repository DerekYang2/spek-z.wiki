# Spek.NET.WinUI API reference

This reference describes stable **0.2.0**. All controls and renderer types are in `Spek.Net.WinUI`. Core data types such as `Palette`, `TimeRange` and `SpectrumProfile` are in `Spek.Net`.

See the [quickstart](Spek.NET.WinUI) for hosting examples. Use these controls from the UI thread in an x64 or ARM64 WinUI 3 application.

## SpekView

```csharp
public sealed partial class SpekView : UserControl;
public SpekView();
```

The control renders the plot itself. It does not include a file picker, toolbar, settings page, hover text display or companion spectrum graph.

### Inputs

These are dependency properties with public CLR setters.

| Property | Type | Default | Effect |
| --- | --- | --- | --- |
| `FilePath` | `string?` | null | Loads a file and resets stream, channel, zoom and selection. |
| `FfmpegPath` | `string?` | null | Reloads using this decoder. When empty, searches `PATH`; it does not search the standalone app's settings. |
| `Stream` | `int` | 0 | Reanalyzes the selected audio stream. |
| `Channel` | `int` | 0 | Reanalyzes the selected channel. |
| `FftBits` | `int` | 11 | Reanalyzes with an FFT of `1 << FftBits` samples. Use 8 through 14. |
| `WindowFunction` | `WindowFunction` | Hann | Reanalyzes with the selected window. |
| `Palette` | `Palette` | Spectrum | Recolors the existing overview and detail. |
| `LowerDb` | `int` | -120 | Recolors the image's lower display limit. |
| `UpperDb` | `int` | 0 | Recolors the image's upper display limit. |
| `ShowFullPath` | `bool` | true | Chooses the full path or filename in the plot header. |
| `ShowDetailedDescription` | `bool` | false | Adds FFT details to the description. |
| `BrandName`, `BrandVersion` | `string?` | null | Changes the optional plot-header branding. |
| `Interpolation` | `CanvasImageInterpolation` | HighQualityCubic | Changes image scaling, not FFT resolution. |
| `ShowSpectrum` | `bool` | false | Calculates the average profile for the current passage. |
| `ShowCutoffMarker` | `bool` | false | Calculates and draws an optional spectral drop marker. |
| `ReferenceLines` | `ReferenceLines` | None | Draws optional nominal LAME guides. |
| `MinimumTime`, `MaximumTime` | `double` | 0 | Sets display bounds in seconds. Maximum zero selects the file end. |
| `MinimumFrequency`, `MaximumFrequency` | `double` | 0 | Sets display bounds in Hz. Maximum zero selects Nyquist. |

Stream and channel indices start at zero. Keep `LowerDb < UpperDb`. A change in the physical plot width also triggers analysis; a height-only change rescales the image without changing the FFT bin count.

For programmatic zoom, prefer the methods below. They validate a complete interval rather than applying separate bounds one at a time.

### State

| Property | Type | Meaning |
| --- | --- | --- |
| `StreamCount` | `int` | Number of audio streams found. |
| `ChannelCount` | `int` | Channels in the selected stream. |
| `Description` | `string` | Formatted metadata or error text. |
| `IsAnalyzing` | `bool` | Overview FFT analysis is running. It is not a complete probe/loading/success state. |
| `IsRefining` | `bool` | Zoom refinement is pending or running. |
| `RefinementStatus` | `string` | Text status for refinement, including failure. |
| `ReadoutText` | `string` | Formatted cursor time, frequency and level. Empty when the cursor is cleared. |
| `VisibleTimeRange` | `TimeRange` | Effective display interval after bounds are resolved and clamped. |
| `VisibleFrequencyRange` | `FrequencyRange` | Effective frequency interval. |
| `SelectionStartSeconds`, `SelectionEndSeconds` | `double` | Absolute bounds of the analysis passage. |
| `HasSelection` | `bool` | Whether the passage is narrower than the whole file. |
| `SpectrumProfile` | `SpectrumProfile?` | Calculated average spectrum; can be null while recalculating. |
| `MeasuredDrop` | `SpectralDrop?` | Optional calculated edge; null is a valid result. |

These CLR properties have no public setters. Some are dependency properties and can be bound directly, including `ReadoutText`, `IsAnalyzing` and `IsRefining`. The range, selection and profile properties are ordinary CLR properties; refresh the host from `InspectionChanged` rather than assuming they raise individual binding notifications.

### Methods

```csharp
public void ZoomToTimeRange(double start, double end);
public void ZoomToFrequencyRange(double minimum, double maximum);
public void ResetZoom();
public void ResetFrequencyZoom();
public void SelectTimeRange(double startSeconds, double endSeconds);
public void ClearSelection();
public Task SaveAsync(string path);
```

- Time and selection intervals must fit the loaded file. Programmatic time zoom requires a span of at least 0.01 seconds, or the entire duration if it is shorter.
- Frequency bounds must fit zero through Nyquist. Programmatic frequency zoom requires at least 100 Hz, or the full frequency range if it is smaller.
- `ResetFrequencyZoom` leaves time zoom unchanged. `ResetZoom` resets both axes.
- Selection determines the profile passage. Zoom bounds only determine what the plot displays.
- `SaveAsync` exports the current visible view at physical pixel dimensions. It does not await a pending load or refinement, and it has no cancellation-token parameter in this version.

The interactive time-zoom limit is one FFT window or 0.01 seconds, whichever is longer. It is separate from the programmatic method's range validation.

### Events

```csharp
public event EventHandler? AnalysisCompleted;
public event EventHandler? InspectionChanged;
```

`AnalysisCompleted` fires after a current overview analysis attempt reaches its completion path. A handled decode failure can also reach that path. Cancellations and some early probe errors do not. It is not a typed success or failure result.

`InspectionChanged` reports zoom, selection and profile updates. It does not fire for ordinary hover changes in `0.2.0`; bind to `ReadoutText` for hover. It also is not a general refinement-completion event. Bind to `IsRefining` or observe its dependency property when the host needs that state.

### Errors and cancellation

The control normally shows probe and decode diagnostics in `Description` and the plot, rather than throwing them to a caller awaiting `FilePath`. There is no such awaitable setter.

A new load cancels obsolete work. Unloading cancels decoder and refinement operations. There is no public `CancelAnalysis` method in stable `0.2.0`. Use the engine's task APIs when a host needs explicit cancellation and typed errors.

### What PNG export includes

`SaveAsync` renders the current zoom and completed detail with rulers, palette, reference guides and the optional cutoff marker. It does not include the hover cursor, selected-passage highlight or the separate `SpectrumProfileView`.

## SpectrumProfileView

```csharp
public sealed partial class SpectrumProfileView : UserControl;
public SpectrumProfileView();
public SpectrumProfile? Profile { get; set; }
public FrequencyRange? FrequencyRange { get; set; }
public SpectralDrop? MeasuredDrop { get; set; }
```

These are ordinary CLR properties, not dependency properties. Set them explicitly when the source view's `InspectionChanged` event fires. They invalidate the companion canvas.

Null `Profile` shows the empty state. Null `FrequencyRange` uses the profile's full frequency range. Only pass a drop when your host wants it drawn. This graph must have its own space in your application's layout.

Stable `0.2.0` does not have a configurable `Caption` property.

## SpekExporter and ExportOptions

```csharp
public static Task<AudioFileInfo> ExportAsync(
    Ffmpeg ffmpeg, string file, string pngPath,
    int width, int height, ExportOptions options,
    CancellationToken cancellationToken = default);

public sealed record ExportOptions(
    AnalysisSettings Analysis,
    Palette Palette = Palette.Spectrum,
    int LowerDb = -120,
    int UpperDb = 0,
    bool ShowFullPath = true,
    bool ShowDetailedDescription = false,
    string? BrandName = null,
    string? BrandVersion = null,
    CanvasImageInterpolation Interpolation = CanvasImageInterpolation.HighQualityCubic,
    ReferenceLines ReferenceLines = ReferenceLines.None,
    bool ShowCutoffMarker = false,
    FrequencyRange? FrequencyRange = null,
    TimeRange? TimeRange = null);
```

`ExportAsync` belongs to `SpekExporter`. Width and height are output pixels. The exporter probes and analyzes the file without opening a window, but still needs Windows graphics and Win2D initialization.

`FrequencyRange` and `TimeRange` crop the rendered view; in stable `0.2.0`, they do not switch the exporter to range-only decoding. These bounds must fit the file. Neither the spectrum graph nor a selection highlight is exported.

The returned `AudioFileInfo` is probe metadata. Its `Error` can report probe failures, but it is not a comprehensive export-success result: a handled `FfmpegException` during decoding is drawn as an error description without changing that returned metadata. Saving can still create an error image. I/O, argument, graphics and other unhandled failures can throw.

If you need to accept only fully analyzed files, complete Spek.NET analysis with typed errors in your host rather than treating `info.Error == AudioError.None` as proof that every export stage succeeded.

## Advanced rendering

`SpekRenderer` and `SpekScene` let a custom Windows renderer reuse the plot, rulers and palette drawing. They operate on Win2D devices and drawing sessions. Hosts own the bitmaps and render targets they create and must dispose them.

For these lower-level signatures, use the [renderer source for 0.2.0](https://github.com/DerekYang2/spek-z/blob/v0.2.0/src/Spek.Net.WinUI/SpekRenderer.cs).
