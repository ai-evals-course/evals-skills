---
name: build-review-interface
description: Build a browser interface for reviewing AI traces and collecting human annotations or labels.
---

# Build a review interface

## Inspect the review task

Read representative records and identify what the reviewer needs to decide. Collect free-text observations for open review. If the reviewer has a defined criterion, use the labels it calls for and allow uncertain cases to be deferred.

## Data Display

Format all data in the most human-readable representation for the domain. Emails should look like emails. Code should have syntax highlighting. Markdown should be rendered. Tables should be tables. JSON should be pretty-printed and collapsible.

- **Collapse repetitive elements.** If every trace shares the same system prompt, put it in a `<details>` toggle.
- **Extract and surface key metadata.** If traces contain a property name, client type, or session ID buried in the data, extract it and display it prominently as a header or badge.
- **Color-code by role or status.** Use left-border colors to distinguish user messages, assistant messages, tool calls, and system prompts at a glance.
- **Group related elements visually.** Tool calls and their responses should be visually linked (indentation, shared border).
- **Collapse what doesn't help judgment.** Verbose tool response JSON, intermediate reasoning steps, and debugging context go behind toggles.
- **Highlight what matters most.** Make the primary content reviewers judge visually dominant. Bold key entities (prices, dates, names). Use font size and spacing to create hierarchy.
- **Show the full trace.** Include all intermediate steps (tool calls, retrieved context, reasoning), not just the final output. Collapse them by default but keep them accessible.
- **Sanitize rendered content.** Strip raw HTML from LLM outputs before rendering. Disable images in rendered markdown if they could be tracking pixels.

## Design checklist

Check representative records in a browser using a separate test workspace.

- [ ] The layout, controls, and terminology stay consistent across records.
- [ ] Record navigation works with buttons and keyboard shortcuts. Shortcuts work for other primary actions.
- [ ] Pass and Fail look distinct when the task uses those labels.
- [ ] Reviewers can expand collapsed sections to read the full trace.
- [ ] Evidence renders in its natural format and stays readable in a narrow window.
- [ ] Notes and labels attach to the record by default. Feedback saves automatically and survives reload.
- [ ] Filters and links to evidence work when present.

For more design guidance, study the [Tau teaching app](https://github.com/ai-evals-course/tau-error-analysis). Open it locally or inspect the [trace reader](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/index.html) and [its styles](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/style.css). Adapt the design to the reviewer's data and task. Ignore Tau's benchmark grades and instructor material.
