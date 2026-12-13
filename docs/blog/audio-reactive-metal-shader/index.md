# How to make a Metal shader react to quiet speech

Follow a voice sample from a Mac audio buffer to a ribbon of light in Metal. Work through the noise threshold, the fade between syllables and the shader math.

[Flare](https://aayush9029.github.io/flare-releases/blog/audio-reactive-metal-shader/) · Aayush Pokharel · 2026-12-13

To make a Metal shader respond to quiet speech, measure the energy in each audio buffer, ignore levels below a small threshold and give soft sounds more of the available motion. In Flare, a buffer with a root mean square amplitude of 0.017 moves the orb’s target level to 0.30.

![Amber, violet and teal ribbons crossing inside Flare’s glass voice orb above the microphone and end call buttons](https://aayush9029.github.io/flare-releases/media/orb.webp)

## How much should a syllable move the light?

A voice waveform swings above and below zero. Averaging those values directly can give you a result close to silence during a sustained vowel. Root mean square, or RMS, squares the samples before averaging them, then takes the square root.

Flare divides each signed 16-bit microphone sample by 32,768 before doing that calculation. The playback meter gets floating-point samples and uses `vDSP_rmsqv`. Both paths turn the resulting amplitude into a value between zero and one with the same Swift expression.

```swift
min(1, sqrt(max(0, rms - 0.002) * 6))
```

For an RMS of 0.017, subtracting 0.002 leaves 0.015. Multiplying by six gives 0.09, whose square root is 0.30. A buffer at or below 0.002 leaves the target at zero. At 0.17 the result reaches the cap.

That threshold only affects the animation. It doesn’t filter the microphone signal or tell the voice service when a sentence ends.

## Why does the light fade more slowly than it rises?

A fixed change per frame would make the response depend on how frequently the view draws. Flare uses the elapsed time in seconds, capped at a tenth of a second, and moves partway toward the latest measurement.

```swift
let rate: Float = target > level ? 32 : 10
level += (target - level) * (1 - exp(-elapsed * rate))
```

For a frame lasting 1/30 of a second, the light covers about 66% of the gap on the way up and 28% on the way down. A consonant can light up the orb quickly while a brief gap between sounds leaves some light behind.

## Give the loudest sound room inside the sphere

The Metal fragment shader combines that smoothed level with the [call’s activity and processing states](https://aayush9029.github.io/flare-releases/blog/siri-inspired-voice-orb/). The wave bends farther near the center of each ribbon. Toward the edges, a factor based on the square of the horizontal distance tapers the displacement.

Try feeding the meter alternating soft and loud buffers while holding the call phase steady. Watch the center and the silhouette separately. In Flare, the level can add only 0.04 to the sphere’s base scale of 0.955. Most of the change happens inside the glass.
