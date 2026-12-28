# Native macOS `AVFoundationPlayer` Core for Kodi

This branch adds a native Objective-C++ `IPlayer` backend (`CAVFoundationPlayer`) for Kodi on macOS (`TARGET_DARWIN_OSX`), built exclusively on Apple's official `AVFoundation` (`AVPlayer`, `AVPlayerLayer`, `AVContentKeySession`) and `QuartzCore` frameworks.

## Architecture

- **`xbmc/cores/AVFoundationPlayer/`**: Implements `IPlayer` using Apple's `AVFoundation` pipeline:
  - Hardware-accelerated HLS / MP4 video & audio playback via `AVPlayer` and `AVPlayerLayer`.
  - Official Apple FairPlay Streaming key exchange via `AVContentKeySession` and `AVContentKeySessionDelegate` (all key handling remains strictly within Apple's OS framework).
  - Transport controls (play, pause, seek, speed/tempo, volume/mute), Kodi resume bookmarks, and native audio & subtitle track switching via `AVMediaSelectionGroup`.
- **`xbmc/windowing/osx/`**: Hosts `AVPlayerLayer` as a layer-backed underlay view beneath `OSXGLView` inside Kodi's `NSWindow`, setting the OpenGL surface opacity to transparent while active so Kodi's native GUI/OSD renders cleanly over video.
- **`xbmc/cores/playercorefactory/`**: Registers `AVFoundationPlayer` as a built-in macOS player core and auto-selects it when a `CFileItem` sets `avfoundation.enabled = "true"`.
- **`xbmc/guilib/`**: Exposes the boolean InfoBool `System.HasAVFoundationPlayer` so Python add-ons can detect support cleanly.

## Add-on `ListItem` Properties

| Property | Description |
| :--- | :--- |
| `avfoundation.enabled` | Set to `"true"` to route playback to `AVFoundationPlayer`. |
| `avfoundation.drm_mode` | `"fairplay"` or `"none"` (default `"fairplay"` if license + cert are set). |
| `avfoundation.license_url` | FairPlay KSM license server URL. |
| `avfoundation.cert_b64` | Base64-encoded FairPlay application certificate (DER). |
| `avfoundation.cert_url` | Optional certificate URL (used if `cert_b64` is omitted). |
| `avfoundation.headers` | JSON object of HTTP headers for `AVURLAsset` manifest requests. |
| `avfoundation.license_headers` | JSON object of HTTP headers for license POST requests. |
| `avfoundation.license_body_template` | Optional POST body template supporting `{SPC_B64}` or `{SPC_B64_URL}` placeholders (if omitted, raw binary SPC bytes are posted). |
| `avfoundation.license_content_type` | Optional `Content-Type` header for license POSTs. |
| `avfoundation.license_json_path` | Optional dot-separated JSON path to the base64 CKC response. |
| `avfoundation.cid_mode` | `"stripped"` (default, strips `skd://` with fallback to full URI) or `"full"`. |

## Quick Add-on Example

```python
import json
import xbmc
import xbmcgui

if xbmc.getCondVisibility('System.HasAVFoundationPlayer'):
    li = xbmcgui.ListItem(path=hls_manifest_url)
    li.setProperty('avfoundation.enabled', 'true')
    li.setProperty('avfoundation.drm_mode', 'fairplay')
    li.setProperty('avfoundation.license_url', license_server_url)
    li.setProperty('avfoundation.cert_b64', app_cert_base64)
    li.setProperty('avfoundation.headers', json.dumps({'User-Agent': 'MyAddon/1.0'}))
    xbmc.Player().play(hls_manifest_url, li)
```

## Installing the Prebuilt macOS `.dmg`

1. Download the latest `.dmg` from the [Releases](https://github.com/himanshukadian/xbmc/releases) page and drag `Kodi.app` to `/Applications`.
2. Because the community build is not notarized with an Apple Developer ID, clear the macOS quarantine attribute before launching:
   ```bash
   xattr -cr /Applications/Kodi.app
   ```

## Building on macOS (Apple Silicon)

```bash
cd tools/depends
./bootstrap
./configure --host=aarch64-apple-darwin --with-platform=macos --enable-debug=no
make -j$(getconf _NPROCESSORS_ONLN)

cd ../..
make -C tools/depends/target/cmakebuildsys
make -j$(getconf _NPROCESSORS_ONLN) -C build
make -C build dmg
```

## License

This work is a modification of Kodi and is licensed under **GPL-2.0-or-later**, matching upstream Kodi (`LICENSES/README.md`).
