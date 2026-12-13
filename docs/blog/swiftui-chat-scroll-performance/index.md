# How to stop a streaming SwiftUI chat from jumping

Use scroll geometry to tell a growing answer from a reader scrolling up. A worked example shows when Flare follows a reply and when it leaves your place alone.

[Flare](https://aayush9029.github.io/flare-releases/blog/swiftui-chat-scroll-performance/) · Aayush Pokharel · 2026-12-13

A SwiftUI chat can follow a streaming reply without pulling you away from an older message. Remember whether the reader was near the bottom **before** the answer grew. Use that decision when the content or the visible area changes size.

![Flare streaming a design review recap with three queued follow-ups taking up space above the composer](https://aayush9029.github.io/flare-releases/media/queue.webp)

## How can a new paragraph look like a scroll?

Suppose the conversation is 1,200 points tall. You can see 500 points and the top of your view sits at 700. The last line is exactly at the bottom of the window.

Another paragraph arrives and the conversation grows to 1,280 points. At the old scroll position, you’re suddenly 80 points from the end. If the app checks only that new distance, it concludes you’ve scrolled away. The next paragraph lands out of sight.

A [queued follow-up](https://aayush9029.github.io/flare-releases/blog/streaming-recovery/) creates a similar problem. It takes space above the composer and shrinks the visible area even if the transcript hasn’t changed.

## Make the decision in two steps

Flare uses `onScrollGeometryChange` to track the height of the content, the height of the viewport and a Boolean that says whether the reader is near the end. The calculation allows 24 points of slack.

```swift
let visibleBottom = offsetY + viewportHeight
let isAtBottom = visibleBottom >= contentHeight - 24
```

When either height changes, Flare checks the previous decision. If the chat was following the answer, it scrolls to the new bottom. When both heights stay the same, the current distance updates that decision.

Scroll up a few paragraphs during a long answer and the next chunk can arrive below you. Scroll back to the end and the chat follows again. Opening a thread or starting a new turn deliberately resets the view to the bottom.

## Keep the same row when the database catches up

The prompt appears as soon as the turn begins. The transcript combines saved and live messages, adding a live row only when its ID is missing from the saved results. That prevents a second copy from briefly pushing the answer down.

Flare uses a regular `VStack` here. It gives up lazy row creation to avoid changes in estimated heights beneath a bottom anchor. That tradeoff deserves a test with your longest conversations, especially if they contain [interactive cards](https://aayush9029.github.io/flare-releases/blog/swiftui-widget-visibility/). Try scrolling up while a reply grows, adding a queued message and resizing the panel before returning to the last line.
