---
name: error-discovery
description: Discover recurring failures in AI traces or outputs by sampling records, reviewing evidence, and grouping open notes into failure categories.
---

# Error discovery

## Phase 1: Understand the domain and data

Before building anything, study the dataset thoroughly. A record can be a single output or a full trace.

Ignore benchmark grades and instructor material. Exclude them from the interface, sampling, and analysis.

### 1a: Read and inventory the data

Load the file. Examine 5 to 10 records across the distribution, or the full dataset if it is smaller. For each record, identify:
- All fields, their types, and what they represent
- Which fields are the primary content the human needs to judge
- Metadata that helps the reviewer understand what happened
- Fields that vary across records and fields that stay constant

### 1b: Identify the content structure

The data could take many forms. Determine which pattern fits:

- Single text field, e.g., article, summary, email, essay, translation
- Input/output pair, e.g., prompt + completion, question + answer, instruction + result
- Multi-turn trace, e.g., a sequence of messages with different roles (system, human, assistant, tool calls, tool results, thinking/reasoning blocks). This is common for agent traces, chatbot logs, and agentic workflows.
- Code, e.g., source files, patches, diffs, with or without surrounding context
- Structured output, e.g., JSON, function calls, extracted entities, classifications
- Composite, e.g., a task description + an agent trace + a final output

For multi-turn traces specifically, identify:
- What roles or authors exist (system, user, assistant, tool, thinking, etc.)
- Whether there are tool call / tool result pairs
- Whether there are thinking/reasoning blocks
- What the logical grouping of turns is, e.g., one "step" = thinking + tool call + tool result

### 1c: Identify dimensions of variation

Think about what differs between data points and within each data point. You will use these dimensions to decide the visual design.

Between data points (vary across records):
- Metadata, e.g., topic, model, difficulty, source, label, task type
- Structural, e.g., length, number of turns, number of tool calls
- Outcome, e.g., a recorded success or failure

Within each data point (vary across parts of one record):
- Author/role of each segment (human vs agent vs system vs tool)
- Content type of each segment (natural language vs code vs JSON vs thinking)
- Importance/relevance of each segment (boilerplate system prompt vs the actual response)

### 1d: Think about what "bad" means

Name what the reviewer needs to judge and what evidence can support that judgment. Let failure categories emerge from the notes.

## Phase 2: Design the visual encoding

Before writing any code, choose visual cues for the differences the reviewer needs to see. Use Gestalt principles and information visualization fundamentals.

### Core Gestalt principles to apply

- Similarity (color, shape). Viewers perceive things that share a visual property as related. Use clear role labels and restrained color where those cues help the reviewer scan.
- Proximity (spacing). Viewers perceive things that are close together as grouped. Use this for logical units. Place turns in a conversation step close together, and separate steps by more space.
- Common region (containers, backgrounds). Viewers perceive things inside a shared boundary as grouped. Use this for multi-part content, e.g., a tool call and its result share a container.
- Figure/ground (opacity, contrast). Give the important evidence the most contrast and use lower contrast for repeated boilerplate.

### Visual encoding rules

Opacity / saturation. Use to show whether the human needs to read this content carefully.
- Reduce opacity only for content the human genuinely does not need to read, e.g., repeated boilerplate that is identical across records, verbose tool schemas, auto-generated headers. Ask yourself: "if I removed this, would the human miss anything?"
- Do not mute content by role. System messages, tool results, and thinking blocks can all contain the actual bug. Mute only specific content that is redundant or mechanical, regardless of which role produced it.
- Normal content gets full opacity.

Typography. Use for content type.
- Natural language prose: proportional font, normal size.
- Code: monospace font, slightly smaller.
- Metadata: small, muted, compact.
- Thinking/reasoning: italic or a distinct font treatment to signal "internal."

Border / container. Use for grouping related parts.
- Put a tool call and its tool result in a shared container with a subtle border.
- Separate an input/output pair with a clear divider, or place them side by side.

Show a compact flag in the header when an outlier is useful for review.

## Phase 3: Build the review interface

Reuse the user's review app when available. If you build one, start with a simple browser app that saves notes and review state as the reviewer works. Check that records keep stable links.

