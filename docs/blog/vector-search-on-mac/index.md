# How does on-device vector search work on a Mac?

Trace a saved preference from Apple’s sentence embeddings through Accelerate and sqlite-vec. Learn what to measure and what happens without an embedding.

[Flare](https://aayush9029.github.io/flare-releases/blog/vector-search-on-mac/) · Aayush Pokharel · 2026-12-13

A Mac can find a saved preference even when the question uses different words. Flare asks Apple’s Natural Language framework for a vector, a list of numbers representing the text. It compares that vector with compatible vectors in a local SQLite database. This part of a search needs no request to a hosted embedding service.

Tell a voice assistant “I prefer a window seat on flights.” In Flare, the model might save that preference under `Flight seats`. Later you ask “Where should I sit on a plane?” A word search for `plane` has little to work with. A sentence model might put the two phrases close together. A boarding pass still tells you which seat you actually got.

![A Flare boarding pass for Toronto to Vancouver showing seat 14A and gate D21](https://aayush9029.github.io/flare-releases/media/guides/boarding-gate-seat.webp)

The lookup runs on the Mac. When the agent uses that tool, the [current provider receives the matching facts](https://aayush9029.github.io/flare-releases/blog/agent-memory-privacy/) automatically. Searching in Settings lets you inspect the same library locally.

## How does Flare choose a sentence model?

Flare encodes the memory’s name and value together. A language recognizer picks the leading language when its confidence reaches 0.5, with English as the fallback for uncertain input. Short queries can be ambiguous. A few extra words in the language you used to save the memory can help.

Apple cautions against concurrent use of the same [NLEmbedding instance](https://developer.apple.com/documentation/naturallanguage/nlembedding). A Swift actor owns the models in Flare and processes one encoding at a time.

## Why store 640 numbers for a 512-number vector?

Flare uses Accelerate’s vDSP routines to convert the components to single precision and divide by the vector’s length. An input of `[3, 4]` becomes `[0.6, 0.8]`. Appending zeros preserves that length, so the same [sqlite-vec table](https://alexgarcia.xyz/sqlite-vec/features/knn.html) can hold a 512-component result and a 640-component result.

Equal storage widths don’t make those results comparable. The query restricts candidates to the same language, model revision and original dimension. If encoding fails, the saved text remains available through [exact names and full-text search](https://aayush9029.github.io/flare-releases/blog/hybrid-memory-retrieval/).

## Which part should you benchmark?

Flare’s memory benchmark seeds 10,000 synthetic vectors, saves one real embedding, reopens the database and checks whether “favourite drink” retrieves “Favourite beverage” first. Then it measures 100 samples each for encoding alone, database lookup with a prepared vector and the complete search. Separating those steps lets you see whether an indexing change helps the part a person waits for.

Random vectors rarely resemble a crowded set of travel preferences. For a harder relevance test, add notes on seat upgrades, boarding groups and train seats. Check whether your window preference still appears near the top, and repeat with the wording you actually use.
