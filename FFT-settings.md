# FFT settings

The sample count in the toolbar is the FFT window size. It is not the audio's sample rate or the width of the spectrogram image.

## Choose a window size

A smaller window gives finer timing but coarser frequency detail. A larger window gives finer frequency detail but spreads short events over a longer interval.

At a sample rate of 48 kHz:

| FFT size | Window duration | Bin spacing |
| --- | --- | --- |
| 512 samples | About 11 ms | 93.75 Hz |
| 2048 samples | About 43 ms | 23.44 Hz |
| 8192 samples | About 171 ms | 5.86 Hz |

Bin spacing is the sample rate divided by the window size. It is not a guarantee that two tones that close together can be separated. The window function also affects leakage and separation.

Use smaller windows for brief events and larger ones for sustained tones or spectral edges. Zoom does not remove this tradeoff; background refinement keeps your chosen FFT size.

## Analysis quality in the published preview

NuGet `0.3.0-preview.1` adds fast and detailed analysis modes. Stable `0.2.0` does not have the `AnalysisQuality` option.

In the preview, whole-file views and light time zoom use fast analysis. At 4x time zoom or deeper, background refinement uses a dense, file-anchored FFT grid with centered windows and time-weighted linear-power pixels.

Detailed mode spends more CPU on the zoomed passage instead of slowing the initial overview. Crossing the quality threshold can change brightness and event placement because the two modes use different measurements. It still uses Spek's normalized FFT scale, not a calibrated power spectral density.

See the [design decisions and benchmarks for 0.3.0-preview.1](https://github.com/DerekYang2/spek-z/blob/v0.3.0-preview.1/docs/fixed-grid-analysis.md).
