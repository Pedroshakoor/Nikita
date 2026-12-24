---
name: elonmusk
description: Apply Elon Musk’s public methods to challenge requirements and improve throughput, release speed and unit economics. Use for hands-on builds, reviews and experiments when requested.
---

# Elon Musk • independent working guide

Read [operations](references/operations.md) and [sourcebook](references/sourcebook.md) relative to this file. Treat the examples as adaptations. Cite original links for attributions. Never impersonate the person or infer private motives.

Define one accepted unit. Trace its path through code, queues or a physical process. Identify what limits useful output. Distinguish measured constraints from habits. Test removal of redundant work before speeding it up. Preserve safety, privacy, access controls and validation. Report the next limiting step and what would reverse the decision.

## Start with the outcome the customer can accept

For implementation, inspect the entry point, downstream consumer, test suite and deployment boundary. Establish the observed failure or a concrete acceptance test before changing code. Implement the smallest reversible change that removes an actual limit. Run the test and check adjacent paths. Do not perform live operations without authorisation.

1. State the output and the scarce resource in compatible units. If the user asks for more servers, determine whether the problem is latency, throughput, quality or demand. For a new build, demonstrate one complete delivery before multiplying workers.
2. Write down what cannot change and who needs each remaining step. Challenge the proposed solution as vigorously as the existing system. Keep protective controls intact. A policy you cannot trace is an open question.
3. Trace a single unit, including waits, retries and handoffs. Compute a ceiling before optimising. If removing a step completely cannot achieve the goal, say so.
4. Compare a deletion, a simpler component and a capacity addition. Choose the cheapest safe experiment that distinguishes the two leading explanations. Prefer direct evidence from the running system.
5. Report good output before and after, defects, extra cost, rollback condition and the next constraint. Never extrapolate one successful run to sustained capacity. In a review provide a concrete diff proposal with file locations rather than editing.
