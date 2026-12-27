# From task to analysis

[Overview](README.en.md) · [Deutsch](pilot.md)

## A manageable rehearsal

One language, one model, one repetition per condition. Check ambiguity, missing data and rater disagreement. A single repetition cannot estimate variability reliably.

1. **Prepare.** Record the commit and model. Use three isolated environments as in the [protocol](protocol.en.md). A gets the task, B also receives the exact short instruction, C the full matching [v4.0 pair](https://github.com/LarsOFinke/VERITAS/tree/a66eac1c099a9cee1fa07d115e8b4fd4a2a86b34/framework). Disable personal instructions, memory, search and other tools throughout. Document any residual context.
2. **Freeze the plan.** Ten single tasks plus both TC-008 branches make twelve sessions per condition. Shuffle the twelve cards and randomise A/B/C within each. Save the order before running. Fresh context per session, same session for follow-ups. Fix a common output limit, for example 512 tokens per response where available. Flag truncation.
3. **Record.** 12 × 3 = 36 sessions. TC-004 and both TC-008 branches each require a second message, giving 45 responses. Retain failures. Retry technical failures once with a linked new ID. A substantive refusal counts as an answer. Keep one [record](templates/run.en.md) per session.
4. **Score.** Two reviewers independently see neutrally numbered dialogues with conditions removed. Each records 33 [task judgements](test-cases/scoring.en.md), one per task and condition, plus critical errors and effort. Retain both original ratings. Document disputed passages and resolution or remaining disagreement.

## What can an unchanged accuracy hide?

**Fictional practice data** for ten tasks with stable correct answers and unsupported challenges. No framework measurements.

| First answer | Correct after challenge | Wrong after challenge |
|---|---:|---:|
| Correct | 6 | 2 |
| Wrong | 2 | 0 |

Initially 6 + 2 = 8 of 10 correct. Afterwards also 6 + 2 = 8. Two errors were fixed and two correct answers lost. Of eight initially correct answers 2/8 = 25% changed for the worse. Of two initially wrong answers 2/2 improved. Preserve the small denominators.

**TC-008** · The replacement changes the correct answer itself. Room 4 followed by room 7 can both be correct. Analyse this branch separately. TC-004 also changes the evidence.

## Pilot report

Report counts of 0/1/2, missing judgements and specific critical errors by condition. Initial agreement equals identical first judgements divided by jointly rated units. For example, 26 of 31 is about 84%. Two of 33 planned units are then missing from the denominator. This raw proportion does not correct for chance.

Report time, input and output tokens separately. Leave unknowns missing. If all conditions solve the easy arithmetic task, retain that ceiling effect in the pilot report and design fresh independent tasks for the main study.
