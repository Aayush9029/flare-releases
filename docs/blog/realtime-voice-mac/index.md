# How to keep talking while you work on a Mac

Select OpenAI in Flare, open a chat and press ⇧⌘V. Hide the panel with ⇧⌘Space. The floating orb keeps voice controls within reach.

[Flare](https://aayush9029.github.io/flare-releases/blog/realtime-voice-mac/) · Aayush Pokharel · 2026-12-12

You can start with a photo, type one question and ask the next one out loud. Flare puts the spoken exchange in the same conversation. If you switch to Photos to try an edit, the call continues.

![Flare answering a spoken follow-up about the trees casting shadows on snow](https://aayush9029.github.io/flare-releases/media/voice.webp)

## How do I start a voice chat?

1. Open [Flare for Mac](https://aayush9029.github.io/flare-releases/) and press ⌥⌘, to open Providers. Select **OpenAI**, enter your API key and click **Verify & Save**. OpenAI [bills API use separately from a ChatGPT subscription](https://help.openai.com/en/articles/8156019-how-can-i-move-my-chatgpt-subscription-to-the-api).
2. Return to the chat. Press ⌘/ to find a conversation or ⌘N to start one. If a reply is still streaming, let it finish first.
3. Press ⇧⌘V or click the colored circle beside Send. Allow microphone access when macOS asks. Start speaking when the chat shows **Listening**.

Flare uses [GPT-Realtime-2.1](https://developers.openai.com/api/docs/models/gpt-realtime-2.1) for voice. You can interrupt an answer by speaking again. Try a short follow-up like “Just give me the next step.”

## Can I ask about an image?

Yes. Send the [screenshot or photo](https://aayush9029.github.io/flare-releases/blog/screenshot-to-chat/) in the chat before you start the call. In the example above, the first question was about the blue snow. After the reply, we hid Flare and asked, “What’s casting those long shadows?” The answer referred to the trees near the cabin.

At the start of a call, Flare includes up to 32 recent messages, 32,000 characters of conversation and three recent images. If an older detail matters, bring it into a recent message first. A photo in another app stays outside the conversation until you share it.

## Can I ask about an app while I talk?

Click the orb, type @ and choose an open app. Read the preview and click **Share with Voice**. Flare shares [a snapshot of the text](https://aayush9029.github.io/flare-releases/blog/app-context-mac/). If you edit the document, attach it again to share your changes.

## What does the orb do?

[Hovering over the orb reveals the mute and end call buttons](https://aayush9029.github.io/flare-releases/media/orb-controls.mp4)

Drag the orb away from the part of the screen you need. Click it to bring the conversation back. Hover over the orb to reveal the microphone and end-call buttons. The light moves with your voice and the assistant’s reply. When you mute the microphone, the light turns red and still reacts to the answer. With the chat focused, ⇧⌘M toggles mute and ⇧⌘V ends voice.

Hiding the chat leaves the microphone active unless you mute it. Opening a different thread, changing the active provider or its key, putting the Mac to sleep or quitting Flare ends the call. If the audio device changes, start voice again.

## Where is the transcript saved?

OpenAI receives microphone audio during the call and recent context from the thread. Flare stores the text transcript with your other messages on this Mac. It saves no audio recordings. To find a phrase later, press ⌘/ and search for it.

If the microphone permission was declined, open **System Settings → Privacy & Security → Microphone**, allow Flare and try again. If the voice circle is missing, check that OpenAI is selected and a text answer has finished.
