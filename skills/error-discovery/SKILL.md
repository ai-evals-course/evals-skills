---
name: error-discovery
description: Discover recurring failures in AI traces or outputs by sampling records, reviewing evidence, and grouping open notes into failure categories.
---

# Error discovery

## 1. Inspect the data

Read a few different records. A record can be a single output or a full trace. Identify what the reviewer needs to judge, what evidence the export contains, and what varies across records. Start with a small random sample and add examples from useful slices, such as workflow or input length. Use fresh random examples for breadth and revisit a slice when you have a specific question.

## 2. Build or adapt the review interface

Put the evidence between a browsable record list and a notes panel when there is room.

### Design the review view

- Give the evidence the most space and contrast. Use smaller type for secondary details. Keep notes and navigation in reach while the reviewer scrolls.
- Render evidence in its natural form, such as a formatted document or table. Use consistent labels and restrained color for speakers or event types. Group related events through spacing or a shared container, such as a tool call and its result.
- Collapse repeated setup and verbose payloads. Keep an outcome or error visible when it helps explain what happened. Make raw details expandable and render imported content safely.
- Give pending suggestions a clear label wherever they appear.

Study the [Tau teaching app](https://github.com/ai-evals-course/tau-error-analysis) when available. Open a record in the running app or inspect the [trace reader](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/index.html) and [its styles](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/style.css). Look at how type and color draw attention. Check what stays in reach on a long trace. Try moving between records and saving a note with test data, or read the [review code](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/app.js). Look at how the [bulk review queue](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/queue.html) presents actions and how the [category view](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/codes.html) leads back to evidence. Adapt the styling to the user's data and any existing design.

Ignore benchmark grades and instructor material. Exclude them from the interface, sampling, and analysis. Derive filters from the user's data. Tau's transfer and frustration flags and voice/text selector are dataset examples. Use a range control when a numeric measure helps reviewers find useful examples. Turn count is one option for conversations. Show the filtered count separately from overall review progress.

For voice traces, read [Voice review](references/voice-review.md).

## 3. Collect notes and review suggestions

Have the reviewer write open notes about specific problems before proposing categories or suggesting more notes. A note can link to a quote, event, or timestamp. Let reviewers mark a record reviewed with or without a note and reopen it later.

Use **Suggest notes** on demand to find clear matches for problems the reviewer wrote about. Start with unreviewed records in a named scope. Revisit reviewed records when the reviewer wants to check a newly defined failure. Link each suggestion to evidence and return no suggestions when you find no clear matches. If the app has no model integration, store notes and suggestions where the coding agent can read and write them. When asked in chat, add suggestions to the same queue and tell the reviewer to refresh.

Show suggestions beside their source records and in a **Review all** queue. Let the reviewer edit, accept, or dismiss individual notes. Let the reviewer group suggestions by shared problem, with AI help on request. Show which notes a group action will accept. Save accepted notes with their origin, even after edits. Keep each record's review status unchanged. Use only reviewer-written notes as examples for future searches.

## 4. Analyze confirmed notes

Offer **Categorize with AI** on request to propose failure categories (axial codes) and apply them to saved notes. Show the categories in a flat list and a linked treemap. Let reviewers rename and merge categories, move notes, and open the source evidence from each category. Preserve manual assignments when suggesting categories again.

Size each tile by the number of distinct records in the category. Show the note count separately. Label the scope behind the counts. A record can appear in more than one category, and a discovery sample can favor certain slices. If the reviewer asks for nested categories, let them drill into a parent. Count distinct records at each level.

Summarize what was reviewed and which failures are worth investigating. Include source examples so the reviewer can decide what to fix or turn into an eval.

## Check the interface

Check a new interface in a separate test workspace with its own saved state. Open a long or busy record and check that the evidence is easy to find, including in a narrow window. Save a note and check that it survives reload. Accept a test batch and verify that review progress stays the same. Put two notes from one record in a category. Check that the tile counts one record and that both notes link back to their evidence.
