# How to turn a pull request list into a review queue

Ask Flare for a short review queue with author, pull request number and change counts. Open one change at a time and check the surrounding code.

[Flare](https://aayush9029.github.io/flare-releases/blog/review-pull-requests-mac/) · Aayush Pokharel · 2026-12-13

Three reviews are waiting. You have time for one before your next meeting. Start by asking which change another person needs, then look at how much of the change you can reasonably review.

## Build the queue from current data

Connect an MCP server with access to the repository or paste a short list you’re allowed to share. Specify the repository and which requests count as ready for review.

> Show open pull requests waiting on my review. Skip drafts. Include the author, number, additions and deletions. Put requests blocking another change first. If you can’t see dependencies, leave that ordering to me.

![Three sample pull requests with titles, authors, review numbers and line counts](https://aayush9029.github.io/flare-releases/media/guides/pull-request-review-queue.webp)

The example puts a player change, a search change and a widget preview in the same view. A short patch to a shared component may need more checking than a longer change to a single screen. Ask for the affected files before picking a review.

## Read a small diff in context

![A Swift diff keeping spacing at 16, changing blur from 18 to 24 and adding a radius of 12](https://aayush9029.github.io/flare-releases/media/guides/swift-code-diff.webp)

The unchanged spacing line tells you where you are. The red line removes a blur value. The green lines add a new blur value and radius. A useful follow-up is “Where is the new radius used, and which states can I compare before and after?”

For a longer patch, open the full diff at the same revision. Check the [build and test results](https://aayush9029.github.io/flare-releases/blog/deployment-status-mcp/) for that revision too. Expanding a line on a local card changes how much code you see. Approval and comments belong to separate repository actions.
