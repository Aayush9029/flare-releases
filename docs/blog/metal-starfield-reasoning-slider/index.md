# A Metal starfield that moves with a SwiftUI slider

Keep stars the same size as a slider grows. Flare uses local coordinates, separate speeds for three layers and a short trail behind each point of light.

[Flare](https://aayush9029.github.io/flare-releases/blog/metal-starfield-reasoning-slider/) · Aayush Pokharel · 2026-12-13

To keep stars from stretching as a SwiftUI slider grows, draw them in points measured from the track’s leading edge. Move them by the distance they’ve traveled. When the thumb slides right, the fill reveals more sky while each star keeps its size and course.

![Flare’s Pro Max reasoning slider with a purple starfield and a white thumb at the final stop beneath a flight and weather reply](https://aayush9029.github.io/flare-releases/media/effort.webp)

## Where should the stars appear?

The [reasoning choices](https://aayush9029.github.io/flare-releases/blog/reasoning-effort/) depend on the model. Some lists include a second set of effort levels for Pro. Lighting up the last two stops by position would give the same effort a different appearance depending on which model you chose.

Flare looks at the effort attached to each stop. Through **High**, the track shows a purple gradient. **Extra high** mixes in the starfield at a strength of 0.32. **Max** raises it to 0.67. While you drag, the thumb follows the pointer and the label previews the nearest choice. Releasing the thumb commits the selection.

## Use two coordinate systems for one track

Consider a star halfway across a 200-point fill. If the shader places it at half the available width, widening the fill to 300 points moves the star from 100 to 150 in a single drag. Every other star shifts by a different amount.

Flare lets the broad wash of color stretch with the track. The stars use a local coordinate measured in points. Three grids space their cells 6, 11 and 17 points apart. A hash of the cell coordinates gives each star a repeatable offset and brightness.

The shader subtracts each layer’s travel from the horizontal sample position. As travel increases, you see the same star farther to the right.

## How do you accelerate without a jump?

Multiplying the total running time by a new speed changes the distance for every past second. Ten seconds into a run, switching from 60 to 100 points per second would jump the field forward 400 points.

Flare eases the speed toward its new target and adds only the distance traveled during the latest frame. Near stars travel faster than distant dust. Each trail extends left, so a pixel near a cell boundary also checks the neighboring cell on its right. Otherwise, the trail would disappear at the seam.

For a quick visual check, drag slowly from Extra high to Max, then hold still. The stars should keep traveling after the thumb stops. With Reduce Motion or Low Power Mode on, the track keeps a still star pattern at those settings and pauses its animation timeline.
