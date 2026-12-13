# How to run a Mac script from a button in Flare

Build a small Mac control panel that copies a task and owner in one click. Pass edited form fields to a saved Bash script and review what runs on your Mac.

[Flare](https://aayush9029.github.io/flare-releases/blog/mac-control-panel-scripts/) · Aayush Pokharel · 2026-12-13

Ask Flare to save a script, then attach it to a button on a form. The button passes the current field values into the saved file each time you click. You can change the text without rewriting the script.

## Make a button for a handoff note

Suppose your team puts the owner in parentheses after every task. You’d like to type the title and owner separately, then paste one line into a meeting agenda. This example uses the first two fields in Flare’s task form.

![Example task form with Send the first draft in Title and Maya in Owner](https://aayush9029.github.io/flare-releases/media/guides/editable-mcp-task-form.webp)

Press ⇧⌘Space and ask for the file first.

> Save a Bash script called copy-task.sh that copies its first argument followed by its second in parentheses. Use printf and pbcopy. Save it without running it.

Review the source before choosing **Save**. This one line does the job.

```sh
printf '%s (%s)' "$1" "$2" | /usr/bin/pbcopy
```

The quotes keep a title with spaces together. The fixed format also lets you enter a title like “Review 50% draft” without treating the percent sign as an instruction.

## Connect the form to the saved file

> Create a form with Title and Owner fields. Give it a Copy task button that runs copy-task.sh with `$form.Title` and `$form.Owner` as separate arguments, in that order.

Enter “Send the first draft” and “Maya.” Click **Copy task**, check the code and both arguments, and choose **Run**. Paste with ⌘V. You should get **Send the first draft (Maya)**. Change Owner to Alex and repeat. Each click replaces the clipboard.

## What do I approve?

Choosing **Save** stores the file. Choosing **Run** on the button’s first use lets that button reuse the same script with edited values. Changing the file invalidates the old button. Ask Flare to reconnect it and check the new source.

Scripts run with your Mac account’s permissions, beyond the folders you share with the built-in Files tool. Keep credentials out of scripts and form fields. Results from button clicks stay on your Mac. If you ask the model to run a script directly, its output goes back to the provider.
