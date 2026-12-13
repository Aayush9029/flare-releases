# How do you update an AI preference without duplicates?

Give a preference a stable name and change its value as your plans change. Learn which names Flare treats as identical and how to resolve a conflicting edit.

[Flare](https://aayush9029.github.io/flare-releases/blog/key-value-agent-memory/) · Aayush Pokharel · 2026-12-13

Use the same name every time you update a preference. In Flare, the name is a **key** and the detail is its **value**. An agent can save a lasting preference during an ordinary conversation. Reusing the key updates the existing record.

## Pick a name that can stay the same

Suppose you usually meet June for coffee late in the morning. This week, Monday at 11:30 works. Next week, you’ll be free only in the afternoon.

![Flare showing six possible times for coffee with June, with Monday at 11:30 selected](https://aayush9029.github.io/flare-releases/media/guides/coffee-meeting-time-options.webp)

“Monday at 11:30 works” describes a single appointment. “June and I usually meet for coffee on weekdays between 11 and noon” gives the model a preference it can use again.

Open **Settings → Memory** and search for June to see whether the agent saved it. If it missed the preference, click **+** and enter `Coffee with June` in **Name**. For the detail, enter “Aim for a weekday between 11 and noon.” Click **Save**.

When June’s schedule changes for good, say “June and I now prefer coffee after 2 pm on weekdays.” The model may find the earlier preference and update it automatically. If you want to target a particular entry, use the name you saw in Settings. For a one-off exception, say “Just this week, let’s meet at noon.” The current request should take priority over the saved default.

## How exact is an exact match?

Flare keeps the name you see and a second version for lookup. It folds case and character width, collapses runs of whitespace and normalizes Unicode. A unique constraint in SQLite prevents two records from claiming the same normalized name.

| Proposed name | Effect on Coffee with June |
| --- | --- |
| `COFFEE WITH JUNE` | Matches the same key |
| `Coffee with June` with three spaces after Coffee | Extra spaces collapse to one |
| `June coffee` | Creates a different key if saved |
| `Coffee with June (Friday)` | Creates a separate preference if saved |

A [search by meaning](https://aayush9029.github.io/flare-releases/blog/hybrid-memory-retrieval/) may find two similar names. It takes a deliberate edit to reconcile them. Copy the details worth keeping into one record and use the pencil beside the obsolete entry to choose **Forget…**.

## What if two edits overlap?

Imagine you open the pencil beside June’s entry in Settings. While you’re typing, an agent updates the same preference. Your editor still holds the previous record. Before saving, Flare compares it with the current row inside the database transaction. A mismatch stops the update. Reopen the memory and check what changed before trying again.

Keep each fact small enough to review at a glance. Names allow up to 80 characters and 320 UTF-8 bytes. Values allow 2,048 bytes. A growing list of exceptions is a good candidate for [working notes](https://aayush9029.github.io/flare-releases/blog/scratchpad-for-ai-agents/).
