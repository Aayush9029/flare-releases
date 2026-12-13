# When does an AI memory leave your Mac?

Learn what Flare can save automatically in chat and voice, which details a provider can retrieve and how to inspect or remove a preference on your Mac.

[Flare](https://aayush9029.github.io/flare-releases/blog/agent-memory-privacy/) · Aayush Pokharel · 2026-12-13

Flare stores memories and working notes on your Mac. In chat and voice, the model can retrieve them automatically. A successful read sends matching facts or the entire working notes file to the current provider without a confirmation prompt.

## Follow one preference across two providers

Suppose you say “I work on Toronto time and I usually keep mornings free for writing. Find an overlap with Berlin and Tokyo.” Your voice provider receives that request. The agent may also save your time zone and usual availability as separate facts. A successful save returns a short receipt to the model.

![Flare comparing local times in Toronto, Berlin and Tokyo with a slider for finding a meeting time](https://aayush9029.github.io/flare-releases/media/guides/toronto-berlin-tokyo-meeting.webp)

Later you switch providers and type “When can I meet the Berlin team next week?” The new model can look up your scheduling preferences. A conversation with one provider can therefore influence an answer from another, even if you never repeat the original details.

Flare doesn’t import your entire chat history into the memory library. The model decides which lasting facts to save and when to look them up. It can miss a useful detail or treat a temporary arrangement as a habit. A question about Tokyo alone gives it no reason to conclude you’re moving there.

## What can a single lookup return?

| Tool action | What the provider receives |
| --- | --- |
| Recall an exact name | The matching name and value, or an empty result |
| Search a topic | Up to five matching names and values |
| Read working notes | The entire current Markdown file, or an empty-file message |

A broad search may include more facts than the final answer mentions. Separate headings in [working notes](https://aayush9029.github.io/flare-releases/blog/scratchpad-for-ai-agents/) don’t limit a read to one project. Keep passwords, access keys and confidential material out of both stores.

If you [attach text from another app](https://aayush9029.github.io/flare-releases/blog/app-context-mac/), Flare blocks memory and working note changes on that turn. The agent can still read saved information.

## How can I check or remove a detail?

Open **Settings → Memory** and search for “mornings.” Use the pencil to correct an entry or choose **Forget…** to remove it and its search entries. Open **… → Review working notes…** to inspect the separate file. Flare instructs the agent to forget a named fact or clear all working notes only when you ask.

Forgetting a fact leaves earlier messages intact. Use ⌘K to find a conversation that mentioned it. Deleting a chat leaves saved facts in place, and neither action retracts information a provider already received.
