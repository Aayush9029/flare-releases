# What happens if an AI reply stops halfway?

Flare keeps the partial reply and pauses follow-ups when a stream breaks. Check the last complete sentence, then press ⌘↩ to send the next queued question.

[Flare](https://aayush9029.github.io/flare-releases/blog/streaming-recovery/) · Aayush Pokharel · 2026-12-12

Imagine asking for a three-day itinerary and queuing “Which tickets should I buy?” The connection drops halfway through day two. An automatic follow-up could produce a convincing list that leaves out every ticket for the last day.

Flare waits for the provider to signal that the reply finished. If the connection closes early, the chat shows the interrupted answer and your next question stays in the queue.

![Three visible follow-ups in Flare’s four-message queue](https://aayush9029.github.io/flare-releases/media/queue.webp)

## How do I continue?

1. Read the last few lines. Check whether the answer ended in the middle of a sentence, table or code block.
2. Press ⌘U to inspect the queue. Use the arrow keys and ⌫ to remove a question that depends on missing information. Esc returns you to the message field.
3. If you still need the missing portion, type a specific request such as “Finish day two from the ferry ride, then give me day three.” Check the remaining queue before sending. A completed reply can start the next waiting message.
4. If the existing answer is sufficient, use ⌘↩ to send the next waiting message directly.

⌘. also pauses the queue when you stop an answer yourself. If you have changed providers, check the original connection. Each queued question retains the provider and model you chose when you added it. Flare checks that the same credentials are available before sending.

## What about images?

Wait for an attached image to appear in the composer before sending. During an answer, a generated picture can arrive before the provider finishes the rest of the message. Flare checks the image data and saves a valid result once, even if the provider includes it again with the final answer.

If the picture is there, open it with ⇧⌘O before asking for another one. Repeating a generation request can incur a second charge.

## Can I quit and resume the queue tomorrow?

Saved messages and their images remain in local history. Drafts and the waiting queue last only while Flare is running. Use ⇧⌘Space to hide the panel and keep the queue. Press the shortcut again when you want it back.
