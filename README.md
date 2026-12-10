[![](https://img.youtube.com/vi/Fng3Wvtj_-I/0.jpg)](https://youtu.be/Fng3Wvtj_-I)

Mod for [Wayfinder][wf] that adds a custom software app to Fiona's computer that plays Bad Apple.

[Download here][dl]

**Installing**:
1. Install [Wayfinder][wf] and run it at least once so it creates its folders and unpacks game files.
2. [Download][dl] the archive and unpack it into the root folder of the game:
   ```
   C:\Program Files (x86)\Steam\steamapps\common\Neverway Prologue
   ```

**Building**: `build.py` does everything in one go including mod installation.

**Requirements**: [Python][py], [FFmpeg][ff] in PATH, [yt-dlp][ytd] and NET 8 SDK.

**Optional**: create `userConfig.json` with `{"NEVERWAY_PATH":""}` if the game was installed outside
of default Steam folder.

**How**: in short, the mod is a giant animated sprite, a .wav file and a SoftwareAsset patched into
ComputerStateMachine. I probably should've used VideoPlayer. Also video frame quantization in
build.py is useless, the game does that with a shader. I didn't really know what I was doing when
writing this, but it works, so I'll leave like this.

> [!WARNING]
> It crashes when the game tries to render sprite from atlas texture beyond first, i.e.
> `MyAtlas001.qoi` because it does not get loaded. Haven't solved that one yet.
>
> As a workaround, you can simply increase `ATLAS_SIZE` in `build.py` so everything would fit on one
> texture.

[wf]: https://github.com/Echoviax/wayfinder
[dl]: https://github.com/xfnty/neverway-bad-apple/releases/latest
[py]: https://www.python.org/downloads
[ff]: https://www.ffmpeg.org/download.html
[ytd]: https://pypi.org/project/yt-dlp
