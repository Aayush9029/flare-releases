# How to connect an editable Flare form to an MCP tool

Return a form from your MCP server. Give each field a unique title and use $form in a button argument to send the values the user actually edited.

[Flare](https://aayush9029.github.io/flare-releases/blog/mcp-widget-form-actions/) · Aayush Pokharel · 2026-12-13

A task draft usually needs one last change. The owner may be wrong, or the title may need a verb. Put the fields in the reply so the person creating the task can fix both before clicking the action.

![An Add a task form with an editable title, owner and notes field](https://aayush9029.github.io/flare-releases/media/guides/editable-mcp-task-form.webp)

## How do I send the edited fields?

Suppose your connected server offers a tool called `preview_task` that accepts a `fields` object and returns a preview. A second tool on that server can return this result.

```json
{
  "structuredContent": {
    "widget": {
      "template": "form",
      "title": "Add a task",
      "items": [
        { "title": "Title", "value": "Send the first draft" },
        { "title": "Owner", "value": "Maya" },
        { "title": "Notes", "detail": "Add details…" }
      ],
      "actions": [{
        "label": "Preview task",
        "tool": "preview_task",
        "arguments": { "fields": "$form" }
      }]
    }
  }
}
```

Change **Owner** to Alex. Type “Send before lunch” in **Notes**. Click **Preview task**. The server should receive Alex and the new note, even though the initial card said Maya. This makes a useful first test with a tool that only echoes its input.

## Why did the action get the wrong value?

- Use a different title for each field. Titles become keys in the submitted object.
- To pass one value, use `"$form.Owner"` as the entire argument value. Keep the same capitalization as the field.
- Check the tool name against the [connected server’s catalog](https://aayush9029.github.io/flare-releases/blog/mac-widgets-mcp/). A button returned by one server can call a tool on that same connection.

When you replace the preview with a tool that creates a record, change the button label to **Create task**. Enabled servers allow calls from every agent, and write actions can take effect immediately.
