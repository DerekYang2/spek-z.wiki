# Zoom and inspection

## Zoom in time and frequency

Hold Ctrl and scroll over the plot to zoom both axes around the pointer. Move the pointer onto the time and frequency region you want to inspect before scrolling.

The image scales immediately. Background analysis then adds time detail to the visible passage while the previous image stays visible. This does not change the FFT size or improve its frequency resolution.

| Action | Shortcut |
| --- | --- |
| Zoom around the pointer | Ctrl+scroll |
| Zoom around the view's center | + or - |
| Reset to the whole file | R, double-click the plot, or Reset zoom |

## Source-build demonstration

![Sox palette, spectrum profile, then two stages of zoom into Dreams](https://raw.githubusercontent.com/wiki/DerekYang2/spek-z/images/spek-z-demo.webp)

This animation shows the current source build. It opens and closes Spectrum profile, zooms to about 305%, pauses for analysis, then continues to about 1455% around 2:19 and the low-frequency harmonics.

The minimap and zoom percentage readout in this build are newer than NuGet `0.3.0-preview.1`. Do not expect them when installing that package.

In the current source build, the minimap appears when zoomed in. Its rectangle marks the visible time and frequency region. Click to recenter or drag the rectangle to pan without changing zoom. Left and right pan time; up and down pan frequency. Page Up, Page Down, Home and End navigate time. A progress ring indicates background refinement.

## Spectrum profile

Enable **Spectrum profile** to see the average spectral level of the whole track. Drag horizontally across the plot to average only that passage. Shift+left or right also selects a passage, and Escape clears it.

![A selected passage and its average spectrum in the source-built app](https://raw.githubusercontent.com/wiki/DerekYang2/spek-z/images/profile.png)

This screenshot shows the current source build. It uses Fleetwood Mac's Dreams and the Spectrum palette.

Hover over the plot to read time, frequency and level. Arrow keys also move the inspection cursor. The crosshair appears only while Spectrum profile is enabled; the readout works without it.

The profile averages linear power from the spectrogram's dB values and excludes silent and unfinished columns. It is not calibrated power spectral density. Zooming changes the view, not the passage used for the profile. The profile and cutoff measurements continue to use whole-file analysis rather than zoom refinement.

In the current source build, turning Spectrum profile off also clears the selected passage.

## Cutoff markers and references

**Cutoff marker** looks for a sharp, sustained spectral drop above 8 kHz in the profile. It reports the frequency and approximate drop in dB.

A drop is not proof of a file's original codec, bitrate or lossless authenticity. A deliberately filtered recording can have the same edge, and a transcode may have no detectable edge.

**MP3 - LAME defaults** adds nominal LAME 3.100 stereo CBR low-pass guides:

| Bitrate | Low-pass target |
| --- | --- |
| 128 kbps | 17.0 kHz |
| 192 kbps | 18.6 kHz |
| 256 kbps | 19.7 kHz |
| 320 kbps | 20.5 kHz |

These are encoder defaults, not MP3 requirements. Sample rate, encoder, VBR, mono and custom filters can change the transition.
