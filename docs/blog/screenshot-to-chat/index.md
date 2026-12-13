# How to ask AI about part of your Mac screen

Press ⇧⌘C in Flare, drag around the area you want to discuss, then review the image in the chat field. Add a question and press ↩ to send it.

[Flare](https://aayush9029.github.io/flare-releases/blog/screenshot-to-chat/) · Aayush Pokharel · 2026-12-12

The hardest part of taking a useful screenshot is deciding what belongs just outside the crop. A chart without its axis labels is easy to misread. A whole desktop can include a private message and leave the chart too small to inspect.

## Pick the right amount of context

Start with one thing you want explained. For a chart, include the title, units, legend and baseline. For an error, include the exact message and the control that triggered it. For a photo, include a little of a nearby area that already looks right.

For example, if a shadow looks too blue, select both the patch in shade and a sunlit patch of the same material. That gives the model a reference for the light. Try this question.

> Both patches are the same white paint. Which difference could come from the light? Suggest one adjustment in Photos for Mac, and tell me how to check whether I went too far.

## What happens when you capture?

1. Open the conversation you want to continue, or press ⌘N to start a fresh one. Select a model that accepts images.
2. Press ⇧⌘C. Flare temporarily hides its panel while the crosshair is on screen. If macOS asks for screen recording access, review the request before continuing.
3. Drag over the area you chose. The image appears beside your draft. Esc during selection cancels the capture.
4. Inspect the attachment. If you can read someone’s name, a private tab title or an account number that the question doesn’t need, remove it and make a tighter selection.
5. Type the question and press ↩ when ready.

You can also paste an image with ⌘V, drag it into Flare or choose files with ⌘O. Wait for the thumbnails before sending. Flare converts imported images to JPEG with a maximum long edge of 1,600 pixels. If another app uses the same capture shortcut, change **Capture to chat** in **Settings → Shortcuts**.

## Where does the screenshot go?

Flare keeps chat history on your Mac. When you send a message, the selected provider receives the attachment along with relevant chat context. Check the provider in the model picker before sending. For a local setup, [connect Ollama](https://aayush9029.github.io/flare-releases/blog/local-ollama-mac/) and choose an installed model that supports images.

After the answer finishes, you can [ask a follow-up by voice](https://aayush9029.github.io/flare-releases/blog/realtime-voice-mac/) in an OpenAI chat.

For tiny text, paste the exact words into your question as well. A single missing minus sign can change what a chart appears to say.
