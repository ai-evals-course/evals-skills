# Review loop

## Breadth and depth

Error discovery alternates between two modes.

**Breadth.** Pick diverse samples and include fresh random records. The goal is to find different failure modes.

**Depth.** Once a mode is found, examine it thoroughly. Re-review earlier items and refine the definition.

Alternate between these. Review broadly until you find something, then examine that mode in depth, then go broad again.

## Suggest and review notes

Have the reviewer write open notes about specific problems before proposing categories or suggesting more notes.

Use **Suggest notes** on demand to look for clear matches to problems in reviewer-written notes. Start with unreviewed records in a named scope. Link each suggestion to evidence and return no suggestions when you find no clear matches. Let the reviewer confirm suggestions in context or use **Review all** to review a batch.

If the app has no model integration, store the review state where the coding agent can read and write it. Run the AI actions when the reviewer asks in chat. Save the results back to the app and tell the reviewer when to refresh.

## Categorize notes

Offer **Categorize with AI** on request to propose failure categories (axial codes) and apply them to confirmed notes. These are the notes the reviewer wrote or accepted. Match each note to an existing category when it fits, or suggest a new one. Preserve manual assignments when categorizing again. Keep example notes with each category so the reviewer can inspect the evidence.

## Encourage re-review

The reviewer's criteria shift as they see more data (criteria drift). When a failure mode becomes clearer, suggest re-reading some earlier records. Search reviewed records when the reviewer asks.

## Report and converge

Periodically:

- Report the failure categories with examples and counts. Keep pending suggestions separate from confirmed notes.
- Report how many records the reviewer checked and which slices they covered.
- Track convergence: are new records mostly repeats of known modes, or are they revealing new ones?
- When the rate of new discoveries drops, suggest stopping or narrowing focus. Point to evidence for the failures worth fixing or turning into evals.
