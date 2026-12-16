# Third-party notices and source links

The Auralis WPF application and shared Rust core are MIT-licensed. Bundled programs and libraries retain their upstream terms. No upstream endorsement is claimed.

- mpv `v0.41.0-1151-g9d144e57b`: GPL. Corresponding source: https://github.com/mpv-player/mpv/tree/9d144e57b6 . Windows build recipes and dependency versions: https://github.com/shinchiro/mpv-winbuild-cmake/releases/tag/20261013 and https://github.com/shinchiro/mpv-winbuild-cmake .
- FFmpeg `N-127491-g0eeb79fcc`: GPL-3.0-or-later build. Source: https://github.com/FFmpeg/FFmpeg/tree/0eeb79fcc . Build recipes and bundled dependency sources are in the same mpv-winbuild-cmake repository. Run `engine/ffmpeg.exe -buildconf` for the exact enabled configuration.
- yt-dlp `2026.08.19`: Unlicense and bundled third-party notices. Source: https://github.com/yt-dlp/yt-dlp/tree/2026.08.19 . See the upstream release notices for its Python/PyInstaller and component terms.
- Deno `2.9.7`: MIT. Source: https://github.com/denoland/deno/tree/v2.9.7 .
- .NET runtime `8.0.31`: MIT and third-party component terms. Source: https://github.com/dotnet/runtime/tree/v8.0.31 and https://github.com/dotnet/wpf .
- `d3dcompiler_43.dll` is an unmodified Microsoft runtime distributed by the upstream Windows mpv build; it is not relicensed by Auralis.

Licence texts are in `licenses/`. Auralis application source is not included in this release; no signing keys or Cookie files are included.

The optional DLSS companion is a separate community package under its own MIT and NVIDIA/component terms. It includes a modified, unsigned neural runtime and is not included in the Store package. Preserve its `EXPERIMENTAL_RUNTIME_NOTICE.txt`, `THIRD_PARTY.md`, licence folder and package manifest. Source: https://github.com/2600th/dlss5-video-player . No official NVIDIA integration or frame-generation support is claimed by the Auralis main player.
