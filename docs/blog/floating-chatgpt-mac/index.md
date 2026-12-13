# How to keep an AI chat in view on your Mac

Press ⇧⌘Space to open Flare. Click back into your document and the chat stays beside it. Press the shortcut again to put it away.

[Flare](https://aayush9029.github.io/flare-releases/blog/floating-chatgpt-mac/) · Aayush Pokharel · 2026-12-12

A floating chat is particularly useful when an answer has several steps. You can follow a suggestion in Photos, look at what changed, then ask about the result without juggling two windows. The key is being able to type in Photos while the instructions stay visible.

## Set up the panel

1. [Download Flare for Mac](https://aayush9029.github.io/flare-releases/) and drag it to Applications. It requires macOS 26 or later. The app lives in the menu bar.
2. Press ⇧⌘Space. With the panel active, press ⌘, and choose **Providers**.
3. Choose **OpenAI**, add an OpenAI API key and click **Verify & Save**. Flare uses API keys for hosted services. OpenAI [bills API use separately from ChatGPT](https://help.openai.com/en/articles/8156019-how-can-i-move-my-chatgpt-subscription-to-the-api). You can also [connect a local model](https://aayush9029.github.io/flare-releases/blog/local-ollama-mac/).
4. Close Settings. Open the model picker at the bottom of the chat and check the provider before sending your first question.

## Try it while editing a photo

Open a picture taken near sunset. Leave space for the photo on the left and drag the Flare panel to the right. Start with a question you can check by eye.

> The shadows on the snow look blue, but the sky looks right. In Photos for Mac, what’s the first adjustment you’d try? Give me one change and tell me what to watch for.

Click the photo, try the adjustment, and look back at the response. The editor now receives your keystrokes. Flare remains visible even if you click the desktop or open its Settings window. Click the chat field to type a follow-up. For a question about the actual pixels, [attach a small crop](https://aayush9029.github.io/flare-releases/blog/screenshot-to-chat/) first.

## Which shortcut gets you back?

- ⌘K searches saved chats. A word from the middle of an answer can be enough.
- Esc closes the model picker, chat search or a reasoning summary. The panel stays up.
- ⇧⌘Space toggles the entire panel. You can also choose **Toggle Flare** from the menu bar.

If the shortcut already does something on your Mac, open **Settings → Shortcuts** and record a different one for **Toggle Flare**. The shortcut for capturing a part of the screen is separate.

During a screen capture, Flare steps out of the way so the screenshot can include the document underneath.
