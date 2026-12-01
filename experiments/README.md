# Experiments

This directory is for code, benchmark definitions, experiment protocols, and reproducible results.

## Recommended layout

Each experiment should have its own clearly named directory, for example:

```
experiments/
  reasoning-reliability-baseline/
    README.md
    src/
    configs/
    results/
```

Do not commit private datasets, credentials, personal information, or large generated artifacts without checking licensing, privacy, and repository limits.

## Experiment record

Document:

1. Objective and hypothesis.
2. Model/system names and exact versions where available.
3. Dataset origin, license, selection criteria, and exclusions.
4. Prompting, tools, parameters, and environment.
5. Baselines and comparison conditions.
6. Metrics and scoring rules defined before evaluation.
7. Number of trials and treatment of randomness.
8. Results, uncertainty, failures, and limitations.
9. Instructions to reproduce the experiment.

## Reliability principles

- Keep evaluation data separate from development examples where feasible.
- Avoid cherry-picking successful runs.
- Report all relevant outcomes, including failures.
- Do not present benchmark scores as proof of general intelligence.
- Consider privacy, misuse, and unintended consequences before releasing artifacts.
