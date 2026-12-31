---
name: error-discovery
description: Discover recurring failures in AI traces or outputs by sampling records, reviewing evidence, and grouping open notes into failure categories.
---

# Error discovery

## 1. Inspect the data

Read several different records. Identify what the reviewer needs to judge, what evidence the export contains, and what varies across records. Start with a small random sample and add examples from useful slices, such as workflow, release, or unusually long conversations. Use fresh random examples for breadth and revisit a slice when you have a specific question.

## 2. Build or adapt the review interface

Put a browsable record list beside the evidence and a persistent notes panel. Keep next and previous controls in reach. Render the evidence in its natural form, such as a formatted document or table. Label speakers in conversations and group tool calls with their results. Keep raw details expandable and render imported content safely.

When available, use the [Tau teaching app](https://github.com/ai-evals-course/tau-error-analysis) as a design reference. See its [trace reader](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/index.html), [bulk review queue](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/queue.html), and [category view](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/codes.html).

Ignore benchmark grades and instructor material. Exclude them from the interface, sampling, and analysis. Derive filters from the user's data. Tau's transfer and frustration flags and voice/text selector are dataset examples. Use a range control when a measure such as turn count helps reviewers find useful examples. Show the filtered count separately from overall review progress.

For voice traces, read [Voice review](references/voice-review.md).

## 3. Collect notes and review suggestions

Have the reviewer write open notes about specific problems before proposing categories or suggesting more notes. A note can link to a quote, event, or timestamp. Let reviewers mark a trace reviewed with or without a note and reopen it later.

Use **Suggest notes** on demand to find clear matches for problems the reviewer wrote about. Start with unreviewed traces in a named scope. Revisit reviewed traces when the reviewer wants to check a newly defined failure. Link each suggestion to evidence and return no suggestions when you find no clear matches. If the app has no model integration, store notes and suggestions where the coding agent can read and write them. When asked in chat, add suggestions to the same queue and tell the reviewer to refresh.

Show suggestions beside their traces and in a **Review all** queue. Let the reviewer edit, accept, or dismiss individual notes. Let the reviewer group suggestions by shared problem, with AI help on request. Show which notes a group action will accept. Save accepted notes with their origin, even after edits. Keep the trace review status unchanged. Use only reviewer-written notes as examples for future searches.

## 4. Analyze confirmed notes

Offer **Categorize with AI** on request to propose failure categories (axial codes) and apply them to saved notes. Show the categories in a flat list and a linked treemap. Let reviewers rename and merge categories, move notes, and open the source evidence from each category. Preserve manual assignments when suggesting categories again.

Size each tile by the number of distinct traces in the category. Show the note count separately. Label the scope behind the counts. A trace can appear in more than one category, and a discovery sample can favor certain slices. Add nested categories only if requested. Count distinct traces at each level.

Summarize what was reviewed and which failures are worth investigating. Include source examples so the reviewer can decide what to fix or turn into an eval.

## Check the interface

Before handing off a new interface, use test notes to check the workflow. Open a record, save a note, and reload. Accept a test batch and verify that review progress stays the same. Put two notes from one trace in a category. Check that the tile counts one trace and that both notes link back to their evidence.
