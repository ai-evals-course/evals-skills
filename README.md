# Eval Skills

Skills that guide AI coding agents to help you build [product-specific](https://hamel.dev/notes/llm/evals/) AI evals (not foundation model benchmarks).

These skills guard against common mistakes we've seen helping 50+ companies and teaching thousands of students in our [AI Evals course](https://maven.com/parlance-labs/evals?promoCode=evals-info-url).

## Why skills for evals

There are many [easily avoidable footguns](https://hamel.dev/blog/posts/revenge/) in evals. These skills help you avoid them.

**evals-start** is the entry point. It looks at your situation and routes you to the right skill. Most of the time it will send you to one of these two:

- **[eval-audit](skills/eval-audit/SKILL.md)**, if you already have an eval pipeline. It inspects your setup and recommends next steps.
- **[error-discovery](skills/error-discovery/SKILL.md)**, if you have traces but haven't analyzed them yet. It builds an annotation interface and helps you sample traces.

## Installation

Install with [npx skills](https://github.com/vercel-labs/skills):

```bash
npx skills add https://github.com/ai-evals-course/evals-skills
```

Install one skill only:

```bash
npx skills add https://github.com/ai-evals-course/evals-skills --skill error-discovery
```

Check for updates:

```bash
npx skills check
npx skills update
```

## Available skills

| Skill | What it does |
|-------|-------------|
| [evals-start](skills/evals-start/SKILL.md) | Entry point. Routes to the skill that matches your situation |
| [eval-audit](skills/eval-audit/SKILL.md) | Audit an eval pipeline and surface problems with prioritized severity |
| [error-discovery](skills/error-discovery/SKILL.md) | Build a review app, select diverse samples, and organize your notes into failure modes |
| [generate-synthetic-data](skills/generate-synthetic-data/SKILL.md) | Create diverse synthetic test inputs using dimension-based tuple generation |
| [write-code-eval](skills/write-code-eval/SKILL.md) | Write code checks for objective failure modes |
| [write-judge-prompt](skills/write-judge-prompt/SKILL.md) | Design LLM-as-Judge evaluators for subjective quality criteria |
| [validate-evaluator](skills/validate-evaluator/SKILL.md) | Calibrate LLM judges against human labels using data splits, TPR/TNR, and bias correction |
| [evaluate-rag](skills/evaluate-rag/SKILL.md) | Evaluate retrieval and generation quality in RAG pipelines |
| [build-review-interface](skills/build-review-interface/SKILL.md) | Build custom annotation interfaces for human trace review |

## The error-discovery skill

Use [error-discovery](skills/error-discovery/SKILL.md) to review traces before
writing evals. Read a varied sample and write notes about what went wrong. Ask
for suggestions when you want to find more examples of a problem. Review them in
a batch, then group confirmed notes into categories you can trace back to the
evidence.

The [Tau teaching app](https://github.com/ai-evals-course/tau-error-analysis)
shows the layout and workflow for text and voice traces.

![Error discovery workflow](workflow.png)

Follow the [skill instructions](skills/error-discovery/SKILL.md) for sampling and review.

Once installed, point the agent at a dataset:

```
Can you help me do error analysis on traces.jsonl?
```

## Write your own skills

These skills address common eval mistakes. Start here, then write skills for your own data and domain. Matt Pocock's [writing-for-agents skill](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL.md) explains how to write instructions for agents.

## Beyond these skills

These skills cover eval work that applies across projects. The [AI Evals course](https://maven.com/parlance-labs/evals?promoCode=evals-info-url) also covers production monitoring, regression suites, and cost.
