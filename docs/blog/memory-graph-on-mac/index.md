# What do the lines in Flare’s memory graph mean?

Explore related memories on your Mac. Learn why two facts can look close without a link, why some names disappear and how to correct the text behind a dot.

[Flare](https://aayush9029.github.io/flare-releases/blog/memory-graph-on-mac/) · Aayush Pokharel · 2026-12-13

Each dot represents a saved fact. A line means Flare found a [similarity in the wording or meaning](https://aayush9029.github.io/flare-releases/blog/vector-search-on-mac/) of two entries and included that connection in the view. You can use that clue to find preferences worth checking together. Two dots that look close on your screen may simply overlap from that angle.

## Find the facts behind a suggestion

Open **Settings → Memory** with at least two saved facts. Search for one by name and click its row. Or open the **Related memories** card above the list. When there are no links, the card says **Explore memories**.

[Rotating Flare’s memory graph and reading a milk preference near the coffee order](https://aayush9029.github.io/flare-releases/media/memory.mp4)

Say you’ve switched from oat milk to soy and the old order keeps coming up. Select **Milk preference** and read the detail below the graph. Then check **Coffee order**. An agent may have updated one fact automatically while missing the other. Editing one leaves the other intact. Use the pencil to correct each fact that changed.

Drag to rotate, scroll or pinch to zoom, and use **Explore** to select a label that’s hard to reach. **Reset view** returns to the first memory and restores the original zoom.

## Why are some entries missing?

The graph includes up to 24 saved facts. It begins with the fact you opened, adds up to ten close matches when a vector is available, then fills the remaining spaces with recently updated entries. An unconnected dot may be there simply because you edited it yesterday.

The graph leaves out working notes and chat history. If you recall a conversation but can’t find a matching fact, use ⌘K to search your messages. The model might never have saved that detail.

Selecting a dot changes the focus within that group. To build a different group, return to **Memories**, find the fact you want in the list and open it from there.

## How does Flare decide which lines to draw?

Flare compares pairs that share a language, model revision and vector dimension. At 24 entries that’s at most 276 pairs. It keeps candidates with a cosine similarity of at least 0.48, considers the strongest first and caps each dot at four connections. A fifth candidate can disappear even when it cleared the threshold.

The layout draws linked dots toward one another and nudges crowded ones apart. Metal paints the lines and halos. Text labels that would collide can hide as you turn the graph. With Reduce Motion on, choosing a new memory brings it forward immediately. If the Metal renderer is unavailable, a grid of names still lets you inspect each entry.
