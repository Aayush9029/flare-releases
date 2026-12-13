# Which reasoning level should I use in Flare?

Start at Medium for everyday work. Try Low for a quick edit and High for a problem with several constraints. Press ⌘E to adjust effort in the chat.

[Flare](https://aayush9029.github.io/flare-releases/blog/reasoning-effort/) · Aayush Pokharel · 2026-12-12

Suppose you need to turn a messy meeting transcript into a list of decisions. First ask for a short extraction at Low. If half the meeting was spent reversing an earlier decision, give the model the full exchange, ask it to reconcile the two passages, and try High. Check whether it found the reversal.

That last check is a better guide than the length of the reply. You can ask for a three-line answer at any effort level.

## Choose a model first

Press ⌘P or click the model name above the message field. The top menu changes providers. The list below changes models. Flare remembers a separate choice for each provider, so switching back to OpenAI restores the model and effort you last selected there.

![The model list in the Flare composer](https://aayush9029.github.io/flare-releases/media/models.webp)

**GPT-6.2 Sol** is Flare’s starting point for OpenAI. With Sol selected, press ⌘E to open the small slider. Drag to preview a level and release to save it. Press Esc to return to your draft. The same choices appear as a list in **Settings → Providers**.

![Flare’s reasoning slider at Pro Max](https://aayush9029.github.io/flare-releases/media/effort.webp)

## How do effort and Pro mode work together?

The first positions on the slider change effort in Standard mode. On a model that supports Pro, keep moving right to reach the Pro positions. The label shows both choices. **Pro · Medium** means the request uses Pro mode at Medium effort. Press ⇧⌘P to switch modes without changing the effort.

| OpenAI model | Effort range | Pro |
| --- | --- | --- |
| GPT-6.3 Astra | Low to Max | No |
| GPT-6.2 Sol | Low to Max | Yes |
| GPT-6.1 Terra | Off to Max | Yes |
| GPT-6 Luna | Off to Max | Yes |

The five effort levels are **Low, Medium, High, Extra high** and **Max**. Press ⌘[ or ⌘] to move one position at a time. For Terra and Luna, **Pro · Direct** is the Pro position with reasoning off. See the [OpenAI reasoning guide](https://developers.openai.com/api/docs/guides/reasoning/) for the API concepts.

Save the upper end for work you can evaluate. For example, ask the model to find a scheduling conflict, quote the two source lines and propose the smallest change. Extra time may help on a hard task. It can also leave you waiting longer for a simple answer.

## Why do Auto and Off come and go?

Each provider and model combination has its own options. **Auto** leaves the effort decision to the provider. **Off** explicitly requests that reasoning be disabled. Flare shows Off for Terra and Luna when using an OpenAI API key. A different account or endpoint can have a different set of choices.

When the provider supplies a reasoning summary, click **View summary** while the dots are moving. ⌘R opens the latest available summary again. The elapsed time tells you how long that stage took. Check the answer itself against your source before using it.
