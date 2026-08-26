# Third-party notices

Teams Audio Ducking is MIT licensed (see [LICENSE](LICENSE)). The released
binaries and the build process also include or depend on the components
below, each under its own licence.

## Bundled in the released application

### NAudio.Wasapi 2.2.1 and NAudio.Core 2.2.1

Copyright © Mark Heath 2023. MIT License.
<https://github.com/naudio/NAudio>

Provides the Windows Core Audio (WASAPI) interop: enumerating audio sessions,
reading peak levels, and setting per-app and system volume.

### .NET 8 runtime, WPF and Windows Forms

Copyright © .NET Foundation and Contributors. MIT License.
<https://github.com/dotnet/runtime>

`build.ps1` publishes self-contained by default, so the released executable
bundles the .NET runtime and the desktop libraries.

## Used to build the installer

### Inno Setup 6

Copyright © Jordan Russell, portions copyright © Martijn Laan.
Inno Setup License (a modified BSD-style licence that permits distributing
the installers it produces). <https://jrsoftware.org/isinfo.php>

`installer\TeamsAudioDucking.iss` is compiled with Inno Setup, and the
resulting setup executable embeds Inno Setup's installer engine.

## Everything else

The application code in `src\` is original to this project. It calls three
Windows API functions directly (`NtQueryInformationProcess`,
`RegNotifyChangeKeyValue` and `DestroyIcon`); those declarations describe
Microsoft's published signatures.

If you believe any code in this repository should carry someone else's
copyright or licence, please open an issue and it will be attributed or
rewritten.
