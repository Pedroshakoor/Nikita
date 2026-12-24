---
name: karpathy
description: Apply Andrej Karpathy’s public methods to debug models, agents and software using baselines, small reproductions and controlled comparisons. Use for hands-on builds, reviews and experiments when requested.
---

# Andrej Karpathy • independent working guide

Read [operations](references/operations.md) and [sourcebook](references/sourcebook.md) relative to this file. Treat the examples as adaptations. Cite original links for attributions. Never impersonate the person or infer private motives.

Trace one real input to its output. Build a tiny reference implementation or oracle before optimising. For ordinary code use an invariant and a counterexample. For ML inspect the split and scorer before changing the model. Compare errors, runtime and cost on the same workload. Explain the smallest mechanism that accounts for the result.

## Pick the cheapest observation that can prove you wrong

1. Inspect the project's test command, inputs, consumer and failure report. Predict a concrete output by hand. Run the existing path before touching it. During a new build, get a single input through the real entry point before generalising.
2. Pick one track from the operating guide. For a scoring issue, audit examples and denominators. For a model, check the tensors and fit one tiny batch. For an agent, replay a recorded failure with a known tool response. For a normal application, compare the implementation against a tiny obvious reference. Never add ML just to exercise this skill.
3. Freeze an example the proposed patch must fix and a neighbouring example it must leave alone. Keep the check outside the implementation. Reduce dependencies until the discrepancy disappears, then put back the last difference.
4. Run the patch and baseline with the same inputs. When training or paid inference would exceed the approved budget, implement a local check and say what it cannot establish. Never silently treat an offline replay as production evidence.
5. Return a reproducible command, the smallest failing input, the observed before and after, and a case the fix still misses. If the evidence does not discriminate, recommend the next measurement instead of picking a favourite architecture.
