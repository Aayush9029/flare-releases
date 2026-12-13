# What does Siri remember on a Mac?

A previous conversation, a fact in Mail and a suggested contact can all look like memory. You can check each one in a different place.

[Flare](https://aayush9029.github.io/flare-releases/blog/siri-memory-mac/) · Aayush Pokharel · 2026-12-13

When Siri finds your hotel, it might be using a reservation in Mail. When you reopen yesterday’s question, you’re looking at a saved conversation. The distinction matters if you want to fix an answer that keeps coming back wrong.

## Where did that detail come from?

| What you notice | What to check first |
| --- | --- |
| Siri knows which hotel “there” refers to | Open the conversation and check the previous few messages |
| It finds an old booking in a new conversation | Look for a confirmation or cancellation in Mail or Messages |
| A familiar name appears when you share a photo | Check Siri Suggestions for the app |
| A preference appears in Flare after switching models | Open Flare’s own Memory settings |

Apple describes how [Siri AI can use personal context](https://www.apple.com/newsroom/2026/09/siri-ai-a-profoundly-more-capable-and-personal-assistant-is-here/) across apps. With the Siri app and iCloud, a conversation can follow you between supported devices. Apple also describes [on-device personalization and suggestions](https://www.apple.com/legal/privacy/data/en/ask-siri-dictation/). Which features you see depends on your software, region, language and hardware.

## How do I correct the hotel?

Start a new conversation. Ask “Find the most recent confirmation for the hotel in Montréal. What date was it sent?” Compare the date and address with the original message. Check whether a later email cancelled the room.

If the new conversation gets it right, the old thread may have supplied the stale address. If both answers are wrong, check the source record. [Deleting a conversation](https://aayush9029.github.io/flare-releases/blog/delete-siri-history-mac/) leaves the reservation email in Mail.

## Does Flare share Siri’s memory?

Flare has a separate library on your Mac. An assistant can save a detail such as “I prefer hotels within walking distance of a station,” then search for it in a later chat. It can miss a preference, so check the saved entry when accuracy matters.

![Flare’s Memory settings with related entries and a search field](https://aayush9029.github.io/flare-releases/media/memory.webp)

In **Flare → Settings → Memory**, search for “station” and use the pencil to correct the fact. A provider that you select in Flare can receive matching details through a memory tool call. Editing this library leaves Siri’s conversations and suggestions alone.
