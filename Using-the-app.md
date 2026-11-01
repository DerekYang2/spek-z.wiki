# Using the app

Spek-Z currently runs as a source-built Windows application. Follow [Building and releasing](Building-and-releasing) to build it for x64 or ARM64.

![Spek-Z displaying Fleetwood Mac's Dreams](https://raw.githubusercontent.com/wiki/DerekYang2/spek-z/images/main-window.png)

This screenshot shows the current source build, not a released app installer.

## Open and export

Open an audio file with **Open**, Ctrl+O, or by dropping it on the window. You can also pass a file path on the command line.

The horizontal axis is time. The vertical axis is frequency. Color represents the spectral level according to the dB scale on the right.

Use **Save image** or Ctrl+S to export the visible view as a PNG. The export includes the current zoom and completed background detail. It does not wait for an analysis that is still running. Reference lines and cutoff markers appear in the export when enabled; the cursor and selection highlight do not.

## Toolbar and settings

The toolbar changes the palette, window function, FFT size, audio channel and stream. Palettes are Spectrum, Sox and Mono. Window functions are Hann, Hamming and Blackman-Harris.

Changing the palette or dB range recolors the existing analysis. Changing the FFT settings, channel or stream analyzes the audio again.

Settings opens with Ctrl+E. It contains the dB limits, filename display options and FFmpeg path. See [FFT settings](FFT-settings) before choosing a window size.

Settings live in `%LOCALAPPDATA%\Spek-Z\settings.json`. If that file does not exist, the renamed app loads `%LOCALAPPDATA%\FluentSpek\settings.json`. Saving writes to the new location and leaves the old file intact.

## Keyboard shortcuts

With the plot focused, these keys cycle through settings. Hold Shift to step backward.

| Key | Setting |
| --- | --- |
| C | Audio channel |
| F | Window function |
| L | Lower dB limit |
| P | Palette |
| S | Audio stream |
| U | Upper dB limit |
| W | FFT size, 256 to 16384 samples |

Zoom and selection shortcuts are in [Zoom and inspection](Zoom-and-inspection).

## Command-line PNG export

```text
Spek-Z [FILE] [PNG] [WIDTH] [HEIGHT]
```

For example, from the folder containing the executable:

```powershell
.\Spek-Z.exe "C:\Music\Dreams.flac" "C:\Pictures\Dreams.png" 1200 800
```

With only a file path, the app opens a window. With a PNG path, it exports without opening a window and exits. Width and height set the PNG dimensions, not the window size. The default is 1000 by 600 pixels.

PNG export returns 0 on success and 1 on a file or decoding failure. Use `--help` for the accepted syntax.
