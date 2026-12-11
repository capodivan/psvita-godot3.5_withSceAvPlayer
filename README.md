# psvita-godot3.5_withSceAvPlayer
**Experimental** Godot 3.5 PS Vita export template with hardware MP4 (H.264) video playback using SceAvPlayer.

I didn't write it myself; I compiled and tested it. Claude (Anthropic's AI) did 99% of the work.

## Files
- **vita_release.zip**: the export template. Back up your original, then place this one in `%APPDATA%\Godot\templates\<your version>\`
- **VitaVideo.gd**: example node to play videos. Instructions (in Spanish) are inside the file.
- **VitaVideo.zip**: source code and Docker build scripts.

## Notes
- MP4 audio is not played; use a separate .ogg file.
- No seeking or video duration.
- Add `*.mp4` to the non-resource export filter.
- The engine is built from godot-vita's current source (3.7-dev), used with the 3.5 editor.

## Credits
- [Godot Engine](https://godotengine.org/license): MIT License, © Juan Linietsky, Ariel Manzur and contributors
- [godot-vita](https://github.com/SonicMastr/godot-vita) by SonicMastr and contributors
- [PVR_PSP2](https://github.com/GrapheneCt/PVR_PSP2) by GrapheneCt (graphics modules)
- [VitaSDK](https://vitasdk.org) team
