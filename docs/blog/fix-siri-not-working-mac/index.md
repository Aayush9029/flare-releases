# How to fix Siri when it stops working on your Mac

Click Siri in the menu bar and ask a simple question. What happens next tells you whether to check your connection, microphone, speakers or search settings.

[Flare](https://aayush9029.github.io/flare-releases/blog/fix-siri-not-working-mac/) · Aayush Pokharel · 2026-12-13

Try “What’s the weather in Vancouver?” It gives Siri a specific city, so the test works even if you haven’t shared your location. Start with the Siri icon in the menu bar or hold the microphone key. That takes the wake phrase out of the test.

## Nothing opens

Open **System Settings → Siri**. On macOS 26 the pane may be called **Apple Intelligence & Siri**. If Siri is off, [enable it and add it to the menu bar](https://aayush9029.github.io/flare-releases/blog/turn-on-siri-mac/). If clicking works and the keyboard doesn’t, [check for a shortcut conflict](https://aayush9029.github.io/flare-releases/blog/change-siri-keyboard-shortcut/).

If you can’t turn Siri on, check [Siri restrictions in Screen Time](https://support.apple.com/guide/mac-help/change-siri-restrictions-settings-screen-z25xrnykpuln/mac). On macOS 27, open **System Settings → Screen Time → Content & Privacy Restrictions → Siri**. For a child’s Mac, the family organizer may manage that setting.

## Siri opens but the question fails

Open a new webpage in Safari. If it won’t load, check **System Settings → Network** and restore the connection first. If sites load but unrelated questions keep failing, look for a Siri outage on [Apple’s System Status page](https://www.apple.com/support/systemstatus/).

Now [type the same question](https://aayush9029.github.io/flare-releases/blog/type-to-siri-mac/). Compare what you see and hear.

- **You get a forecast only when you type.** [Test the selected microphone](https://aayush9029.github.io/flare-releases/blog/siri-not-hearing-me-mac/), especially if you just connected headphones.
- **The forecast appears when you speak, but the room stays quiet.** [Check spoken responses and sound output](https://aayush9029.github.io/flare-releases/blog/siri-no-sound-mac/).

## Siri answers questions but can’t find a file

Search for the file by name in Spotlight. Try a distinctive title you can verify in Finder. If Spotlight also misses it after a software update or a move to a new Mac, the search index may still be building.

[Apple’s Siri troubleshooting guide](https://support.apple.com/guide/mac-help/if-siri-doesnt-work-as-expected-mchl4e4b758d/mac) explains why that affects Siri. [Spotlight indexing](https://support.apple.com/en-us/102321) can take hours or days. Look for a progress indicator at the top of Spotlight, then try the same file once indexing finishes.

If Spotlight finds the file but Siri misses everything in one app, check **System Settings → Siri → Excluded Apps** on macOS 27. Review [what Siri can access](https://support.apple.com/guide/mac-help/siri-settings-on-mac-mchl3fd7fc15/mac) before changing any exclusions.
