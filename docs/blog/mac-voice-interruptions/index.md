# How a Mac voice chat handles an interrupted answer

Trace a voice interruption through the Mac audio player and the transcript. A 100 ms example shows why each part of one reply needs its own playback count.

[Flare](https://aayush9029.github.io/flare-releases/blog/mac-voice-interruptions/) · Aayush Pokharel · 2026-12-13

When someone interrupts a voice assistant, the app should stop playback and keep the part of the answer that played. Flare counts completed audio buffers separately for each spoken part of a reply. That gives it a place to cut even when the server has already sent the rest of the sentence.

![A spoken follow-up about long shadows in a snowy photo saved below the original question and answer in Flare](https://aayush9029.github.io/flare-releases/media/voice.webp)

## One reply can have two clocks

The assistant might say “Sure,” pause, then give an answer. In Flare’s [voice chat](https://aayush9029.github.io/flare-releases/blog/realtime-voice-mac/), the introduction and answer can arrive as separate audio items under a single response ID. The chat groups them into one message. Each item keeps its own count of bytes received and bytes played.

Take the sequence from Flare’s interruption test. Every buffer holds 4,800 bytes of mono, 16-bit audio at 24,000 samples per second. Two bytes make one sample, so a buffer lasts 100 milliseconds.

| Audio item | Received | Played | What to keep |
| --- | --- | --- | --- |
| “Sure.” | 4,800 bytes | 4,800 bytes | Full introduction |
| “First and more” | 9,600 bytes | 4,800 bytes | “First…” |

You start speaking with the last buffer still queued. The player has finished 200 milliseconds of audio overall. Cutting the answer at 200 milliseconds would keep the entire second item. Flare sends a truncation request for that item alone, at **100 milliseconds**.

## How close is the text to what you heard?

When Flare schedules a buffer, it saves a snapshot of that item’s transcript. The player’s completion callback advances the byte count and the saved text together. If speech stops mid-answer, Flare keeps the latest completed snapshot and adds an ellipsis. A fully played item keeps its complete text.

This gives a buffer-level estimate. A word can arrive in the transcript ahead of its sound or after it. The app has no exact timestamp for each word, and part of the next buffer may already have been audible.

## What if the first question arrives late?

The microphone transcript has its own timing. Flare reserves the question’s place as soon as speech starts and saves completed lines from the front of the conversation in order. A delayed transcription can fill that place after the assistant has spoken.

The test also delivers another audio packet from the interrupted response. Flare checks the response ID and ignores the stale packet. The saved conversation has three messages in order, with “Sure.” and “First…” together between the two questions. Nothing remains queued to play over the next turn.
