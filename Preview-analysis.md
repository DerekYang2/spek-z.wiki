# Published preview analysis

This page describes **0.3.0-preview.1**, not the current untagged repository source. The stable guides use `0.2.0`.

## Opt into the preview

```powershell
dotnet add package Spek.NET --version 0.3.0-preview.1
```

For a WinUI host, install `Spek.NET.WinUI` at the same preview version instead. It brings the matching engine package.

## Analysis quality

The preview adds a quality option to `AnalysisSettings`:

```csharp
public enum AnalysisQuality { Fast, Detailed }

public sealed record AnalysisSettings(
    int Stream = 0,
    int Channel = 0,
    int FftBits = 11,
    WindowFunction WindowFunction = WindowFunction.Hann)
{
    public AnalysisQuality Quality { get; init; } = AnalysisQuality.Fast;
}
```

To request detailed measurements in the engine:

```csharp
var detailed = settings with { Quality = AnalysisQuality.Detailed };
await SpekAnalyzer.AnalyzeRangeAsync(ffmpeg, info, detailed, target, passage, token);
```

Fast mode remains the default. Detailed mode uses centered, file-anchored FFT measurements and time-weighted linear-power pixels. Changing display width does not move that measurement grid. It uses more CPU and does not remove the FFT time/frequency tradeoff.

The WinUI control keeps fast whole-file overviews and switches deep time-zoom refinement to detailed analysis at 4x time zoom. The picture can change brightness or event placement at that boundary because the measurements differ.

## Decoder pipeline changes

The preview's `SpectrogramPipeline` has additional input-context and hop-size settings. It is not the stable column-dependent pipeline. See the [README shipped with 0.3.0-preview.1](https://github.com/DerekYang2/spek-z/blob/v0.3.0-preview.1/src/Spek.Net/README.md) before feeding PCM directly.

## APIs not in this preview

`SpectrogramOverview`, per-axis zoom-factor properties, `PanTo`, split hover readout fields and configurable spectrum captions were added after this published preview. Building current source can provide them; installing `0.3.0-preview.1` cannot.

[Analysis design and benchmarks](https://github.com/DerekYang2/spek-z/blob/v0.3.0-preview.1/docs/fixed-grid-analysis.md)
