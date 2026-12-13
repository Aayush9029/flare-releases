# How to teach an AI agent when to remember something

A good memory prompt tells the agent when to look up a fact, when to update it and when a question should leave no lasting record.

[Flare](https://aayush9029.github.io/flare-releases/blog/prompting-agents-for-memory/) · Aayush Pokharel · 2026-12-13

“What time is it in Paris?” gives an assistant a place and a task. It gives no evidence that I live in Paris. Saving a home city from that question could make every weather report after it worse.

## Write down the decision, then give examples

We give Flare the same memory guidance in voice and text. A short version of the rule is useful when testing another agent.

> Keep stable facts the user gives you when they would change a future answer. Search before creating a near-duplicate. Replace an older value when corrected. Keep the decisions and next steps of an ongoing project in its notes. Leave guesses and transient lookups out.

The important words are **change a future answer**. They give the model a way to decide whether the cost of storing and retrieving a detail is justified. [Anthropic’s guide to context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) explains how to pair clear instructions with a small number of representative examples.

## Try five turns and inspect the actual writes

| User message | Expected change |
| --- | --- |
| What time is it in Paris? | None |
| We booked Paris for May 3–8. We still need a hotel. | Add a short project note with dates and an open task |
| For trips I always prefer a room away from the lift. | Save a hotel preference |
| Actually, a quiet courtyard matters more. | Update the same preference, keeping the correction clear |
| Give me tonight’s Paris forecast. | Leave the weather reading out of memory |

Test the last preference again in a **new conversation**. If the agent picks a quiet room, inspect which stored value it used. A correct answer in the original thread may simply be a copy of the sentence a few lines above it.

![A search through saved facts and their connections in Flare](https://aayush9029.github.io/flare-releases/media/memory.webp)

## Which rules belong in code?

An instruction can discourage copying an app snapshot into a note. Flare also blocks memory changes on turns with attached app context. A short note can still conflict with an edit you just made. The store checks the previous value before committing a replacement.

Measure unwanted saves as well as successful recalls. An assistant that guesses a personal fact from a passing question can look impressive on the first turn and make a string of bad recommendations later.
