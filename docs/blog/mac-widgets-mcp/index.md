# How to control your Mac from a Flare chat

Start with Music, try a reminder, then connect a shortcut or an MCP server. The same conversation can hold a player, a checklist and a set of buttons.

[Flare](https://aayush9029.github.io/flare-releases/blog/mac-widgets-mcp/) · Aayush Pokharel · 2026-12-13

Press ⇧⌘Space and ask “What’s playing in Music?” Try **Pause** on the player that appears. The button changes to **Play**. Click again to resume the track. You can also [skip back ten seconds](https://aayush9029.github.io/flare-releases/blog/apple-music-mini-player-mac/) to hear a line again.

![Golden Hour by Kacey Musgraves in Music and three songs with album artwork in Up Next](https://aayush9029.github.io/flare-releases/media/music.webp)

## Can I play a YouTube video?

Ask “Play Apple’s Bring widgets to life talk on YouTube.” Flare can search by title or take a link. Click the cover to open the original video. With [mpv](https://mpv.io/) and [yt-dlp](https://github.com/yt-dlp/yt-dlp) installed, you can pause and resume from chat. Homebrew users can install both with `brew install mpv yt-dlp`. If the video needs a sign-in, choose **Open** on the card.

## Can I plan a trip in chat?

Ask “When does my flight land in Vancouver, and what’s the weather like then?” Include your [flight number and date](https://aayush9029.github.io/flare-releases/blog/flight-status-mac/). Use a model with web search or a connected flight tracker for the latest arrival time.

![A sample flight from Toronto to Vancouver above the hourly forecast](https://aayush9029.github.io/flare-releases/media/hero.webp)

While Flare answers, ask “Can we fit in Ridge Trail before dinner?” Press ↩ to queue the question. The first time you [check your schedule](https://aayush9029.github.io/flare-releases/blog/calendar-free-time-mac/), macOS asks for Calendar access. Requested event details can reach the provider you picked.

## Can I check Bitcoin and my stocks?

Try “Check Bitcoin, Apple and Nvidia. Show the latest prices and daily changes.” Use a model with web search or connect a market data tool. For a [Bitcoin and stock watchlist](https://aayush9029.github.io/flare-releases/blog/bitcoin-stock-watchlist-mac/), ask for the quote time and source beside each price.

## Which buttons change something on my Mac?

Ask “Show my weekend reminders and add a counter for packed bags.” Checking a reminder marks it complete in Apple Reminders. Pressing **+** changes the bag count in this chat.

Try “Show my volume and living room controls.” The volume slider changes your Mac’s sound. To control a lamp or thermostat, first connect a server that can adjust it. Flare refreshes supported controls when you return to them.

[Changing Mac volume, lamp brightness and the living room temperature in one reply](https://aayush9029.github.io/flare-releases/media/controls.mp4)

You can also draw a travel timeline or a [daily steps chart](https://aayush9029.github.io/flare-releases/blog/weekly-activity-charts-mac/) from figures you supply. For changing data, ask Flare to fetch it from a connected service first. A chart of the numbers you typed will keep those numbers.

## Can I make my own widget controls?

Try “Make a release note form with a button that copies the summary to my clipboard.” Flare can [connect the button to an existing tool](https://aayush9029.github.io/flare-releases/blog/mcp-widget-form-actions/). For a custom workflow, ask it to write a reusable Bash, AppleScript or JavaScript for Automation file. You can ask it to list, read, edit, run or delete your scripts later.

Review the code and its arguments. **Scripts run with your Mac account’s permissions.** The review shows whether the result goes to your model. A button can reuse a reviewed script with the current form values. Changing the file disconnects existing controls until you ask Flare to reconnect them.

## How do I add a shortcut?

Create a shortcut in Apple Shortcuts. Give it a distinct name, such as “Deep Work.” In Flare, ask “Give me buttons for my Deep Work shortcut and for playing Music.” Click **Deep Work** and check the shortcut name before running it.

## How do I connect an MCP server?

1. Open **Settings → Tools**. Choose **Latch**, **iMCP** or **Add Server…**.
2. For a local server, enter its executable path and put each argument on a separate line. For a remote server, enter its Streamable HTTP URL and a bearer token if needed.
3. Choose **Save & Connect**. If the other app asks for permission, approve the connection there. Expand the server in Flare to see the tools it offers.

**An enabled server gives every agent access to all of its tools.** Calls from chat, voice and widget buttons can change or delete data immediately. Enable only servers you trust. Switch a server off in Settings to prevent further calls.

If you have a server that controls your lights, ask “Show my lights with a brightness slider next to my Deep Work shortcut.” In this example the Studio server receives the lamp name and brightness when you release the slider. The built-in Shortcuts action asks before it runs.

[Adjusting two living room lights with the same brightness slider](https://aayush9029.github.io/flare-releases/media/tools.mp4)

Latch results stay on this Mac. Reveal the fields in the card when you need them. The selected model gets a status message.
