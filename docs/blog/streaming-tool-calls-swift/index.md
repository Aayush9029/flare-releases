# How to stream an AI widget without running a half-written tool call

A flight card can start to appear while the model is still sending JSON. A button attached to it needs the complete call, the right account and a valid destination.

[Flare](https://aayush9029.github.io/flare-releases/blog/streaming-tool-calls-swift/) · Aayush Pokharel · 2026-12-13

A model sends the title “Flight to Vancouver.” A moment later it sends the time, then the gate, then a button that opens a link. Waiting for every byte makes the chat feel slow. Acting on the first valid fragment can open the wrong link.

## Give the preview one job

Flare assigns a stable card ID to the call’s index within the current batch. As fields arrive, a preview parser extracts enough information to lay out the visible card. A complete title is useful even when the next string ends in the middle of a word.

![A rendered Flare flight card with a route line, departure and arrival](https://aayush9029.github.io/flare-releases/media/guides/toronto-vancouver-flight-status.webp)

This is the finished card. During streaming the preview is disposable. Flare can replace it with a completed result under the same ID. Calls that maintain memory skip visual previews entirely.

## An index and an ID solve different problems

Two calls may arrive interleaved. Flare groups fragments by index as the stream arrives. If a provider later supplies a different nonempty name or ID for the same slot, the assembler rejects the stream. A full snapshot replaces the arguments at that slot. A delta extends them.

At completion the batch must have unique IDs and indices, and each argument object must decode. A completed batch can include up to 12 calls. A separate, session-level check stops an already handled call ID from running again during the request.

## What would you test?

| Stream input | Expected behavior |
| --- | --- |
| A title followed by an incomplete quote | A partial view is fine. No action runs |
| Two calls whose fragments alternate | Each gets its own arguments and result |
| A second name for a populated slot | Reject the malformed stream |
| An MCP connection replaced after the card appeared | Refuse the old button action |

One boundary is easy to overlook. A new call with a **new** ID can still request the same real-world action. ID checks alone can’t promise exactly-once delivery. If a network error leaves a calendar write uncertain, check the calendar before retrying. That recovery step matters more than whether the placeholder faded smoothly.
