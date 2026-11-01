# Spek.NET API reference

This reference describes stable **0.2.0**. Signature excerpts omit implementation bodies. The [quickstart](Spek.NET) contains runnable examples.

## Main types

| Type | Responsibility |
| --- | --- |
| `Ffmpeg` | Find and run an external decoder, probe metadata, and deliver mono float samples. |
| `AudioFileInfo`, `AudioStreamInfo` | Describe the file and its audio streams. |
| `AnalysisSettings` | Select the stream, channel, FFT size and window function. |
| `SpekAnalyzer` | Fill a `Spectrogram` from a whole file or time interval. |
| `Spectrogram` | Store measured dB values and their colored BGRA pixels. |
| `SpectrumProfile`, `SpectralDrop` | Represent an averaged spectrum and an optional measured drop. |
| `TimeRange`, `FrequencyRange` | Convert coordinates and calculate bounded zoom intervals. |
| `SpectrogramPipeline` | Produce columns from PCM supplied by another decoder. |

All these types are in `Spek.Net`.

## Ffmpeg

```csharp
public Ffmpeg(string executablePath);
public string ExecutablePath { get; }
public static string? Find(IEnumerable<string?> candidates);

public Task<AudioFileInfo> ProbeAsync(
    string file, CancellationToken cancellationToken = default);

public Task DecodeAsync(
    string file, int stream, int channel, SampleHandler onSamples,
    CancellationToken cancellationToken = default);

public Task DecodeRangeAsync(
    string file, int stream, int channel, TimeRange range,
    SampleHandler onSamples, CancellationToken cancellationToken = default);

public delegate void SampleHandler(ReadOnlySpan<float> samples);
```

- `Find` returns the first existing candidate, then searches `PATH`, or returns null. It searches for `ffmpeg.exe` on Windows and `ffmpeg` on other systems.
- Decoding selects one audio stream and one channel and returns 32-bit float PCM at the stream's sample rate.
- `SampleHandler` runs on the decoding operation's continuation, not through your UI dispatcher. Do not update WinUI controls directly from it.
- The sample span refers to a reused buffer. Process it during the callback, or copy it before keeping it. Do not retain it across callbacks.
- `Ffmpeg` itself is not disposable. Its operations manage their child processes internally.

## Metadata and units

```csharp
public sealed record AudioFileInfo(
    string Path,
    AudioError Error,
    double Duration,
    IReadOnlyList<AudioStreamInfo> Streams,
    string? ErrorDetail = null);

public sealed record AudioStreamInfo(
    string CodecName,
    string CodecDescription,
    int SampleRate,
    int Channels,
    int BitsPerSample,
    int BitRate);

public AudioStreamInfo? GetStream(int stream);
public AudioError ErrorFor(int stream);
public long FrameCount(int stream);
```

The last three methods belong to `AudioFileInfo`.

| Value | Unit and interpretation |
| --- | --- |
| `Duration` | Seconds. |
| `SampleRate` | Samples per second, in Hz. |
| `Channels` | Number of available channels in that audio stream. |
| `BitsPerSample` | Bit depth reported by the decoder. |
| `BitRate` | Kilobits per second. It can be zero when bit depth is known; zero is not proof that the file has no bitrate. |
| `FrameCount` | Rounded estimate of duration multiplied by sample rate, not the total sample count across all channels. |

`GetStream` returns null for an invalid audio-stream index. `ErrorFor` checks the file's error first, then the selected stream and channel count. Validate it before accessing a stream.

## AnalysisSettings and SpekAnalyzer

```csharp
public sealed record AnalysisSettings(
    int Stream = 0,
    int Channel = 0,
    int FftBits = 11,
    WindowFunction WindowFunction = WindowFunction.Hann);

public static Task AnalyzeAsync(
    Ffmpeg ffmpeg, AudioFileInfo info, AnalysisSettings settings,
    Spectrogram target, CancellationToken cancellationToken = default);

public static Task AnalyzeRangeAsync(
    Ffmpeg ffmpeg, AudioFileInfo info, AnalysisSettings settings,
    Spectrogram target, TimeRange range,
    CancellationToken cancellationToken = default);
```

The analysis methods belong to `SpekAnalyzer`. They write into the supplied target; they do not return a new image or allocate a new target for you.

Use `FftBits` from 8 through 14, corresponding to 256 through 16384 samples. Set `target.Bins` to `SpekDefaults.BinsFor(settings.FftBits)`. The column count is the time-axis resolution. Frequency-bin spacing is the sample rate divided by the FFT size.

Window functions are `Hann`, `Hamming` and `BlackmanHarris`. Stable `0.2.0` has no `AnalysisSettings.Quality` property; that belongs to the published preview.

Await the task before treating the target as complete. Cancellation and decoding failures can leave completed columns in a partial target. Do not run competing analyses into the same target.

## Spectrogram

```csharp
public Spectrogram(int columns, int bins, Palette palette, int lowerDb, int upperDb);
public int Columns { get; }
public int Bins { get; }
public int ColumnsDone { get; }
public byte[] Pixels { get; }
public Palette Palette { get; }
public int LowerDb { get; }
public int UpperDb { get; }

public bool HasColumn(int x);
public float GetValue(int x, int bin);
public byte[] CopyPixels();
public void SetRangeAndPalette(Palette palette, int lowerDb, int upperDb);
public void SetColumn(int x, ReadOnlySpan<float> column);
public bool TakeDirty(out int left, out int width, out byte[] region);
public void MarkAllDirty();
public SpectrumProfile GetProfile(
    int firstColumn, int endColumn, double sampleRate,
    CancellationToken cancellationToken = default);
```

### Values and image coordinates

