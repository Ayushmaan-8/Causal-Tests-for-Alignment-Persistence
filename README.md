# Causal Tests for Alignment Persistence Under Model Transformation

An exploratory independent research project investigating whether alignment-relevant behavior that persists after model transformation also reflects persistence or functional replacement of the underlying causal mechanism.

## Research Status

**Status:** Early-stage / ongoing investigation  
**Version:** 0.2  
**Author:** Ayushmaan Jha

This repository contains a preliminary research note. It is **not a completed empirical study** and does not claim that the proposed direction is wholly novel.

The current literature review is targeted rather than systematic. The project's purpose at this stage is to formulate a defensible research question, map adjacent work, identify an underexplored intersection, and define a concrete first experimental framework.

## Research Question

> **When an AI system remains behaviorally aligned after capability growth or further optimization, does the same causal mechanism responsible for that alignment persist, or can aligned behavior survive while the underlying mechanism changes or is replaced?**

## Motivation

AI systems are often evaluated primarily through their observable behavior. That is necessary, but behavioral persistence does not necessarily tell us whether the internal computation responsible for that behavior has remained stable.

This project investigates the distinction between:

- **Behavioral persistence:** the model continues to produce the desired behavior.
- **Mechanistic persistence:** the same causal internal mechanism continues to influence that behavior.
- **Functional persistence:** the low-level implementation changes, but an equivalent causal computation continues to perform the same alignment-relevant function.

The question becomes especially relevant to AIAF's broader research challenge of finding alignment-positive properties that persist and strengthen as systems become more capable and undergo recursive change.

## Proposed Research Approach

The preliminary framework is:

1. **Operationalize a target behavior**  
   Select one simple, repeatable alignment-relevant behavior with an objective evaluation protocol.

2. **Identify a candidate internal mechanism**  
   Use activation analysis, probing, sparse features, circuit tracing, or related methods to identify a candidate representation or pathway.

3. **Establish causal influence**  
   Intervene on the candidate mechanism and measure whether the target behavior changes.

4. **Apply a controlled model transformation**  
   Transform the model using a reproducible update such as additional fine-tuning or capability-oriented training.

5. **Repeat the causal test**  
   Compare the original and transformed models in terms of behavioral effect, mechanism localization, and causal influence.

6. **Interpret the outcome**  
   Distinguish among mechanistic persistence, functional replacement, loss of the target behavior, and inconclusive evidence.

## Working Hypothesis

> **If an alignment-relevant behavior reflects a durable alignment property, then the internal mechanism causally responsible for that behavior should show some degree of persistence or functional conservation under controlled model transformations.**

This does **not** assume that literal neuron-level or circuit-level identity must remain unchanged. A higher-level algorithm may remain functionally conserved even when the low-level implementation changes.

## What Would Count as Interesting Evidence?

| Behavioral outcome | Mechanistic outcome | Possible interpretation |
|---|---|---|
| Behavior remains aligned | Same causal effect persists | Evidence consistent with mechanistic persistence |
| Behavior remains aligned | Original mechanism changes; another mechanism works | Possible functional replacement |
| Behavior remains aligned | Representation remains but intervention no longer matters | Representation persistence without causal persistence |
| Behavior becomes misaligned | Original causal mechanism is lost | Evidence that the transformation disrupted the target property |
| Behavior becomes misaligned | Original mechanism remains active | Mechanism may be necessary but insufficient |
| Inconclusive | Intervention or transformation is unstable | Methodological limitation; refine the experiment |

## Limitations

This is an early-stage research proposal. Important limitations include:

- Initial experiments may use small or open-weight models.
- Alignment-relevant behavior is difficult to operationalize without accidentally measuring superficial policy compliance.
- Literal component identity may be the wrong unit of analysis.
- Causal interventions may be unnatural compared with the model's ordinary computation.
- Distributed or redundant mechanisms may make single-feature analysis incomplete.
- Negative results may reflect measurement limitations rather than absence of an alignment property.
- The current literature review is targeted rather than systematic.

## Current Scope

The immediate goal is **not** to solve AI alignment or reproduce recursive self-improvement.

The immediate goal is to test a narrower measurement question:

> **When aligned behavior survives a model transformation, what exactly has persisted?**

Future work can progressively examine stronger transformations, broader model families, larger capability changes, and eventually questions involving self-modification.

## Repository Structure

```text
.
├── README.md
├── Causal_Persistence_Research_Note_v0.2.pdf
└── references.md
```

## Citation / Attribution

This research note draws on public research from the AI Alignment Foundation and adjacent work in mechanistic interpretability, alignment, safety preservation, circuit analysis, and model transformation.

See [`references.md`](references.md) for the current reference list.

## Note on Research Status

This repository intentionally distinguishes:

- **Established findings** from cited sources
- **Inferences** synthesized across the literature
- **Hypotheses** proposed for future testing

No empirical results are claimed unless and until experiments are actually conducted and documented.
