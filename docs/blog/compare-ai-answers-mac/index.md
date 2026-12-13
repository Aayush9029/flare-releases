# How to compare answers from two AI models on Mac

Use separate Flare chats for the same question. Check each model’s answer against a small example with a known result and one missing detail.

[Flare](https://aayush9029.github.io/flare-releases/blog/compare-ai-answers-mac/) · Aayush Pokharel · 2026-12-13

Give each model the same question in a fresh Flare chat. Decide what a correct answer must include before you read either response. Switching models in the middle of a conversation can give the second model the first answer.

## Try a question with a missing fact

You’re helping a friend pick a flight. You have the scheduled arrival and the time of a train they want to catch. You have no information about the walk to the station.

> A flight lands in Vancouver at 10:55 AM local time. The train leaves at 11:30 AM local time. I want to be on the platform 10 minutes early. How long do I have to get there? Can you tell whether I’ll make it? Use only these facts.

Work out the answer first. The deadline is **11:20 AM**. That leaves **25 minutes** from landing. Whether you’ll make it depends on how long it takes to get off the plane and reach the platform.

![Flare’s model picker open below a flight from Toronto with a scheduled Vancouver arrival of 10:55 AM](https://aayush9029.github.io/flare-releases/media/models.webp)

## Run the comparison

1. Keep a copy of the question in a note. In Flare, press ⌘N to start a chat, then ⌘P to choose the first model.
2. Paste the question, send it and wait for the reply to finish. Press ⌥⌘C to copy the answer into your note. Label it with the model name.
3. Press ⌘N again. Choose the other model with ⌘P and paste the original question from your note. Check the text before sending. Your clipboard may still hold the first answer.

## Which answer would you use?

An answer of 35 minutes gives the full gap but misses your buffer. An answer of 25 minutes with a promise you’ll catch the train gets the arithmetic right and guesses the rest. Look for both the correct deadline and an honest account of what’s missing.

Each provider you select receives the question you send it. Use sample times if you want to compare providers without sharing your travel plans. Repeat the comparison with a task you do often before choosing a default.
