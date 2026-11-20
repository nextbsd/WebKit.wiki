# nextbsd/WebKit

PORT=GNUstep — a native GNUstep port of WebKit modeled on PORT=Mac.

## Principles
- Mirror the Mac port's architecture; substitute GNUstep Foundation/AppKit where macOS uses CF/NS private frameworks
- All GNUstep-specific code lives under `gnustep/` platform subdirectories — upstream Mac/WPE/GTK paths are never modified
- No GNOME dependencies (no GLib, no libsoup, no GStreamer); use NSURLSession/libcurl for networking
- Start minimal: get a page rendering before adding features

## Repository layout
See [[Port-Structure]] for the full directory plan.
See [[Dep-Audit]] for what WebKit needs and how each dep is satisfied on NextBSD.
See [[Build]] for the cmake configuration and build instructions.
