![GitHub Release Downloads](https://img.shields.io/github/downloads/JDawgTechie/MMI-Converter/total?color=a855f7&labelColor=1e293b)

# MMI Converter

MMI Converter is a Windows utility for converting original LaserActive `.mmi` disc images to smaller Motion JPEG `.mjmmi` playback images for the Sega Mega-LD and NEC LD-ROM² PACs.

![MMI Converter showing the main window with two sample discs, estimated output sizes, and the JPEG quality slider](docs/images/mmi-converter.png)

*Example queue with sample disc images and size estimates.*

## Download

Both Windows x64 builds are available on the [Releases page](https://github.com/JDawgTechie/MMI-Converter/releases/latest).

| Build | Runtime |
| --- | --- |
| Self-contained | Includes .NET. No separate runtime installation is needed. |
| Requires .NET 10 | Smaller download. Requires the [.NET 10 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/download/dotnet/10.0). |

Extract the ZIP and open `MMI Converter.exe`. The release includes `SHA256SUMS.txt` for verifying the ZIPs. To play converted discs, use the [ares build with Motion JPEG LaserActive support](https://github.com/JDawgTechie/ares/releases).

## Usage

1. Open or drag one or more Sega Mega-LD or NEC LD-ROM² `.mmi` files into the queue.
2. Wait for the size estimates and select a JPEG quality from 80 to 100. **Quality 94** is the recommended starting point.
3. Convert the discs. Each output keeps its original base name and is saved beside the source with the `.mjmmi` extension. If that destination already exists, the converter reports a conflict and preserves the existing file.
4. Open the converted discs in the Motion JPEG ares build linked above.

Original captures with 910 × 525 RGB QON video are supported. Conversion preserves game and audio data and compresses the video. Keep the original `.mmi` files for archival use because the video compression is lossy. A conversion temporarily needs space for encoded data beside the source.

## Requirements

### Requirements to run the application

- A 64-bit Windows PC running a [version of Windows supported by .NET 10](https://learn.microsoft.com/en-us/dotnet/core/install/windows#supported-versions).
- For the **Requires .NET 10** build, install the [Microsoft .NET 10 Windows Desktop Runtime for x64](https://dotnet.microsoft.com/download/dotnet/10.0). The **Self-contained** build includes the runtime.
- Free space beside the source disc image for the output and temporary conversion files. The encoder and FFmpeg are included.

### Requirements to build the application

- Windows with [Visual Studio 2026](https://visualstudio.microsoft.com/), the **.NET desktop development** workload, and the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).
- Keep the checked-in `Native` and `ThirdParty` folders with the project. The standard build uses the bundled native tools. Rebuilding those tools separately uses the toolchains described below.

## Build from source

Open `MMI Converter.slnx` in Visual Studio with the .NET desktop development workload and .NET 10 SDK. Build the solution in Release. The single-file build that requires .NET 10 appears in `bin/Release`, and the self-contained build appears in `bin/Release/Self-contained`.

Keep `Native` and `ThirdParty` with the project. They contain the native build inputs, license notices, and the FFmpeg source archive. A normal Release build uses Visual Studio's shared NuGet cache and bundles the app as part of the build.

The project builds with the included native binaries. To rebuild the encoder, use `Native/Build-Encoder.ps1` with the MSYS2 CLANG64 toolchain. The included libjpeg-turbo static library and header come from the CLANG64 libjpeg-turbo 3.2.1 package. See `ThirdParty/Build-FFmpeg.sh` for the FFmpeg build.

## Licenses and third-party software

The application is licensed under the [MIT License](LICENSE). Third-party components retain their own licenses.

This software uses [FFmpeg](https://ffmpeg.org/) under the [GNU LGPL 2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). The [matching FFmpeg 9.1 source archive and build recipe](MMI%20Converter/ThirdParty/FFmpeg-source.zip) are available here and through the in-app Settings information button.

libjpeg-turbo encodes the JPEG frames, and FFmpeg independently checks sampled output frames. The native helpers are embedded in the application and launched from a temporary directory, so a separate FFmpeg installation is unnecessary.

See the [third-party notices](MMI%20Converter/ThirdParty/Notices.txt) for details and attribution, including the MIT-licensed MMI/QON utilities from MukiEX's mmidsc project.
