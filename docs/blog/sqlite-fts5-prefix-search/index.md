# Speeding up the first keystroke in SQLite FTS5

On a test history of 20,000 Flare messages, adding short prefix indexes cut the median one-letter search from 538 ms to 48 ms. The larger index cost us disk space.

[Flare](https://aayush9029.github.io/flare-releases/blog/sqlite-fts5-prefix-search/) · Aayush Pokharel · 2026-12-12

Open [Flare](https://aayush9029.github.io/flare-releases/), press ⌘K and type one letter. That first letter can be the most expensive query you send. By the time you finish typing a distinctive word, a conventional full-text index already has an excellent idea of which messages might match.

In our test vocabulary, almost every distinct term started with the same letter. A search for `w*` therefore made a useful worst case. A benchmark that only sent complete words would have missed the pause.

## Index the part people type first

SQLite’s [FTS5 prefix indexes](https://www.sqlite.org/fts5.html#prefix_indexes) store an extra index for each configured prefix length. We added `prefix = '1 2 3'` to the search table. The query still quotes each search term and puts the asterisk outside the quotes.

Flare shows conversations in its results. A single conversation might have dozens of matching messages. We take up to 300 ranked message hits first, then group them into at most 40 conversations. That bounds the work after ranking. Materializing the first result also keeps the call to `snippet()` in the portion of the query where SQLite accepts it.

## What changed on the same history?

We seeded 200 conversations with 100 messages each and 60 words per message. We ran the search query once to warm it up, then recorded the median of five runs on an M4 Pro. These are in-memory SQL timings. Typing, laying out results and drawing the window add their own costs.

| Query | Before | After |
| --- | --- | --- |
| `w*` | 538.34 ms | 47.69 ms |
| `w20*` | 26.62 ms | 15.82 ms |
| `w4000*` | 1.02 ms | 0.56 ms |

The compacted database grew from **21.23 MiB to 29.80 MiB** across the whole schema change. If your users submit complete search terms, measure their actual queries before buying that extra space.

## Deletion exposed a second problem

The message identifier is text. Looking it up in an unindexed FTS column for every message made deleting a long conversation expensive. Flare now maps that identifier to an explicit integer primary key and uses the integer as the FTS row ID.

That distinction matters after [SQLite compacts a database](https://www.sqlite.org/lang_vacuum.html). An implicit row ID can change. The migration and triggers keep the mapping stable. Our median delete time for 100 messages fell from 529 ms to 1.74 ms across five rolled-back transactions.

A useful regression check is to delete a middle conversation, compact the database, edit a surviving message and then search for its old and new wording. A fast search that returns a deleted line still fails the user.
