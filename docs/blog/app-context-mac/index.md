# How to ask AI about an open Mac app

Type @ in Flare, choose an app and review the text from its focused editor. Attach it to your next message or share it in a running voice conversation.

[Flare](https://aayush9029.github.io/flare-releases/blog/app-context-mac/) · Aayush Pokharel · 2026-12-12

Suppose you have a note with a meeting point, a walking time and the hour the light reaches a cabin. You want to know when to leave. Keep the note open, press ⇧⌘Space and ask Flare about that note.

![A Notes attachment above a draft question about what to pack for a hike](https://aayush9029.github.io/flare-releases/media/chat.webp)

## How do I share the text of a note?

1. Click in the body of the note. This tells the Mac which editor you mean.
2. Open Flare and type @ at the beginning of your message or after a space. You can also click **Apps** or press ⇧⌘A.
3. Start typing the app name. Press ↩ to preview its text. On first use, allow Flare under **System Settings → Privacy & Security → Accessibility**, then choose **Try again**.
4. Check the preview, including any text beyond your selection. Press ↩ to attach it. The app’s icon and name appear above the message field.
5. Ask your question and press ↩ to send. To check the text again first, click the capsule.

![Reviewing the text of a winter hike note before sending a message](https://aayush9029.github.io/flare-releases/media/app-context.webp)

## Can I share a note while talking?

Yes. Click the floating orb to bring back your chat. Press @, choose the app and select **Share with Voice**. Ask your question when the capsule appears. You can also attach the note before you [start voice](https://aayush9029.github.io/flare-releases/blog/realtime-voice-mac/) with ⇧⌘V.

Click **×** on a capsule to remove that snapshot. ⇧⌘X removes the most recent one. During a voice conversation, this removes the item from the context used for future replies. It cannot recall information already sent or remove an answer that quoted it.

## Does Flare follow edits as I type?

No. Each attachment captures the text once. If you change a time in the note, remove the capsule and choose the app again. A queued message uses the snapshot you attached when you queued it.

## What can the provider see?

Choosing an app opens a local preview. Sending a message shares the attached text with your selected provider. Starting voice with a capsule or choosing **Share with Voice** sends it to OpenAI. The raw snapshot stays out of Flare’s saved message history. A reply or transcript can still include details from it.

Turn off **Allow app mentions** under **Flare Settings → General → App context** to disable the picker and clear pending snapshots. A voice chat using shared app text will end. You can also revoke Flare’s Accessibility permission in System Settings.

## Why is an app missing text?

Flare asks macOS for the focused editor’s plain text. Where an app has no focused editor, Flare looks for readable text in its front window. Protected fields are skipped. Some apps expose only visible content, so review the preview before sending. Flare marks partial previews for long documents.

For a chart, layout or app that exposes no usable text, press ⇧⌘C to [capture a specific part of the screen](https://aayush9029.github.io/flare-releases/blog/screenshot-to-chat/).