`GetValue(x, bin)` returns a dB value. Bin zero is DC; bin `Bins - 1` is Nyquist. The corresponding image row is `Bins - 1 - bin`.

Pixels are row-major BGRA bytes. The stride is `Columns * 4` bytes, the height is `Bins`, and alpha is 255. These pixels contain no rulers, labels, cursor or profile graph.

### Ownership and progressive drawing

`Pixels` exposes the live internal array, not a copy. Do not modify it or assume it is a consistent snapshot while another thread writes columns. `CopyPixels` takes the internal lock and returns an independent copy.

`ColumnsDone` counts written columns. Use `HasColumn(x)` to check a particular column. Unwritten values begin at zero, so a raw value alone cannot distinguish an unwritten column from a measured 0 dB bin.

`TakeDirty` copies changed columns into a tightly packed BGRA region. Upload it at horizontal offset `left`; its dimensions are `width` by `Bins`. Calling it consumes the dirty range. Use one consumer, not separate renderers that each expect the same update. `MarkAllDirty` requests a full upload after a renderer loses its cached image.

Measured values and pixels need roughly `Columns * Bins * 8` bytes, before other allocations. Wider images and larger FFTs both increase memory use.

### Profiles

`firstColumn` is inclusive and `endColumn` is exclusive. The sample rate is the analyzed stream's rate in Hz. To map a time selection onto a whole-file result:

```csharp
int first = Math.Clamp(
    (int)Math.Floor(startSeconds / info.Duration * result.Columns),
    0, result.Columns - 1);
int end = Math.Clamp(
    (int)Math.Ceiling(endSeconds / info.Duration * result.Columns),
    first + 1, result.Columns);
var profile = result.GetProfile(first, end, stream.SampleRate);
```

First validate that the passage is increasing and fits the file. For a range-analysis result, subtract the range's start time and divide by its span instead of using the whole-file duration.

Profiles average linear power. They omit unwritten columns and columns with a peak below -95 dB. The result describes the analyzed spectrogram, not calibrated power spectral density.

## SpectrumProfile and SpectralDrop

```csharp
public ReadOnlyMemory<float> LevelsDb { get; }
public double BinWidthHz { get; }
public int IncludedColumns { get; }
public double Nyquist { get; }
public SpectralDrop? FindDrop();

public sealed record SpectralDrop(double FrequencyHz, double DropDb);
```

The properties and method belong to `SpectrumProfile`. Frequency for element `k` is `k * BinWidthHz`. With no contributing columns, levels are negative infinity and `FindDrop` returns null.

`FindDrop` looks for a sustained high-frequency edge. Null means no qualifying edge was found; a non-null result does not identify a source codec, bitrate or transcode.

## Coordinate ranges

```csharp
public TimeRange(double start, double end);
public double Start { get; }
public double End { get; }
public double Span { get; }
public double TimeAt(double fraction);
public double FractionAt(double seconds);
public TimeRange Zoom(double factor, double anchor, double duration, double minimumSpan = 0.01);

public FrequencyRange(double minimum, double maximum);
public double Minimum { get; }
public double Maximum { get; }
public double Span { get; }
public double FrequencyAt(double fractionFromTop);
public double FractionFromTop(double frequency);
public FrequencyRange Zoom(double factor, double anchor, double ceiling, double minimumSpan = 100);
```

Times are seconds and frequencies are Hz. Both constructors require finite, non-negative, increasing bounds. `TimeAt` and `FrequencyAt` clamp input fractions to zero through one; their inverse methods can return fractions outside that interval.

`factor > 1` zooms in. Anchors are absolute seconds or Hz, not normalized fractions. These types calculate ranges; they do not decode audio or change a control until your host applies the result.

## PCM from another decoder

```csharp
public delegate void ColumnHandler(int column, ReadOnlySpan<float> values);

public SpectrogramPipeline(
    int fftBits, WindowFunction windowFunction, int columns,
    long totalFrames, ColumnHandler onColumn);

public int Bins { get; }
public int ColumnsDone { get; }
public bool IsDone { get; }
public void Prime(ReadOnlySpan<float> samples);
public void Push(ReadOnlySpan<float> samples);
public void Complete();
```

Feed mono float PCM in order. `totalFrames` counts frames for that mono stream. `Push` invokes `ColumnHandler` synchronously; copy a column if you need to retain it, because the pipeline reuses its buffer.

For a simple integration, pass `target.SetColumn` as the callback. Call `Complete` when input ends so the final partial column can finish. Use `Prime` only for preceding FFT context, before the first `Push`. Use one writer per pipeline.

The stable pipeline averages FFT measurements in dB and schedules them according to display columns. The preview changes this model; do not copy its extra constructors into a stable application.

## Errors

| Situation | How the host observes it |
| --- | --- |
| Missing FFmpeg executable during probing | `AudioError.FfmpegNotFound`. |
| Unreadable file, missing audio or invalid metadata | `AudioFileInfo.Error` or `ErrorFor`. |
| FFmpeg process cannot start | An exception such as `Win32Exception`. |
| FFmpeg decode exits unsuccessfully | `FfmpegException`, with optional `Stderr`. |
| Canceled operation | `OperationCanceledException`; the target may be partial. |
| Invalid dimensions, FFT settings, bounds or target bin count | An argument exception; validate configuration before starting. |

`SpekDescription.ErrorText` supplies display text for an `AudioError`. Exceptions are separate from those enum values.

## Other public helpers

`Palettes` maps normalized levels to colors. `WindowFunctions` creates window coefficients. `SpekDescription` formats metadata and errors, and `Ruler` calculates ruler ticks. See their [versioned source](https://github.com/DerekYang2/spek-z/tree/v0.2.0/src/Spek.Net) when writing a custom renderer.
