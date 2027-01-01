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

- [ ] The layout, controls, and terminology stay consistent across records.
- [ ] Record navigation works with buttons and keyboard shortcuts. Shortcuts work for other primary actions.
- [ ] Pass and Fail look distinct when the task uses those labels.
- [ ] Reviewers can expand collapsed sections to read the full trace.
- [ ] Evidence renders in its natural format and stays readable in a narrow window.
- [ ] Notes and labels attach to the record by default. Feedback saves automatically and survives reload.
- [ ] Filters and links to evidence work when present.

For more design guidance, study the [Tau teaching app](https://github.com/ai-evals-course/tau-error-analysis). Open it locally or inspect the [trace reader](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/index.html) and [its styles](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/style.css). Adapt the design to the reviewer's data and task. Ignore Tau's benchmark grades and instructor material.

## Testing

Check representative records in a browser using a separate test workspace. Use the project's test tools when helpful.

### Visual review

Open an ordinary record and a long or busy one at wide and narrow widths. Use screenshots when they help compare layouts.

- Check that the main evidence is easy to find and that navigation and feedback controls stay in reach.
- Check that text, tables, and code are readable where they appear. Look for raw data where the reviewer needs formatted content.
- Expand a long tool result or another collapsed detail and check that the full content is readable.

### Functional test

1. Load records and open one. Check that the evidence shown belongs to the selected record.
2. Go to the next record and back using the buttons and shortcuts. Verify that the selected record and position update.
3. Try the feedback the task uses, such as saving a note or applying a label. If there is a note editor, check that typing does not trigger navigation or review shortcuts. Reload and verify that feedback stayed on the right record.
4. If the app tracks review status, finish or defer a record and check that the counts match the action.
5. Where available, try filters and evidence links. Check that clearing a filter restores the list and that an evidence link opens the right place.
6. If the app offers suggestions, accept one and dismiss another. Verify that only the accepted suggestion was added to saved notes. For bulk actions, check that only the intended suggestions change.
7. If the app summarizes categories, check that each count matches its stated unit. Follow a category to its notes and back to the source evidence.
