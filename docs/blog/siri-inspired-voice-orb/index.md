# How Flare’s Siri-inspired voice orb shows call status

See how a floating Mac voice orb distinguishes listening, thinking, speaking and waiting for approval, even when the microphone is muted or motion is off.

[Flare](https://aayush9029.github.io/flare-releases/blog/siri-inspired-voice-orb/) · Aayush Pokharel · 2026-12-13

A voice orb has to answer two questions at once. Can the assistant hear me? Is it still working on my last question? Flare keeps microphone mute separate from the phase of the call. That lets the orb turn red while it keeps moving to a spoken answer.

Siri’s compact presence inspired the shape. The behavior comes from Flare’s own [voice session](https://aayush9029.github.io/flare-releases/blog/realtime-voice-mac/), including a moment when the assistant needs help from the person at the keyboard.

[The floating Flare orb reveals microphone and end call controls as the pointer moves over it](https://aayush9029.github.io/flare-releases/media/orb-controls.mp4)

## What happens in the silence after a question?

Ask Flare to save a note. While you speak, the ribbons follow the microphone. At the end of your sentence the microphone level drops to zero. If that were the only input to the animation, the orb would go quiet right when you want reassurance that Flare heard you.

The session changes from **Hearing you** to **Thinking**. A glow gathers in the middle of the orb, and the ribbons rock through a small angle. The same effect runs while Flare connects. Its rhythm carries no estimate of how much time remains.

A request to send an email pauses so you can check the recipient and message. Continuing to pulse would invite you to wait for something only you can do. Flare turns off the processing effect and changes the orb’s accessibility value to **Review in chat**. Click the orb to reopen the conversation and review the action.

## Why keep mute separate?

Suppose the assistant starts reading the note back just as you mute your microphone. The session can be both speaking and muted. Flare picks the playback meter for the [movement of the ribbons](https://aayush9029.github.io/flare-releases/blog/audio-reactive-metal-shader/) and keeps the red tint. When the answer ends, the red orb settles into a still frame.

The order matters for the spoken status, too. The orb gives a pending review first priority, then mute, then the ordinary call phase. Someone using VoiceOver can hear that an action needs attention even with the microphone muted.

## Can you use the orb without motion?

With Reduce Motion on, the renderer draws a still image when its state changes. The orb exposes actions to show the chat, mute or unmute the microphone, and end the call. Those actions stay available when the pointer is elsewhere and the two buttons are hidden.

A useful check is to hide the main panel with ⇧⌘Space during a call. The call continues. Try to discover the microphone state, get back to a pending review and end the call without relying on the animation.
