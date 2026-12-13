# How Flare delivers automatic Mac updates with Sparkle

Flare checks for updates in the background. A signed feed tells the installed app which build is newer and how to verify the disk image it downloads.

[Flare](https://aayush9029.github.io/flare-releases/blog/sparkle-automatic-updates-mac/) · Aayush Pokharel · 2026-12-13

If you installed Flare before it included Sparkle, [download the current Mac release](https://github.com/Aayush9029/flare-releases/releases/latest) once. Quit the old copy, open the disk image and replace Flare in Applications. Launch it from Applications. That copy can check for future releases itself.

## When does an update install?

Flare enables automatic checking and installation in its published builds. You can keep using the app while an update downloads. Sparkle can finish installing when you quit. Hiding the floating chat with ⇧⌘Space leaves the app running. Use **Quit Flare** from the menu bar when you want to close it.

Sparkle can also present a standard update alert, for example when an update needs attention or the app stays open for a long time. See [Sparkle’s automatic update settings](https://sparkle-project.org/documentation/customization/) for the behavior behind those choices.

## Why sign a download twice?

The two checks answer different questions. The Developer ID signature identifies the developer of the Mac app. Apple’s notarization and stapling steps happen during packaging. Sparkle then verifies the exact bytes of the download against an update key that shipped in the installed copy.

The order matters. Stapling changes the disk image. A signature made just before that step would describe different bytes from the ones a customer actually downloads.

## How does the update feed find a new build?

Flare publishes an [appcast](https://github.com/Aayush9029/flare-releases/releases/latest/download/appcast.xml) beside the disk image. The feed has a stable address. Each entry points to a particular versioned download. The entry includes an integer build number, a human-readable version, the minimum macOS version, the file size and its signature.

![A Flare card showing example build, test and deployment stages](https://aayush9029.github.io/flare-releases/media/guides/deployment-pipeline-stages.webp)

The card illustrates the process with sample data. In the release job, the appcast gets its own signature. The public publisher checks both artifacts and compares the uploaded files with the local digests before making the release visible. That keeps a half-uploaded release out of the update path.

If you’re implementing this yourself, start with [Sparkle’s publishing guide](https://sparkle-project.org/documentation/publishing/). Test the installed build against the next one. A fresh install alone won’t exercise the update path.
