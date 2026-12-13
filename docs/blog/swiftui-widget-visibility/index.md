# How to refresh SwiftUI widgets only while visible

Two Sound cards can share one status check. Learn how Flare stops polling when you scroll away and keeps a late read from undoing a change to your volume.

[Flare](https://aayush9029.github.io/flare-releases/blog/swiftui-widget-visibility/) · Aayush Pokharel · 2026-12-13

A SwiftUI widget can stay in the view hierarchy long after you’ve scrolled past it. Flare starts checking Mac device status only when the card is in the visible part of the conversation and the chat window is on screen. When the last card watching that setting leaves, the checks stop.

[A Mac Sound card above separate controls for a lamp and the living room thermostat in Flare](https://aayush9029.github.io/flare-releases/media/controls.mp4)

The Sound card at the top uses Flare’s Mac device monitor. The lamp and thermostat use [actions supplied by a connected tool](https://aayush9029.github.io/flare-releases/blog/mac-widgets-mcp/). Those controls can sit together in one reply without sharing a refresh schedule.

## Why wait a tenth of a second?

When a [conversation opens at the bottom](https://aayush9029.github.io/flare-releases/blog/swiftui-chat-scroll-performance/), SwiftUI can briefly lay out the first messages before settling on the last one. Starting every status check on appearance would wake up old cards on the way past.

Flare uses `onScrollVisibilityChange` with a 1% threshold and checks that AppKit considers the window visible and at least partly uncovered. The two conditions must hold together for 100 milliseconds. Scrolling the card away during that delay cancels the pending start.

## What if the same control appears twice?

Ask for the volume, then ask for it again a few messages later. If both Sound cards are on screen, one task reads the current setting for both. Flare groups the cards by thread, provider destination, device setting and the current presentation of the panel. Each card keeps its own identity.

The task reads the status, then waits two seconds before checking sound again. Storage gets a minute between checks. When you scroll past both cards, Flare drops their shared reading. Returning starts a fresh check. A saved card can briefly show its earlier value while that check runs.

## Keep a slow status check from undoing a click

Suppose a status request starts while the Mac is muted. You click Unmute and the change succeeds. Then the earlier request comes back reporting silence.

Flare records a revision number before each read. A successful action updates the visible cards and advances that number. The older result no longer matches, so the monitor discards it.

One test holds that status response until the second card shows the change, then releases it. Another removes both viewers and advances a test clock by five minutes. It checks that no further reads occur and that background checks leave the original chat messages intact.
