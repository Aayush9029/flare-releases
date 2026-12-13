# How to check Private Cloud Compute activity on a Mac

The Apple Intelligence Report can show requests sent to Private Cloud Compute. Choose a time window in Privacy & Security, export the report and check which activity it covers.

[Flare](https://aayush9029.github.io/flare-releases/blog/apple-intelligence-report-mac/) · Aayush Pokharel · 2026-12-13

Open **System Settings → Privacy & Security → Apple Intelligence Report** on a supported Mac. Use the shortest available window that covers the request you want to check. Apple offers the last 15 minutes or the last seven days. Selecting **Off** disables reporting.

## Run a small test you can recognize

1. Start with the 15-minute window. Note the current time.
2. Try an Apple Intelligence task with invented details. For example, ask for a shorter version of a paragraph about opening hours for a fictional café.
3. Return to Apple Intelligence Report and click **Export Activity**. Pick a folder you control and click **Export**.
4. Open the exported JSON file locally. Compare any request times with the time you wrote down. Keep the report private, especially if the window included other work.

Apple’s [Mac privacy guide](https://support.apple.com/en-az/guide/mac-help/mchlfc0d4779/mac) explains how tasks can run on the device or use Private Cloud Compute. A short rewrite may be handled entirely on your Mac. You don’t need to keep repeating a request to make an entry appear.

## Why is the report empty?

Check the selected duration and when you changed it. Apple says the report can be empty if there have been no Private Cloud Compute requests since that change. An empty file by itself tells you little about another app’s network activity.

## Where would a Flare request appear?

A request to a model provider you selected in Flare follows that provider’s connection. The Apple Intelligence Report won’t give you an inventory of those calls. Check which provider is active before you attach anything. Press ⌘P inside the chat to inspect the selection.

![Model choices in Flare’s floating Mac panel](https://aayush9029.github.io/flare-releases/media/models.webp)

If the provider is local, check [which machine the endpoint actually points to](https://aayush9029.github.io/flare-releases/blog/local-ollama-mac/). A local chat can still use an online search service or a remote MCP tool. A useful privacy check starts with one specific question, one tool and one destination.
