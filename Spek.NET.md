# Spek.NET quickstart

This guide uses stable `Spek.NET` **0.2.0** and .NET 10. For types, signatures and buffer behavior, see the [engine API reference](Spek.NET-api).

## Analyze an audio file

The normal sequence is to find FFmpeg, probe the file, validate the selected stream, create a result buffer, and await analysis.

```csharp
using Spek.Net;

string executable = Ffmpeg.Find(new string?[] { @"C:\Tools\ffmpeg.exe" })
    ?? throw new FileNotFoundException("FFmpeg was not found.");

var ffmpeg = new Ffmpeg(executable);
using var cancellation = new CancellationTokenSource();
CancellationToken token = cancellation.Token;

var info = await ffmpeg.ProbeAsync(@"C:\Music\Dreams.flac", token);
const int streamIndex = 0;
AudioError error = info.ErrorFor(streamIndex);
if (error != AudioError.None)
    throw new InvalidOperationException(SpekDescription.ErrorText(error));

AudioStreamInfo stream = info.GetStream(streamIndex)!;
var settings = new AnalysisSettings(
    Stream: streamIndex,
    Channel: 0,
    FftBits: 11,
    WindowFunction: WindowFunction.Hann);

var result = new Spectrogram(
    columns: 800,
    bins: SpekDefaults.BinsFor(settings.FftBits),
    palette: Palette.Sox,
    lowerDb: -120,
    upperDb: 0);

await SpekAnalyzer.AnalyzeAsync(ffmpeg, info, settings, result, token);

byte[] bgra = result.CopyPixels();
Console.WriteLine($"{result.Columns} time columns, {result.Bins} frequency bins");
Console.WriteLine($"{stream.SampleRate} Hz, {stream.Channels} channels");
```

`FftBits: 11` means 2048 samples per FFT. The result has 800 time columns and 1025 frequency bins. Changing the column count changes time sampling and image width, not the number of frequency bins.

Stream indices select audio streams, not all container streams. Stream and channel indices start at zero. For a different channel, first check `stream.Channels` and pass an index below that count. The engine analyzes one channel; it does not mix channels automatically.

The result buffer does not include axes, labels or a PNG encoder. Use its BGRA pixels in your renderer, or use the Windows-only `SpekExporter` from Spek.NET.WinUI for a labeled PNG.

## Read time and frequency values

The FFT bin index increases with frequency. Bin zero is DC. The image rows run in the opposite direction, with the highest frequency at the top.

```csharp
int x = result.Columns / 2;
int bin = 100;

if (result.HasColumn(x))
{
    float db = result.GetValue(x, bin);
    double frequencyHz = bin * stream.SampleRate / (double)(1 << settings.FftBits);
    double startSeconds = x * info.Duration / result.Columns;
    double endSeconds = (x + 1) * info.Duration / result.Columns;
    Console.WriteLine($"{startSeconds:F3} to {endSeconds:F3} s, {frequencyHz:F1} Hz, {db:F1} dB");
}
```

A column covers a time interval, not an instantaneous measurement. Levels use Spek's normalized FFT scale, not calibrated power spectral density. Silence can be negative infinity. Before analysis finishes, check `HasColumn`; an unwritten value is not a measured 0 dB signal.

## Analyze a passage

Create a separate buffer and pass absolute file times in seconds:

```csharp
var passage = new TimeRange(60, 90);
var detail = new Spectrogram(
    800, SpekDefaults.BinsFor(settings.FftBits), Palette.Sox, -120, 0);

await SpekAnalyzer.AnalyzeRangeAsync(ffmpeg, info, settings, detail, passage, token);
```

The interval must fit inside the file. The analyzer reads preceding audio as FFT context; the output columns represent only the requested passage. For these columns, use `passage.Start` and `passage.Span` instead of zero and `info.Duration` when calculating times.

## Recolor without decoding again

```csharp
result.SetRangeAndPalette(Palette.Spectrum, lowerDb: -100, upperDb: 0);
byte[] recolored = result.CopyPixels();
```

This changes display colors, not the measured dB values. Call `CopyPixels` again if you need a new snapshot.

## Average a spectrum

```csharp
var profile = result.GetProfile(0, result.Columns, stream.SampleRate, token);
ReadOnlyMemory<float> levels = profile.LevelsDb;
SpectralDrop? drop = profile.FindDrop();
```

The first column is inclusive and the end column is exclusive. This example averages the whole result. See the API reference for selecting columns from a time passage.

Profiles omit unwritten columns and columns whose peak is below -95 dB. `IncludedColumns` reports how many contributed. A spectral drop is a measurement, not proof of the source codec or bitrate.

## Cancellation and failures

Call `cancellation.Cancel()` from your application's cancellation handler. Await the analysis task and handle `OperationCanceledException`. Cancellation stops the active decode process and can leave a partial result.

Probe failures usually appear in `AudioFileInfo.Error` or `ErrorFor`. Process-start failures and decode failures can throw exceptions. `FfmpegException.Stderr` contains decoder diagnostics. Do not treat a partially filled buffer as a completed analysis after a cancellation or failure.

For real-time drawing, see `ColumnsDone`, `TakeDirty` and buffer ownership in the [API reference](Spek.NET-api). For PCM from another decoder, see `SpectrogramPipeline` there.
