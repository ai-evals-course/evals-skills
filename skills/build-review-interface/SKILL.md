---
name: build-review-interface
description: Build a browser interface for reviewing AI traces and collecting human annotations or labels.
---

# Build a review interface

## Inspect the review task

Read representative records and identify what the reviewer needs to decide. Collect free-text observations for open review. If the reviewer has a defined criterion, use the labels it calls for and allow uncertain cases to be deferred.

## Build the interface

- Put a record list beside the evidence and keep notes or labels in easy reach. Give reviewers next and previous controls, a way to reopen a record, and progress for the current scope.
- Render the primary evidence in its natural form. Give speakers clear role labels and put tool calls next to their results. Keep the full available trace accessible, with verbose details expandable. Sanitize any rendered content.
- Add filters when they help reviewers find a meaningful slice of their data. Use stable record links and save feedback as reviewers work. Let notes point to evidence when the data supports it.

For a layout example, see the [Tau trace reader](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/index.html). Adapt it to the reviewer's evidence and decisions. Ignore Tau's benchmark grades and instructor material.

## Check the result

Open representative records in a browser using a separate test workspace. Check that the evidence stays readable on a narrow screen. Navigate to another record, save feedback, and reload to verify it persisted. Check any filters and evidence links you added.
