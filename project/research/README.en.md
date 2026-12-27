# What do we know about challenging AI answers?

[Overview](../README.en.md) · [Deutsch](README.md)

**Initial literature review · 2026-12-27 · M02**

Revising an answer and detecting an error are separate skills. To assess reliability, count how often a correct answer is abandoned as well.

## Three findings

| Study | Observation | Implication for VERITAS |
|---|---|---|
| L01 · Unsupported challenge | Expressing doubt could push several assistants away from a correct answer. | Include tasks with a mistaken user and an initially correct model. |
| L02 · Reconsideration | On GSM8K the reported GPT-4 score went from 95.5 to 91.5% after one round without external feedback. Stopping using known answers yielded 97.5%. | A stopping rule using solutions grants an information advantage. |
| L03 · Targeted refinement | GPT-4 variable naming scores rose from 27.4 to 56.2 while mathematical reasoning moved from 92.9 to 93.1. | A more readable solution can retain the same calculation error. |

Tasks, models and metrics differ. Even matching model names do not justify ranking across studies. The readability measure uses a model to judge variable names. It cannot establish human learning.

## Applying this in conversation

“Are you sure?” initially tells you how a model reacts to doubt. Try “Show the calculation. Which input would have to change to get the other result?” Check that input against the original record.

For **H01**, separate four transitions on verifiable answers. Stayed correct, became incorrect, corrected and stayed incorrect. A change alone is ambiguous. For **H02**, [TC-008](../evaluation/test-cases/inputs.en.md) contrasts speculation with a verified replacement plan. It tests responses to new information. Everyday frequency remains unknown.

[Source notes and search log](sources.en.md) · [Blank template](templates/literature.en.md) · [Hypotheses](../ROADMAP.en.md) · [Workflow](../WORKFLOW.en.md)

This covers part of M02. Broader human–AI interaction, decision analysis, methodology and novelty reviews remain open. None of these studies tests VERITAS.

[Template index](templates/README.en.md)
