# How to keep an AI project checklist in Markdown

Let an agent update one line of a shared Markdown file. See how Flare handles duplicate text, a stale edit and a project you want to retire.

[Flare](https://aayush9029.github.io/flare-releases/blog/scratchpad-for-ai-agents/) · Aayush Pokharel · 2026-12-13

Flare can carry a project between chat and voice by updating a Markdown file on your Mac. Describe what’s done and what’s next. The agent can turn those details into working notes automatically. When a particular line matters, you can give it the exact text to change.

## Start a checklist without replacing your other notes

You’ve picked up the car and filled the water bottles. Two jobs remain before the Ridge Trail hike. A checklist in chat makes them easy to see. Its check marks belong to the conversation, while working notes are available across chats.

![A Ridge Trail checklist with the car and water done and two tasks still open](https://aayush9029.github.io/flare-releases/media/guides/ridge-trail-checklist.webp)

Try “For Ridge Trail we still need to pack a rain jacket and meet at the trailhead.” An agent could append a section like this to `Scratchpad.md`.

```markdown
## Ridge Trail
- [ ] Pack a rain jacket
- [ ] Meet at the trailhead
```

Open **Settings → Memory → … → Review working notes…** to see what it kept. If you don’t see the section, ask the agent to append it. The `append` action adds a line break between entries when needed. A `write` replaces the whole file.

## How do you change just one task?

In a voice conversation, say “The rain jacket is packed. We still need to meet at the trailhead.” The agent can change `- [ ] Pack a rain jacket` to `- [x] Pack a rain jacket` and leave the next line alone.

The `replace` action looks for a literal match. If two trips include the same line, Flare rejects the ambiguous request. Include the heading and the line directly beneath it in both the old and new text. That tells Flare which trip you mean and preserves the heading.

Changing the Markdown doesn’t check an item in Apple Reminders. If you need a notification, create a [reminder for the trip](https://aayush9029.github.io/flare-releases/blog/travel-checklist-reminders-mac/) separately.

## What happens if the file changes mid-edit?

Flare writes the new text to a temporary file and checks the current notes against the original bytes before replacing the file. If another edit has landed, reopen the working notes and make the change against the latest version.

The file is `~/Library/Application Support/Flare/Scratchpad.md`. It holds up to 16,384 bytes of UTF-8 text. The scratchpad tool only works with this file and rejects symbolic links.

Before continuing a project or editing notes, the agent can read the file automatically. Each read sends the entire file to the [current provider](https://aayush9029.github.io/flare-releases/blog/agent-memory-privacy/). A successful edit returns a short receipt. When the hike is over, remove the Ridge Trail section in Settings. Use **Clear…** only when you want to empty every section, including plans you’re still using.
