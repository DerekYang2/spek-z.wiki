# Spek.NET

Spek.NET decodes audio through FFmpeg and produces spectrogram data without a UI. This example uses stable `0.2.0`.

## Analyze a file

Add `Spek.NET` to a .NET 10 project, then supply an FFmpeg executable:

```csharp
using Spek.Net;

var ffmpeg = new Ffmpeg(@"C:\Tools\ffmpeg.exe");
var info = await ffmpeg.ProbeAsync(@"C:\Music\Dreams.flac");

if (info.Error != AudioError.None)
    throw new InvalidOperationException(SpekDescription.ErrorText(info.Error));

var settings = new AnalysisSettings(
    Stream: 0,
    Channel: 0,
    FftBits: 11,
    WindowFunction: WindowFunction.Hann);

var spectrogram = new Spectrogram(
    800,
    SpekDefaults.BinsFor(settings.FftBits),
    Palette.Sox,
    lowerDb: -120,
    upperDb: 0);

await SpekAnalyzer.AnalyzeAsync(ffmpeg, info, settings, spectrogram);

ReadOnlyMemory<byte> pixels = spectrogram.Pixels;
float levelDb = spectrogram.GetValue(400, 100);
```

`FftBits: 11` means an FFT size of 2048 samples. The result has 800 time columns and 1025 frequency bins. Pixel data is BGRA, with the highest frequency in the top row.

Stream and channel indices start at zero. Probe the file before choosing them; not every file has multiple streams or channels. The target's bin count must match the FFT size.

## Change the display without decoding again

```csharp
spectrogram.SetRangeAndPalette(Palette.Spectrum, lowerDb: -100, upperDb: 0);
```

This changes the pixel colors without changing the measured dB values.

## Analyze only a passage

```csharp
var passage = new TimeRange(60, 90);
var detail = new Spectrogram(
    800, SpekDefaults.BinsFor(settings.FftBits), Palette.Sox, -120, 0);

await SpekAnalyzer.AnalyzeRangeAsync(ffmpeg, info, settings, detail, passage);
```

The passage uses absolute file times in seconds and must fit inside the file's duration. The analyzer reads FFT context outside the requested display interval.

Both analysis methods accept a cancellation token. Cancellation stops the child FFmpeg process.

## Spectrum profiles

```csharp
int sampleRate = info.GetStream(settings.Stream)!.SampleRate;
var profile = spectrogram.GetProfile(0, spectrogram.Columns, sampleRate);
var drop = profile.FindDrop();
```

The profile averages the selected columns in linear power. `FindDrop` returns an optional measured spectral edge, not the original codec or bitrate.

## Detailed mode in 0.3.0-preview.1

This option requires the published preview package; it is not in stable `0.2.0`:

```csharp
var detailedSettings = settings with { Quality = AnalysisQuality.Detailed };
await SpekAnalyzer.AnalyzeAsync(ffmpeg, info, detailedSettings, spectrogram);
```

Detailed mode uses a file-anchored grid independent of pixel width and averages overlapping measurements in linear power. Fast mode remains the default. See [FFT settings](FFT-settings) for the tradeoffs.

The low-level `SpectrogramPipeline` accepts PCM samples from another decoder. Its constructor and measurement scheduling differ between stable and preview versions, so use the [README shipped with your package version](https://github.com/DerekYang2/spek-z/blob/v0.2.0/src/Spek.Net/README.md) before building a custom decoder pipeline.
