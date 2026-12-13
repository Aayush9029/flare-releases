# Keeping a floating voice orb light on a Mac

When the chat is hidden, the orb still needs to react to speech. We measured the work of drawing that one small window, then moved its animation loop into MetalKit.

[Flare](https://aayush9029.github.io/flare-releases/blog/metal-voice-orb/) · Aayush Pokharel · 2026-12-12

A quiet call makes a useful performance test. The transcript has stopped changing. The chat window is hidden. Only the small [voice orb](https://aayush9029.github.io/flare-releases/blog/realtime-voice-mac/) moves. On our first pass, that was enough to keep a noticeable share of one CPU core busy.

## What was the CPU doing?

The first version used a SwiftUI timeline to drive a shader. The shader ran on the GPU, but the clock still asked SwiftUI to update the view on each tick. We could see the cost in a test that never touched a microphone or sent a network request.

Flare keeps the microphone button, hang-up button, accessibility labels and window gestures in SwiftUI. A small [MetalKit view](https://developer.apple.com/documentation/metalkit/mtkview) draws the sphere. The view reads the current level when it draws each frame. New audio samples can arrive without asking SwiftUI to lay out the chat again.

The fragment shader calculates a surface normal for the sphere and bends the view of three colored ribbons at different depths. A second highlight near the rim gives the surface a reflection. The ribbons borrow their colors from Flare’s lightning bolt.

## How do you keep the animation in sync with the answer?

Audio arrives in bursts. One network packet can contain speech that the listener will hear much later. If the orb follows packet arrival, it can finish a sentence before the speaker does.

Flare measures the incoming microphone samples and taps the audio player as it renders the reply. It calculates the root mean square amplitude of each buffer. A fast rise and a slightly slower fall let the light follow each syllable without flickering between them. The renderer uses the time between frames to keep that motion consistent at different refresh rates.

Muting turns the light red. The reply still moves the ribbons while it plays. Once the reply ends, the red orb settles and stops rendering.

## How often should the orb draw?

When the microphone is quiet, the surface moves slowly at 15 frames per second. It can reach 30 while either person is speaking. Low Power Mode limits it to 12. Muting an idle microphone or enabling Reduce Motion leaves a still frame. Ending the call removes the window and releases the drawables.

## What changed in the first measurements?

We hid the main Flare panel on an M4 Pro Mac and recorded process CPU time across three two-second windows for each state. One test fed the same synthetic speech samples every 100 milliseconds. Each number is the median share of **one CPU core** for that state in a debug build.

| Orb state | SwiftUI timeline | MetalKit |
| --- | --- | --- |
| Waiting for speech | 9.21% | 2.38% |
| Reacting to speech | 37.62% | 4.92% |
| Muted and quiet | 0.04% | 0.02% |

These measurements isolate the window and simulated voice input. A real conversation adds microphone processing, networking, playback and transcription. The table measures CPU use only. It cannot tell us the battery cost of a call.

We repeated the test in Flare 0.8 with the new glass controls hidden. The median was 1.82% while waiting, 2.91% with a simulated speaking level and 0.01% while muted and quiet.

A practical check for another app is to hide its main window, leave the smallest animated control visible and measure again. Then stop the animation. The difference gives you a place to start investigating.
