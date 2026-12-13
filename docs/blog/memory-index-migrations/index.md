# How to migrate SQLite memory indexes without stale results

Keep agent memories, FTS5 tokens and sqlite-vec rows consistent. Test a SQLite migration with a changed preference, a failed embedding and a reopened database.

[Flare](https://aayush9029.github.io/flare-releases/blog/memory-index-migrations/) · Aayush Pokharel · 2026-12-13

Give every saved fact a stable integer ID. Use that ID in both search indexes and update all three records in one SQLite transaction. Then test the old search terms after an edit. Seeing a new value in the editor proves very little about what an agent will retrieve.

Suppose you tell an agent “For filter coffee I always choose a bright citrus roast.” It saves the preference under `Beans for filter coffee`. A month later you switch to a dark cocoa roast, and the agent updates the same record. A search for `citrus` is a useful migration test, with one important caveat.

![A Flare coffee tasting card scoring aroma, body, sweetness and finish](https://aayush9029.github.io/flare-releases/media/guides/coffee-tasting-stars.webp)

## Start with a record that owns the text

Flare’s `Local agent memory` migration creates `agentMemories` with an integer primary key and a unique normalized name. The name can change. The ID stays attached to the fact. Both `memorySearch` and `memoryVectors` use it as their row ID. Automatic saves from chat and voice use the same storage operations as edits in Settings.

Register the vector module whenever the database pool opens a connection. SQLite registers [virtual table modules](https://www.sqlite.org/vtab.html) on a connection. Running that setup only on the connection that creates the schema can leave a later reader unable to query the vector table.

## Account for existing rows

Flare creates its memory table empty. Its insert trigger sends new names and values to an external-content FTS5 index. The update trigger removes the old terms before adding the new ones. The delete trigger removes the final terms.

If you’re adding FTS5 to an existing table, creating triggers leaves older rows unindexed. SQLite documents a [rebuild command for external content](https://www.sqlite.org/fts5.html#external_content_table_pitfalls). You’ll also need to encode existing facts separately if you want them in the vector index.

## What if a new embedding is unavailable?

Flare computes the replacement vector before entering the write transaction. Inside the transaction, it checks the record being edited, writes the fact and removes the old vector. A new vector goes in only when encoding succeeded. This lets the corrected text stay searchable even if the sentence model is unavailable.

## Verify each path independently

1. Reopen the database and recall `Beans for filter coffee`. Check that the ID survived and the value mentions cocoa.
2. Run a full-text query alone. The old prefix `citr` should miss that row and `coco` should find it.
3. Use a test encoder with distinct vectors for the two values. Check that the old vector disappeared, including on a failed re-encode.
4. Forget the record and repeat the lookups.

A real sentence model might still relate citrus to cocoa because both notes describe coffee. Separate tests let you distinguish a reasonable [semantic match](https://aayush9029.github.io/flare-releases/blog/vector-search-on-mac/) from a stale index.
