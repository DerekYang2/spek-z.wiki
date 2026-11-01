# Building and releasing

## Repository structure

| Project | Purpose |
| --- | --- |
| `src/Spek.Net` | The UI-free analysis library. |
| `src/Spek.Net.WinUI` | The Win2D renderer, controls and PNG exporter. |
| `src/SpekZ` | The standalone Windows app. |
| `tests/Spek.Net.Tests` | MSTest tests for the analysis library. |

## Build the current source

On Windows, install the .NET 10 SDK and clone the [repository](https://github.com/DerekYang2/spek-z). From its root:

```powershell
.\scripts\Get-Ffmpeg.ps1 -Architecture x64
dotnet build src\SpekZ\SpekZ.csproj -c Release -p:Platform=x64
```

For ARM64:

```powershell
.\scripts\Get-Ffmpeg.ps1 -Architecture arm64
dotnet build src\SpekZ\SpekZ.csproj -c Release -p:Platform=arm64
```

The app currently builds unpackaged, with the .NET and Windows App SDK runtimes alongside it. The executable is under the project's `bin` directory for the chosen configuration and runtime identifier.

These commands build current source, which can contain changes newer than the published NuGet packages.

## FFmpeg

`Get-Ffmpeg.ps1` downloads an audio-only LGPL build from [ffmpeg-audio](https://github.com/DerekYang2/ffmpeg-audio). It checks the zip's SHA-256 and extracts it into the git-ignored `ffmpeg\win-x64` or `ffmpeg\win-arm64` directory.

The app build copies `ffmpeg.exe`, `BUILD.txt` and the FFmpeg license texts into `ffmpeg\` alongside `Spek-Z.exe`. To update the dependency, change the release tag and both architecture hashes in the script.

The app looks for FFmpeg in this order:

1. The path saved in Settings, if it exists.
2. `ffmpeg\ffmpeg.exe` or `ffmpeg.exe` next to the app.
3. `ffmpeg.exe` on `PATH`.

## Tests

```powershell
$env:SPEK_Z_FFMPEG = "$PWD\ffmpeg\win-x64\ffmpeg.exe"
dotnet test tests\Spek.Net.Tests\Spek.Net.Tests.csproj -c Release
```

FFmpeg integration tests try `SPEK_Z_FFMPEG`, the legacy `FLUENTSPEK_FFMPEG` variable, then `PATH`. They report inconclusive if no executable is available.

`scripts/Test-RefinementUI.ps1` tests a running app in Windows Sandbox with a 20-second, 48 kHz fixture already open. Pass its guest process ID as `-AppPid` and a host evidence directory as `-ArtifactDirectory`. It checks zoom, reset, pointer anchoring and rapid zoom changes after refinement. Results and screenshots go to the evidence directory. It does not automate file pickers.

## NuGet releases

The existing `release.yml` workflow publishes the libraries, not an app installer.

1. Set `Version` in `Directory.Build.props` to the new version.
2. Commit, review and push the release changes.
3. Tag that commit with `v` followed by the same version, then push the tag.

The workflow tests, packs and publishes Spek.NET and Spek.NET.WinUI, including symbol packages. It attaches the packages to a GitHub release. A version with a prerelease suffix creates a GitHub prerelease.

Running the workflow manually builds packages without publishing. NuGet Trusted Publishing uses a policy for owner `DerekYang2`, repository `spek-z` and workflow `release.yml`, plus the `NUGET_USER` repository secret. No long-lived NuGet API key is required.

## Analysis differences from Spek

- Palette and dB changes recolor results without decoding again.
- Values at or above the upper dB limit use the Spectrum palette's top color rather than appearing black.
- Blackman-Harris uses the exact cosine terms rather than a lookup table indexed modulo the window size.
- The analysis fixes Spek's repeated frame-counting bug.

The published `0.3.0-preview.1` also adds dense detailed analysis; see [FFT settings](FFT-settings).

## Microsoft Store status

Spek-Z does not yet have an MSIX manifest or a Store packaging workflow. The library release workflow does not submit apps to Partner Center.

For a first Store release, reserve the app name in Partner Center and use its exact package identity in a new manifest. Then create and test unsigned x64 and ARM64 MSIX packages, and upload them with the listing and required declarations.

The Store re-signs MSIX packages after certification. It does not re-sign submitted EXE or MSI installers, and a locally downloaded unsigned executable still has the same signing problem.

[Microsoft's package and signing requirements](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/app-package-requirements)
