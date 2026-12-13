# How to bound memory when streaming Markdown in Swift

Keep the whole reply in one place. When the interface falls behind, let it skip redundant notifications and read the latest text on its next update.

[Flare](https://aayush9029.github.io/flare-releases/blog/streaming-markdown-swift/) · Aayush Pokharel · 2026-12-12

Imagine a reply arriving in three pieces, `blue`, ` sky` and `.`. If the interface only wakes up after the period, it still has to display “blue sky.” A buffer that keeps only the latest **piece** would show a single punctuation mark.

Flare originally handed the renderer a complete, growing Markdown string on each update. That protected the sentence. It also meant that a stalled reader could keep thousands of earlier versions of the same answer alive.

## Separate text from the signal to read it

The Markdown relay in Flare appends every incoming piece to a string under a lock. Each subscriber gets a small stream of signals. The only information in a signal is that there is text worth reading.

```swift
let (updates, subscriber) = AsyncStream<Void>.makeStream(
    bufferingPolicy: .bufferingNewest(1)
)
```

Swift’s [newest-value buffering policy](https://developer.apple.com/documentation/swift/asyncstream/continuation/bufferingpolicy/bufferingnewest(_:)) replaces an older pending signal when the queue fills. The renderer reads the accumulated string when it receives a signal. It can skip directly from “blue” to “blue sky.” Every character is still present.

There is a second benefit for someone who opens the reasoning summary partway through a reply. A new subscriber gets a signal immediately, even if the provider has already finished sending text.

## Make the reader deliberately slow

We put the old and new relays in separate command-line processes on a Mac with an M4 Pro. Each run appended 16,000 eight-byte pieces and finished the stream before the reader began. The final string had to contain all 128,000 bytes.

| Stalled reader | Before | After |
| --- | --- | --- |
| Updates read | 16,001 | 1 |
| Peak process memory | 1,092 MiB | 6 MiB |

The first count includes the initial empty value. These figures describe a deliberately stalled consumer in isolation. An ordinary conversation also has windows, fonts, a database, network buffers and a renderer. Its memory profile is very different.

## How often should you rebuild a long answer?

Flare spaces Markdown builds about 33 milliseconds apart for short replies. As the text crosses 1, 4 and 12 KiB, that interval grows to 50, 67 and 90 milliseconds. The transport keeps reading the stream at its own pace.

In a separate comparison, we sent the same paced 42-paragraph reply to the original and updated Flare builds on an M4 Pro. We alternated which build ran first over seven pairs. Median process CPU time went from 1.35 seconds to 0.93 seconds. Median peak memory rose from 115 MiB to 122 MiB. Both replies took about 3.9 seconds on the clock.

That comparison includes every change between the builds, including the rendering schedule, keyboard handling and the thinking indicator. It measures a local stream with a fixed delivery rate. It tells us nothing about how quickly a provider will answer a new question.

## What should a test protect?

Start a reader late. Finish the stream while one update is pending. Then compare the final text with the input, including punctuation, line breaks and a closing code fence. Repeat with two readers and cancel one midway through.

A bound of one works here because the consumer can always recover the latest complete answer. For events such as tool calls, errors or changes that must be applied in order, discarding an intermediate value would change the result.