Study the [Tau teaching app](https://github.com/ai-evals-course/tau-error-analysis) when available. Open a record in the running app or inspect the [trace reader](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/index.html) and [its styles](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/style.css). Look at how type and color draw attention. Check what stays in reach on a long trace. Try moving between records and saving a note with test data, or read the [review code](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/app.js). Look at how the [bulk review queue](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/queue.html) presents actions and how the [category view](https://github.com/ai-evals-course/tau-error-analysis/blob/main/app/analysis/codes.html) leads back to evidence. Adapt the styling to the user's data and any existing design.

For voice traces, read [Voice review](references/voice-review.md).

### On-demand AI actions

- **Suggest notes.** Look for clear matches to problems in reviewer-written notes. Start with unreviewed records in a named scope. Link each suggestion to evidence and return no suggestions when you find no clear matches.
- **Categorize with AI.** Propose failure categories (axial codes) and apply them to notes the reviewer wrote or accepted. Match each note to an existing category when it fits, or suggest a new one. Preserve manual assignments when categorizing again.

If the app has no model integration, store the review state where the coding agent can read and write it. Run the AI actions when the reviewer asks in chat. Save the results back to the app and tell the reviewer when to refresh.

### App structure

1. **Read traces.** Give evidence the most space. Put it between a browsable record list and a notes panel when there is room. Keep the notes and record navigation in reach while the reviewer scrolls. Let reviewers mark a record reviewed with or without a note and reopen it later. A note can link to a quote, event, or timestamp.
2. **Review all.** Show pending suggestions beside their source records and in a separate queue. Label them clearly. Let reviewers edit, accept, or dismiss a suggestion and follow its link to the evidence. Let them group suggestions by shared problem, with AI help on request. Show which notes a group action will accept. Preserve the origin of accepted notes, even after edits. Keep each record's review status unchanged.
3. **Analysis.** Show a treemap beside a flat list of failure categories. Link each tile to its notes and each note to its evidence. Let reviewers rename and merge categories or move notes. Size each tile by the number of distinct records in the category. Show note counts separately and label the scope. A record can appear in more than one category. If the reviewer asks for nested categories, let them drill into a parent. Count distinct records at each level.

Add keyboard shortcuts to move between records and save notes. In **Review all**, add shortcuts to accept or dismiss suggestions. Show shortcut hints near their controls and keep global shortcuts from interrupting typing.

Derive filters from the user's data. Tau's transfer and frustration flags and voice/text selector are dataset examples. Use a range control when a numeric measure helps reviewers find useful examples. Turn count is one option for conversations. Show the filtered count separately from overall review progress.

### Content view design

Apply the visual encoding from Phase 2. Use a short header with a title and useful context. Render the primary content using the appropriate treatment per content type. Keep raw details expandable and render imported content safely.

For multi-turn traces (agent logs, conversations, chat):

- Give each turn a labeled block. Use a subtle border or background tint when it helps distinguish roles.
- Render thinking/reasoning blocks, when provided, in a visually distinct way while keeping full readability.
- Show tool call function names prominently. Put parameters in collapsible formatted JSON.
- Make tool results collapsible by default if they are long, with a summary line visible. Keep an outcome or error visible when it helps explain what happened.
- Group related turns with tight spacing and a shared container.

For single text content (articles, summaries, etc.):

- Render Markdown as formatted HTML.
- Render plain text with paragraph breaks.

For code / diffs:

- Use syntax highlighting.
- Make additions and deletions easy to tell apart.
- Show line numbers.

For input/output pairs:

- Stack them with a clear divider, or place them side by side if both are short.
- Label each section.

### Check the interface

Check a new interface in a separate test workspace with its own saved state. Open a long or busy record and check that the evidence is easy to find, including in a narrow window. Save a note and check that it survives reload. Accept a test batch and verify that review progress stays the same. Put two notes from one record in a category. Check that the tile counts one record and that both notes link back to their evidence.

## Phase 4: Select initial samples

1. Use the dimensions from Phase 1 to find slices worth reviewing.
2. Start with a small random sample and add examples from those slices without duplicates.
3. Prioritize diversity. The goal is discovering failure modes, not estimating how common they are.

## Phase 5: Run the interactive review loop

Have the reviewer write open notes about specific problems before proposing categories or suggesting more notes. Alternate between these two modes.

- **Breadth.** Pick diverse samples and include fresh random records to find different failure modes.
- **Depth.** Examine examples of a failure mode to refine what belongs in its category. As the reviewer's criteria change, suggest revisiting earlier records. Search reviewed records when the reviewer asks.

Report how many records the reviewer checked and which slices they covered. Give confirmed counts and examples by category, and show pending suggestions separately. When new records mostly repeat known problems, suggest stopping or narrowing focus. Point to evidence for failures worth fixing or turning into evals.

If the session ends before a human can review, test the app and give the user the command to launch it later. Stop any temporary server you started for the test.
