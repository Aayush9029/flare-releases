# How Flare fades in streaming text with TextKit 2

Draw new words in place as a Mac chat reply arrives. See how Flare schedules a burst of text and redraws the TextKit layers that still have words in motion.

[Flare](https://aayush9029.github.io/flare-releases/blog/textkit-streaming-reveal/) · Aayush Pokharel · 2026-12-13

To fade in a streaming answer with TextKit 2, lay out the text you’ve received and animate how the newest words draw. Flare gives each new range a start time. The letters already have a place on the line when their first hint of color appears.

[New words in a design review recap fade from violet to the regular text color as a shorter follow-up joins the queue](https://aayush9029.github.io/flare-releases/media/stream.mp4)

## What happens when a whole paragraph arrives at once?

The [Markdown renderer](https://aayush9029.github.io/flare-releases/blog/streaming-markdown-swift/) can receive several sentences in one update. Playing them out at a fixed typing speed would leave the last line waiting long after the answer arrived.

Flare leaves at most 45 milliseconds between starts. The last range in a batch must start within 400 milliseconds of the update. If 21 ranges arrive together and the first can start immediately, there are 20 gaps to fit into that window. They get 20 milliseconds each.

That limit applies to the start of the effect. The fade itself lasts 0.7 seconds, and the tint can linger for 1.5 seconds. At most 160 ranges stay on the animation schedule. Older ones settle into ordinary text.

The boundaries are approximate. The renderer looks for spaces, tabs and line breaks, and it starts a range at the beginning of each new piece. A word split across two updates can light up in parts. Languages that use few spaces can reveal longer stretches together.

## How do you animate one word in a line?

A custom `NSTextLayoutFragment` looks up the horizontal positions of the range in the line. It clips the drawing area to those edges and draws the line through that opening. The new text rises three points as it fades in. Violet cools toward the secondary label color, then gives way to the text’s original styling.

This keeps the animation out of the string. A new paragraph or a change in panel width can still reflow the answer, but changing the opacity of a word doesn’t change its width.

## Why might the fade freeze until you scroll?

In Flare’s text view, TextKit draws fragments into separate layers. Marking the parent view for display can leave those layers showing an old frame. On each display tick, Flare finds the first unsettled region, converts the affected rectangle into each intersecting sublayer’s coordinates and marks those areas for display.

The display link stops when the last range settles. Open a finished reply from ⌘K and the words are already there. Flare also skips the effect when it creates a text view with Reduce Motion on.
