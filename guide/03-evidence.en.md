# 3 · Verify sources and figures

[VERITAS](../README.en.md)  /  [Deutsch](03-evidence.md)  /  [User guide](README.en.md)

## Independently check sources, numbers and conclusions

A citation does not automatically make a claim correct. Check whether the source exists, is accessible and actually supports the statement for which it is cited.

### Source checks

- Does the source exist and can it be accessed?
- Was the original source checked, or only a search snippet, abstract or secondary report?
- Are author, title, date, version and location correct?
- Does the passage support the specific claim, or only part of it?
- Is the source suitable for the subject and sufficiently current for the timeframe?
- Are multiple sources independent, or do they repeat the same original report?
- Which conflicts of interest, methodological limits or selection biases matter?

### Numbers and calculations

For material calculations, request:

- Input values and data date.
- Units and denominators.
- Formula used.
- Calculation steps and intermediate results.
- Rounding and assumptions.
- Sensitivity to uncertain inputs.

**Example prompt:**

> Show the calculation in full. State input values, units, formula, intermediate steps and rounding. Independently check the result. Distinguish measurements, assumptions and scenarios. Do not imply more precision than the data support.

### Separate source checking from checking the inference

A source may be represented accurately while the conclusion drawn from it goes too far. Also ask:

> Even if all sources are represented correctly, does your conclusion actually follow from them? Which additional assumptions or causal steps does it require?

## Delegate independent research—with clear limits

It can be useful to let the AI select and sequence further checks. This reduces the user's workload and enables a coherent investigation. Delegation should nevertheless have a clear goal and stopping criteria.

**Example prompt for multi-stage research:**

> Independently carry out the further checks required by the question. Prioritize central claims, examine suitable primary sources, and actively look for relevant counterevidence and alternative explanations. Check numbers and conclusions. Continue until there is a reasoned level of epistemic saturation, not until artificial certainty. Ask follow-up questions only if missing information could materially change the conclusion. Then provide an overall assessment with evidence status, uncertainty and open issues.

### Epistemic saturation instead of an endless loop

Further research is useful when it is likely to:

- Verify or refute a central claim.
- Reduce a decision-relevant uncertainty.
- Examine a substantial counterfinding.
- Correct an identified error.

Further research is not automatically useful merely because another conceivable question remains. Ask the AI to state the expected knowledge gain of another step.

---

[← Check agreement and omissions](02-challenge.en.md)  ·  [Form a judgement →](04-judgement.en.md)
