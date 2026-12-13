# How do you build AI memory that survives a model switch?

Follow one design project across two chats. See how Flare separates durable facts, a Markdown plan and the search indexes that help an agent pick up the work.

[Flare](https://aayush9029.github.io/flare-releases/blog/agent-memory-architecture/) · Aayush Pokharel · 2026-12-13

Keep the project’s state in the app and give each model tools to read and update it. In [Flare](https://aayush9029.github.io/flare-releases/), chat and voice use the same local library. Switching providers leaves those records in place. The new model can retrieve relevant facts or the current plan automatically.

## Which parts of a project should survive?

Imagine telling your assistant “At our studio we always show the designer a rough layout first. The copy and photos are ready. We have three days of site work left, then icons.”

![Flare’s Studio board with Site active, Icons and Story next, and Copy and Photos done](https://aayush9029.github.io/flare-releases/media/guides/studio-kanban-board.webp)

The word “always” helps distinguish a standing preference from this week’s tasks. A model can use the two memory tools to separate them. Here’s one way to organize the project.

| What you want to keep | Where it belongs | When to change it |
| --- | --- | --- |
| Review a rough layout first | A memory named Studio review order | When the review process changes |
| Site active, icons next | Working notes under a Studio heading | After each work session |
| Three discarded headline ideas | The original chat | Revisit only if the chosen headline falls through |

The model decides which tools to call. It can miss a decision. Moving an item on a widget doesn’t automatically rewrite the notes, and Flare doesn’t copy the whole chat into the memory library.

## How does the next model find it?

Start a new chat with ⌘N and pick a model with ⌘P. Ask “What should I show the studio designer next?”

The `memory` tool can look up an [exact name in SQLite](https://aayush9029.github.io/flare-releases/blog/key-value-agent-memory/). A broader request can search names and values using words and, when available, sentence embeddings. Both search indexes point back to the same saved fact. An edit changes what future lookups return.

The `scratchpad` tool reads one Markdown file. A read sends the whole document to the current provider, including other projects under separate headings. [Anthropic’s guide to context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) describes how short, persistent notes can carry work across sessions.

## How can you test the handoff?

Tell the agent “The designer signed off on the layout. Icons are next.” In **Settings → Memory**, look for the standing preference. Open **… → Review working notes…** to see if the plan changed. Then ask the same question in a fresh chat.

If the notes still mention a pending layout, correct that line. If the notes are current but the answer is stale, ask the model to read the studio plan and identify the last completed step. That tests whether it can use the saved information when given a more specific cue.
