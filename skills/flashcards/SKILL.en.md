---
name: flashcards
description: Use when the user needs Flashcards (flashcards). You keep forgetting what you read and need self-test cards for vocabulary, concepts, or interviews.
---

# Flashcards (flashcards)

## When to use

You keep forgetting what you read and need self-test cards for vocabulary, concepts, or interviews.

## Workflow

1. Classify material: concepts, facts, procedures, contrasts → definition, cloze, step, comparison cards.
2. One point per card; the question must be answerable standalone.
3. Answers within 1-3 lines plus an example or memory hook; confusables get two-way comparison cards.
4. Tag difficulty and suggested review intervals; if huge, start with the core 20%.
5. Output as an importable table (question | answer | tags) for Anki-like tools.

## Output format

Card table (question/answer/tags/difficulty) + review cadence advice.

## Example prompt

```text
Use flashcards to turn these notes into cards with no answer hints in questions, as a table: <paste>
```

## Boundaries

Only use the source material; flag suspected errors instead of silently fixing them.
