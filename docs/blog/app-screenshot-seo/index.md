# How to optimize Mac app screenshots for search

Show one real task, write the answer next to the image and check the smallest screen first. Readers should be able to follow the steps even while the picture loads.

[Flare](https://aayush9029.github.io/flare-releases/blog/app-screenshot-seo/) · Aayush Pokharel · 2026-12-12

For our [Mac voice guide](https://aayush9029.github.io/flare-releases/blog/realtime-voice-mac/), we wanted the first screenshot to answer one question. Can I ask about a picture by typing, then keep talking about it out loud?

A close-up of the voice button would tell you where to click. It would leave the connection between the photo and the conversation unclear. We kept the original image, the typed question and the spoken follow-up in one frame.

![A photo of snow, a typed question about blue shadows and a spoken question about their length in the same Flare chat](https://aayush9029.github.io/flare-releases/media/voice.webp)

## Start with a reproducible example

Use a sample account and a photo you can publish. Ask something with an answer a reader can check. If the feature concerns images, the photo itself should contain the evidence. In our example you can see the low sun, the cabin and the shadows.

We also tried a generated polish pass on the whole screenshot. It changed the shapes of small controls. For the published version we kept the generated wallpaper and sample landscape, then captured the actual app. At full size every key label still matches the product.

## What belongs in the alternative text?

Describe what the image contributes to the page. “Flare for Mac” works as a product name, but it tells you very little about the example. “A spoken follow-up about a photograph in the same Flare chat” explains the feature. Put the keyboard shortcut and the microphone requirement in the visible instructions.

Read the title, first paragraph and alternative text together. If each repeats the same pitch, give one of them a more useful job. The [Google image guide](https://developers.google.com/search/docs/appearance/google-images) covers descriptive text, context and image discovery.

## Make a low-bandwidth pass

1. Encode the full capture and a smaller version. Compare them at the final display size. Pay special attention to thin key symbols and text on translucent surfaces.
2. Give the browser the image width and height so it can reserve the space. Prioritize the first visible picture and defer images farther down the article.
3. Scroll to the next example before every file has loaded. Watch for a layout jump that moves the instructions you’re reading.
4. Open the guide on a phone. Try to answer the original question without zooming in.

The voice screenshot above is a 1,488-pixel square WebP, about 151 kB. The [QR code guide](https://aayush9029.github.io/flare-releases/blog/qr-code-for-link-mac/) uses a smaller capture of a single card. Both have a job to do at their [final display size](https://aayush9029.github.io/flare-releases/blog/image-aspect-ratio-mac/). The smallest letters still need a written explanation on a phone. That is why the voice guide opens with the exact steps for starting a call and hiding the panel.
