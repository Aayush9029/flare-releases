# How to check text contrast from two hex colors on Mac

Give Flare a text color and a background color. Compare their contrast ratio, swap them in the preview and copy a replacement swatch.

[Flare](https://aayush9029.github.io/flare-releases/blog/color-contrast-checker-mac/) · Aayush Pokharel · 2026-12-13

Two adjacent shades of gray can look nearly identical on a palette and land on opposite sides of the contrast threshold for body text. Start with the exact hex values from your design file.

> Make two contrast cards for regular text on white. Use #767676 on #FFFFFF for the first and #777777 on #FFFFFF for the second. Which pair meets the minimum for normal text?

The first pair measures about **4.54 to 1**. The second measures about **4.48 to 1**. The [W3C minimum for normal text](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) is 4.5 to 1 at level AA. Rounding both examples to one decimal place would hide the difference.

![A dark text sample on mint with a contrast ratio of 11.75 to 1 and a button to swap the colors](https://aayush9029.github.io/flare-releases/media/guides/text-background-contrast.webp)

## Why doesn’t the ratio change when I swap colors?

The calculation uses the lighter and darker colors in a fixed order. Click the arrows and the numbers stay the same. What changes is how the letters look against the larger field of color.

## How do I try another shade?

Ask for a palette containing both grays and two darker alternatives. Click a swatch in Flare to copy its hex value. Here’s a wider palette from another project.

![Six Pacific dusk color swatches from navy through mint, peach and plum](https://aayush9029.github.io/flare-releases/media/guides/copy-palette-hex-values.webp)

Use the final pair in the actual layout. On a translucent panel, the picture behind the text changes the visible background. Check the lightest and darkest areas behind the letters before relying on a single solid-color reading.
