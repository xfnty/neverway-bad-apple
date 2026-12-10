![](sc.jpg)

Mod for [Wayfinder][wf] that adds a custom software app to Fiona's computer that plays Bad Apple.

[Download here][dl]

**Installing**:
1. Install [Wayfinder][wf] and run it at least once so it could create all folders and unpack game files.
2. [Download][dl] the archive and unpack it into the root folder of the game:
   ```
   C:\Program Files (x86)\Steam\steamapps\common\Neverway Prologue
   ```

**Building**: `build.py` does everything in one go including mod installation.

**Requirements**:
- [Python][py]
- [FFmpeg][ff]
- [yt-dlp][ytd]
- .NET 8 SDK

**Optional**: create `userConfig.json` with `{"NEVERWAY_PATH":""}` if the game was installed outside of default Steam folder.

**How**: in short, the mod is a giant animated sprite, a .wav file and a SoftwareAsset patched into ComputerStateMachine. I probably should've used VideoPlayer. Also video frame quantization in build.py is useless, the game does that with a shader. It's a PoC, I didn't care about code quality.

[wf]: https://github.com/Echoviax/wayfinder
[dl]: https://github.com/xfnty/neverway-bad-apple/releases/latest
[py]: https://www.python.org/downloads
[ff]: https://www.ffmpeg.org/download.html
[ytd]: https://pypi.org/project/yt-dlp