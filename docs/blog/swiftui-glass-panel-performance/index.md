# Keeping a glass SwiftUI panel steady on macOS

How Flare sizes a floating Mac chat, keeps text legible over a busy desktop and runs a brief Metal effect without making the window resize as replies arrive.

[Flare](https://aayush9029.github.io/flare-releases/blog/swiftui-glass-panel-performance/) · Aayush Pokharel · 2026-12-13

In a floating SwiftUI chat, the window should keep the size you chose while the answer grows inside it. Flare gives AppKit control of the panel frame, places one glass surface behind the conversation and limits its custom refraction effect to the welcome screen.

![A rounded glass Flare panel showing a flight from Toronto to Vancouver, the hourly forecast and the composer](https://aayush9029.github.io/flare-releases/media/hero.webp)

## Who decides how tall the window should be?

A reply can start as one line and grow into a flight card, a forecast and a paragraph. The transcript needs a new height several times during that exchange. Asking the entire window to find a new preferred size on each update adds a measurement of the conversation to the work of drawing it.

Flare hosts the SwiftUI root in an `NSHostingView`. The app sets `sizingOptions` to `[]` and supplies an initial frame. The resizable `NSPanel` owns the available space. Inside it, the composer has layout priority and a [scroll view holds the transcript](https://aayush9029.github.io/flare-releases/blog/swiftui-chat-scroll-performance/).

This choice fits a utility you place beside another app. For a small dialog that should grow to fit its contents, automatic sizing can still be useful.

## Why can a rounded panel show square corners?

Look closely at the corner over a dark part of the desktop. If only the foreground has a rounded mask, a square of the underlying material can still show through. Flare applies the same continuous corner curve and radius to the hosted content and the enclosing `NSGlassEffectView`. Both layers clip to their bounds.

The harder test is the middle of the panel. Move a paragraph over another window full of text. A pale layer behind the chat softens the background in light mode. With Reduce Transparency or Increase Contrast on, that layer becomes opaque.

## When does the Metal effect stop?

Open an empty chat and watch the app icon and name. A narrow band of refraction travels outward from below them. Its keyframe animation ends after 0.62 seconds. At the last frame, SwiftUI disables the layer effect. Reduce Motion, Reduce Transparency and Low Power Mode each skip the effect.

There’s one more place to check for unwanted movement. Drag the edge of the [floating panel](https://aayush9029.github.io/flare-releases/blog/floating-chatgpt-mac/) to a width between two choices in Settings, then let go. Flare records the nearest preset in the window host before telling Settings. The returning preference update sees the same value, so it doesn’t reposition the window a second time.
