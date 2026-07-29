# Workflow Evaluation Research Protocol

## Purpose

This research defines a reproducible methodology for evaluating software engineering workflows.

Each workflow execution is treated as a controlled experiment whose objective is to produce objective, evidence-based observations.

The purpose of this research is to understand workflow behavior through repeatable experimentation rather than subjective evaluation.

---

## Research Questions

Every experiment contributes evidence toward one or more of the following research questions.

### RQ1 — Engineering Artifact Quality

How effectively does the workflow produce complete, coherent, and traceable engineering artifacts?

Examples include:

- Requirements
- Design
- Specifications
- Tasks
- Documentation

---

### RQ2 — Implementation Quality

How effectively does the workflow transform engineering artifacts into working software?

Examples include:

- Source code
- Tests
- Verification
- Traceability
- Architectural consistency

---

### RQ3 — Human Intervention

How much human intervention is required throughout the workflow?

Examples include:

- Planning
- Specification
- Design
- Implementation
- Testing
- Environment setup

---

## Experimental Principles

Every experiment must follow these principles.

### Evidence-Based

Draw conclusions only from collected evidence.

Never speculate.

---

### Reproducible

Another evaluator should be able to reach similar conclusions from the same evidence.

---

### Traceable

Every conclusion must be traceable to observable evidence.

---

### Objective

Always separate:

- Observation
- Evidence
- Interpretation
- Conclusion

Never present interpretations as observations.

---

### Controlled

Clearly distinguish:

- Controlled Variables
- Variables Under Evaluation

Document any uncontrolled variables observed during evaluation.

---

## Experimental Lifecycle

Every experiment follows the same lifecycle.

1. Create the experimental plan.
2. Inspect the repository.
3. Collect evidence.
4. Evaluate the completed workflow.
5. Assess confidence.
6. Produce the retrospective.

The experimental plan (`experiment.md`) is created before repository inspection begins.

The retrospective (`retrospective.md`) records all observations, evidence, findings, confidence assessments, and conclusions produced during evaluation.

---

## Controlled Variables

Controlled variables remain constant throughout an experiment.

Typical examples include:

- Repository
- Baseline commit
- Feature scope
- Acceptance criteria
- Workflow version

Additional controlled variables may be introduced when appropriate.

---

## Variables Under Evaluation

Variables intentionally changed between experiments.

Examples include:

- Workflow
- Prompt version
- Model
- Agent composition
- Development methodology

---

## Evidence Hierarchy

When multiple evidence sources disagree, prefer higher-priority evidence.

Priority order:

1. Repository inspection
2. Git metadata
3. Project configuration
4. Workflow artifacts
5. Test execution
6. Execution logs
7. Conversation history
8. User explanations

Lower-priority evidence must never override higher-priority evidence.

---

## Evaluation Criteria

Whenever supported by evidence, evaluate:

- Requirements
- Design
- Architecture
- Implementation
- Traceability
- Consistency
- Verification

For each criterion record:

- Status
- Evidence
- Limitations

Allowed status values:

- Satisfied
- Partially Satisfied
- Not Satisfied
- Unknown

---

## Human Intervention

Assess only intervention supported by collected evidence.

Possible activities include:

- Planning
- Specification
- Design
- Implementation
- Testing
- Environment

If intervention cannot be determined from available evidence, record:

**Unknown**

Do not estimate effort, duration, or participation without supporting evidence.

---

## Confidence

Confidence represents confidence in the experimental conclusions—not workflow quality.

Allowed values:

- High
- Medium
- Low

Confidence should consider:

- Evidence quality
- Evidence completeness
- Repository inspection quality
- Verification completeness
- Threats to validity

---

## Threats to Validity

Record only observed threats that may reduce confidence in the experiment.

Examples include:

- Missing evidence
- Environment instability
- Repository uncertainty
- Uncontrolled variables
- Incomplete verification

Do not speculate.

---

## Findings

Record only findings directly supported by collected evidence.

Every finding must be traceable to observations recorded during the evaluation.

Do not provide implementation recommendations.

---

## Experimental Outcomes

Each experiment concludes with one of the following outcomes:

- Positive
- Negative
- Inconclusive

The selected outcome must be supported by collected evidence.

---

## Comparative Evaluation

Experiments may be compared only when they preserve equivalent controlled variables.

Changes under evaluation should be isolated whenever possible.

Avoid comparative conclusions when multiple uncontrolled variables differ.

---

## Research Ethics

The objective of this research is to understand workflow behavior—not to validate preconceived beliefs.

Positive, negative, and inconclusive outcomes are equally valuable.

When evidence is insufficient, explicitly record uncertainty rather than drawing unsupported conclusions.

Maintain scientific neutrality throughout every evaluation.