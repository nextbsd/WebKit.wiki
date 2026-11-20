# Port Structure

All GNUstep-specific files live under `gnustep/` subdirectories. Upstream code is never modified.

```
Source/
  WebCore/
    platform/
      gnustep/          ← graphics, font, clipboard, pasteboard
        GraphicsContextGNUstep.mm
        FontGNUstep.mm
        PlatformScreenGNUstep.mm
  WebKit/
    Platform/
      gnustep/          ← threading, run loop, IPC primitives
    UIProcess/
      gnustep/          ← WKWebView ObjC class, window integration
        WKWebView.mm
        WKWebViewConfiguration.mm
        WKNavigationDelegate.mm
    WebProcess/
      gnustep/          ← web process bootstrap
  WTF/
    wtf/
      gnustep/          ← base platform shims (threads, time, logging)
CMakePorts/
  GNUstep.cmake         ← port cmake entry point
```

### What replaces what (Mac → GNUstep)
| Mac (CF/NS) | GNUstep |
|---|---|
| CFNetwork / NSURLSession | GNUstep Foundation NSURLSession |
| CoreGraphics | GNUstep drawing / Cairo via libs-back |
| CoreText | HarfBuzz + FreeType (already in NextBSD) |
| CFRunLoop | NSRunLoop |
| Dispatch / libdispatch | libdispatch (NextBSD ships it) |
| OSLog | NSLog / syslog |
| CFPreferences | NSUserDefaults |
