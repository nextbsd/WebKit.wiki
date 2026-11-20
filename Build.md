# Build

## Prerequisites
Build nextbsd-webkit-support first (see that repo's wiki).

## Configure
From the cloned nextbsd/WebKit directory:
```sh
cmake -S . -B ../webkit-build -G Ninja \
  -DPORT=GNUstep \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ \
  -DUSE_SOUP=OFF -DUSE_CURL=ON \
  -DUSE_GSTREAMER=OFF -DENABLE_VIDEO=OFF -DENABLE_WEB_AUDIO=OFF \
  -DENABLE_WEB_CODECS=OFF -DENABLE_SPEECH_SYNTHESIS=OFF \
  -DENABLE_MEDIA_STREAM=OFF -DENABLE_MEDIA_RECORDER=OFF \
  -DUSE_AVIF=OFF -DUSE_JPEGXL=OFF -DUSE_WOFF2=OFF \
  -DENABLE_SPELLCHECK=OFF -DUSE_LIBHYPHEN=OFF \
  -DENABLE_INTROSPECTION=OFF -DENABLE_DOCUMENTATION=OFF \
  -DENABLE_JOURNALD_LOG=OFF -DUSE_LIBBACKTRACE=OFF \
  -DENABLE_BUBBLEWRAP_SANDBOX=OFF -DUSE_ATK=OFF \
  -DENABLE_GAMEPAD=OFF -DENABLE_WEBXR=OFF -DENABLE_MINIBROWSER=OFF \
  -DCMAKE_INSTALL_PREFIX=/System \
  -DCMAKE_INSTALL_LIBDIR=Library/Libraries \
  -DCMAKE_INSTALL_INCLUDEDIR=Library/Headers \
  -DCMAKE_INSTALL_DATADIR="Library/Application Support" \
  -DLIB_INSTALL_DIR=/System/Library/Libraries \
  -DEXEC_INSTALL_DIR=/System/Library/Tools \
  -DLIBEXEC_INSTALL_DIR=/System/Library/Libraries/webkit-gnustep
```

## Build and install
```sh
ninja -C ../webkit-build
ninja -C ../webkit-build install
```

Installs WebKit.framework to `/System/Library/Frameworks/`.

## First configure run
The first cmake run will fail on missing deps. Each missing dep goes into nextbsd-webkit-support. Record failures in that repo's [[Dep-Log]] page.
