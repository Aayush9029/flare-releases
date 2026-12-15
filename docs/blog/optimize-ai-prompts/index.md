# How to improve an AI prompt without making it longer

Replace a vague goal with one decision, the facts needed to make it and a way to check the answer. Try the prompt in a fresh chat before turning up reasoning effort.

[Flare](https://aayush9029.github.io/flare-releases/blog/optimize-ai-prompts/) · Aayush Pokharel · 2026-12-12

Consider two requests for help with a short trip. The first is easy to write and surprisingly hard to answer well.

> Plan a really great morning walk on Toronto Island. Make it fun and interesting, with as many useful local tips and hidden gems as possible.

Here is a shorter version with a decision the reader can use.

> I have 60 minutes from Ward’s Island ferry dock. Suggest an out-and-back walk. When should I turn around to leave a 10-minute buffer?

A reader can now check the basic arithmetic. With the same pace in both directions and no stops, 50 minutes of walking gives you 25 minutes each way. A route that depends on a different return dock needs more information. If a ferry departure matters, check the current schedule before leaving.

## Give the model the missing constraint

The phrase “make it fun” leaves several interpretations open. The departure point, finish point and time budget narrow them down. For a different task, find the detail that could actually change the answer.

- **Editing a paragraph** — Name the reader and the one decision they need to make.
- **Debugging a Mac app** — Include the smallest sequence that reproduces the problem, what happened and what you expected.
- **Reading a graph** — Include the axis labels and units. Ask the model to quote the two values it compared.

If the detail is easier to see than describe, [attach a crop of the screen](https://aayush9029.github.io/flare-releases/blog/screenshot-to-chat/). Remove anything unrelated first.

## Compare two prompts in Flare

Press ⌘N to start a fresh chat. Choose a model and leave its [reasoning level](https://aayush9029.github.io/flare-releases/blog/reasoning-effort/) fixed. Send your first prompt. Start another chat before trying the second one so the earlier answer doesn’t give away the missing context.

Compare the responses against a check you chose beforehand. Did the walking plan leave the buffer? Did the rewrite keep the date? Did the code explanation identify the failing step? Use ⌘/ to bring either conversation back into view.

## When should I increase effort?

If the facts are present and the answer still misses a dependency, try the next level on the slider. Keep the prompt unchanged. A longer wait is worthwhile only if it fixes something you care about. With a missing departure time or a cropped-out axis, the productive next move is to supply that information.
