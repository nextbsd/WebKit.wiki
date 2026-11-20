# Dependency Audit

Target cmake flags for the minimal build:
```
-DPORT=GNUstep
-DCMAKE_BUILD_TYPE=Release
-DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++
-DUSE_GSTREAMER=OFF -DENABLE_VIDEO=OFF -DENABLE_WEB_AUDIO=OFF
-DENABLE_WEB_CODECS=OFF -DENABLE_SPEECH_SYNTHESIS=OFF
-DENABLE_MEDIA_STREAM=OFF -DENABLE_MEDIA_RECORDER=OFF
-DUSE_SOUP=OFF -DUSE_CURL=ON
-DUSE_AVIF=OFF -DUSE_JPEGXL=OFF -DUSE_WOFF2=OFF
-DENABLE_SPELLCHECK=OFF -DUSE_LIBHYPHEN=OFF
-DENABLE_INTROSPECTION=OFF -DENABLE_DOCUMENTATION=OFF
-DENABLE_JOURNALD_LOG=OFF -DUSE_LIBBACKTRACE=OFF
-DENABLE_BUBBLEWRAP_SANDBOX=OFF -DUSE_ATK=OFF
-DENABLE_GAMEPAD=OFF -DENABLE_WEBXR=OFF -DENABLE_MINIBROWSER=OFF
-DCMAKE_INSTALL_PREFIX=/System
-DCMAKE_INSTALL_LIBDIR=Library/Libraries
-DCMAKE_INSTALL_INCLUDEDIR=Library/Headers
```

### Deps — expected on NextBSD already
| Dep | Why already there |
|---|---|
| clang / clang++ | System compiler |
| libdispatch | NextBSD base |
| zlib | Base |
| libxml2, libxslt | Base / X11 deps |
| libsqlite3 | Base |
| libpng, libjpeg | X11 deps |
| libfreetype, libfontconfig | GNUstep font stack |
| libharfbuzz | GNUstep text stack |
| libxkbcommon | X11/WindowServer |
| libdrm | Graphics stack |
| libcurl | Base (replaces libsoup) |
| icu | Likely present; version TBC |

### Deps — may need nextbsd-webkit-support
| Dep | Notes |
|---|---|
| libepoxy | OpenGL function loader; check if already in graphics stack |
| libgcrypt + libtasn1 | Crypto; not GNOME but needs verification |
| libwebp | Probably absent from base |
| ninja | Build tool only, not shipped |
| ruby | WebKit build scripts; not shipped |
| gperf, unifdef | Build tools only |
| icu (specific version) | May need a pinned version |

**libsoup is explicitly excluded.** NSURLSession (GNUstep Foundation) or libcurl (-DUSE_CURL=ON) handles HTTP.
**GLib is explicitly excluded.** No GNOME dependency chain.

This list is a first-pass estimate. The authoritative list comes from the first cmake configure run on the XPS; see [[Build]].
