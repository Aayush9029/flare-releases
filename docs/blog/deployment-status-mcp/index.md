# How to show a deployment pipeline in an MCP reply

Return a pipeline widget from your build server. Show completed stages, elapsed time and a short status so you can tell an upload from a verified deployment.

[Flare](https://aayush9029.github.io/flare-releases/blog/deployment-status-mcp/) · Aayush Pokharel · 2026-12-13

The build passed. The tests passed. Is the new site live? In this example, the upload is still running and the verification step hasn’t started. Two green checks answer only the first half of the question.

![Build and Test completed in 48 and 50 seconds, with Deploy still uploading and Verify waiting](https://aayush9029.github.io/flare-releases/media/guides/deployment-pipeline-stages.webp)

## What should the server return?

An MCP tool can put the card in `structuredContent.widget`. Give every stage a title, a short duration and a detail that says what actually happened. Mark completed stages with `checked`.

```json
{
  "structuredContent": {
    "widget": {
      "template": "pipeline",
      "title": "Deploy preview",
      "value": "1m 48s",
      "subtitle": "Uploading",
      "items": [
        { "title": "Build", "value": "48s", "checked": true, "detail": "Artifact ready" },
        { "title": "Test", "value": "50s", "checked": true, "detail": "Tests passed" },
        { "title": "Deploy", "value": "10s", "detail": "Uploading" },
        { "title": "Verify", "detail": "Waiting for deploy" }
      ]
    }
  }
}
```

In this example, click **Test** to see “Tests passed” or **Verify** to see “Waiting for deploy.” A status returned by a tool is a snapshot. Ask for the same run again to get a later reading.

## How can I tell which build is live?

Have the tool compare the published revision with the revision the job built. Put the observed revision and URL in the final stage detail. Leave that stage incomplete if they differ. An HTTP success alone could come from the previous version.

If you add a retry button, pass the run ID to a tool on the same server. Include the environment in the label. Enabled MCP tools can perform writes immediately, so **Retry preview** and **Deploy production** should be easy to distinguish.
