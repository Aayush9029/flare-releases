# How does hybrid search rank an AI agent’s memories?

Work through one recipe search by hand. See how exact names, SQLite FTS5 prefixes and vector similarity each change which saved fact comes first.

[Flare](https://aayush9029.github.io/flare-releases/blog/hybrid-memory-retrieval/) · Aayush Pokharel · 2026-12-13

Flare looks for an exact name, ranks matching words and checks for nearby sentence vectors. It combines the positions in those result lists so that a memory with both a word match and a similar meaning can move ahead of a result with only one strong signal.

## Try three searches for dinner

An agent can save a preference while you talk about dinner. To reproduce this example exactly, open **Settings → Memory** and add `Weeknight pesto` with the value “Pasta with basil and toasted pine nuts.” Keep the recipe quantities in the chat where you can change the serving size.

![Flare’s pesto recipe for four servings showing basil, olive oil, pine nuts and Parmesan](https://aayush9029.github.io/flare-releases/media/guides/pesto-recipe-serving-size.webp)

Try these queries in the search field at the bottom of the Memory pane.

- **Weeknight pesto** matches the normalized name. An exact name adds a full point to the score, enough to keep it first.
- **bas pin** matches the beginnings of “basil” and “pine.” The terms can occur apart. Both must match for this entry to qualify through full-text search.
- **quick dinner** has no matching words in this record. It can still surface if a compatible sentence model finds the idea similar enough.

Flare quotes each alphanumeric term and adds a prefix marker, so `bas pin` becomes `"bas"* "pin"*`. [SQLite FTS5](https://www.sqlite.org/fts5.html) orders these matches with BM25. Flare gives occurrences in the name a weight of four and occurrences in the value a weight of one.

## When can second place win?

Consider a hypothetical search with no exact name match. Start counting positions at zero. A word match contributes `1.3 / (12 + position)`. A vector match contributes `1 / (12 + position)` if its cosine similarity reaches 0.34.

| Memory | Word position | Vector position | Combined score |
| --- | --- | --- | --- |
| A | First | Outside the results | 0.1083 |
| B | Second | Second | 0.1769 |
| C | Outside the results | First | 0.0833 |

B wins because it appears near the top of both lists. Its score is a sorting value. Reading it as a probability would give a misleading impression of certainty.

## How many matches does the model receive?

A model in chat or voice can run this search automatically. The memory tool sends up to five matching names and values to the active provider. The answer may mention only one. Settings can show up to 50 results. Flare considers at least 24 candidates from each search method, increasing that number to twice the requested limit for larger searches. A wider search can therefore change the order, too.

If you already know the name, ask the agent to **recall Weeknight pesto by exact name**. That [direct lookup](https://aayush9029.github.io/flare-releases/blog/key-value-agent-memory/) skips ranking entirely.
