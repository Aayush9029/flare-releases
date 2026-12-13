# How to play and pause YouTube from a Mac chat

Play a YouTube link or search by title in Flare. Set up mpv and yt-dlp, pause a talk while taking notes, and open videos that require a browser sign-in.

[Flare](https://aayush9029.github.io/flare-releases/blog/youtube-playback-mac/) · Aayush Pokharel · 2026-12-13

Paste a public YouTube link into Flare and ask “Play this video.” With **mpv** and **yt-dlp** installed, the video plays in a separate window. Click **Pause** in the chat to take notes and **Play** to pick up where you left off.

## Set up the player

Flare includes a script called `play-media.sh`. It uses [mpv](https://formulae.brew.sh/formula/mpv) to play video and [yt-dlp](https://formulae.brew.sh/formula/yt-dlp) to find the stream. If you use Homebrew, open Terminal and run this command once.

```sh
brew install mpv yt-dlp
```

Try [Apple’s WWDC23 talk on interactive widgets](https://www.youtube.com/watch?v=0HjcK4sfItk). Copy the link, press ⇧⌘Space, paste it, and ask Flare to play it. Look for the title and channel on the card. Click the cover to open the source in your browser.

Flare uses the same basic card layout for different kinds of media. In this music example, **Play** sits below the artist. A YouTube card can show the video thumbnail and channel in those same positions.

![Example media card for Go Outside! by Alessia Cara with cover art and a Play button](https://aayush9029.github.io/flare-releases/media/guides/media.webp)

## What if I only know the title?

Try “Play Bring widgets to life from WWDC23 on the Apple Developer YouTube channel.” The bundled player’s YouTube search uses the first result. If you need a particular recording, ask for a link first, check the channel, then play that link. Two conference sessions can have nearly identical titles.

## Why do I see Open instead of Play?

A video can work in a signed-in browser and fail in a separate player. Flare doesn’t import browser cookies. Choose **Open** to watch there. You can also get this button if a player dependency is missing. If a title search fails before a card appears, try the full public link.

The original bundled player can start YouTube playback directly. Flare asks you to [review the code](https://aayush9029.github.io/flare-releases/blog/mac-control-panel-scripts/) if you edit the script or use a model that sends tool requests as plain text.
