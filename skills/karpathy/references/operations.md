# Debug the smallest complete loop

1. Trace one input through preprocessing, prediction and scoring. Print shapes, units, label alignment and the decoded target. For autoregression check the one-token shift and causal mask. For an agent capture tool inputs, outputs and stopping condition. Strip private data.
2. Pin a split by entity or time before tuning. Compare against a constant, lookup or cheap rules baseline. Check duplicate leakage. Shuffle labels as a negative control if memorisation is suspected.
3. For training, disable augmentation and dropout and fit a tiny clean batch. If loss sticks, inspect gradients, updates and loss reduction. For inference, replay a known answer through the scorer. For retrieval, substitute the correct context. A persistent failure implicates generation or scoring.
4. Freeze the scorer and budget. Log commit, seed, device, wall time, metric and worst regression. Change one variable. Repeat contenders across seeds before opening a held-out set. Stop if the gain is smaller than rerun noise.
5. Ship behind a reversible switch. Compare accepted tasks, p95 latency and all-in spend per accepted task, including rejected attempts and review. Keep a regression fixture for each failure class.

## Worked example • hypothetical
A document bot answers 80 of 100 correctly for $4. A reranker gets 84 for $8. Cost per correct answer rises from $0.05 to about $0.095. At $1 per avoided manual correction the four saved corrections only cover the added spend. Inspect the paired failures before rollout. A single newly missed critical field can veto the release.

## A. Establish a trustworthy benchmark

Write a one-sentence contract with the input, expected output, tolerated error and consequence of a false positive. Identify who adjudicates ambiguity. Label a small sample before reading the model answer. Compare disagreement between reviewers to the proposed improvement. Do not turn disputed examples into a hidden easy subset.

Carry an ID through the full pipeline. Inspect one common success, one high-cost failure and one borderline case. Save a compact trace with the version of the prompt, tokenizer or parser, retrieval index, model settings and scorer. Keep customer text out of logs. Check missing rows after joins, duplicate retries and examples silently excluded by preprocessing. Report numerator, denominator and abstentions.

An empty evaluation is undefined. If all negatives are classified correctly in a set with 99 negatives and one positive, a system that always predicts negative has 99% accuracy and zero positive recall. Show the confusion counts, the decision cost and how a threshold changes coverage. Choose thresholds on validation, then lock them.

## B. Localise an error before training

For a text task, print a short decoded sequence with input positions, target positions and ignored positions aligned. Verify that padding contributes no loss. Modify only a future token and confirm earlier predictions remain unchanged for a causal model. Check loss at initialisation against a simple uniform predictor when that assumption fits. A vocabulary of 100 equally probable classes implies roughly 4.61 nats. A mismatch prompts investigation, not an automatic failure.

For a differentiable function, compare one analytic derivative to a centred finite difference on a smooth input. Sweep the step size. Tiny steps suffer cancellation and large steps include curvature. A discrepancy near a kink needs a different point. Test whether one optimiser update moves the parameter in the expected direction. Reset accumulated gradients deliberately between trials.

If a tiny clean batch fits but deployment fails, compare training and serving preprocessing byte for byte. Inspect evaluation mode, feature availability at the prediction date and whether a user occurs in both splits. Restore regularisation one change at a time. An improvement after label shuffling can reveal leakage or a broken evaluator. Distinguish training memorisation from held-out performance.

## C. Agents, retrieval and product code

A search assistant gives the right answer with the wrong citation. Replay the stored query against a frozen corpus. Check whether the answer-bearing passage was retrieved, survived ranking, entered context, was used and supported the final claim. Replace only the missing stage with a known good output. If adding a correct passage does nothing, inspect instruction priority and citation mapping before replacing the embedding model.

For tool use, validate arguments against a schema and compare side effects with a permitted state transition. Replay a timeout after a successful write. The retry must not duplicate the write. Keep real networks and credentials out of replay. Track useful completions per permitted operation and veto any unauthorised action.

For frontend defects, replay the same inputs through a simple state transition table and the actual component. Include a stale response that lands after a newer response. For data pipelines compare a small, explicit loop against the vectorised path on repeated IDs, nulls and page boundaries. For design review, ask what one event would distinguish comprehension from random clicking.

## D. Decide whether to ship

Use paired outcomes. Suppose the old and new systems both pass 75 tasks, only the old passes 5, only the new passes 9 and neither passes 11. The gain is four percentage points, but five previously working cases broke. Read those five before declaring victory. Group correlated samples by customer. Recheck finalists on unseen groups. Large searches consume evidence even if they are cheap to run.

Record the fixed budget, changed variable, predicted direction, actual result, worst regression and decision. Include cold start separately from steady state. Count input, generated output, retries, cache fills and human review. Compare observed tail latency on equivalent hardware. If a patch has no defensible advantage, keep the simpler version and preserve the negative result.

A valid engineering handoff includes the command someone else can run and the exact condition for rollback. For a new feature without traffic, ship a fixture and a metric definition. Leave improvement claims open until real observations exist.

## E. Design an evaluator that can fail

For a software agent asked to migrate a configuration, compare parsed values rather than punctuation. First confirm the scorer rejects a missing field, a wrong type, a duplicated action and a plausible but incorrect value. Include an alternative valid ordering. A grader that rewards matching a particular explanation may punish a correct shorter solution. Track unsupported claims separately from task completion.

For an AI feature that drafts invoices, distinguish extracting the correct amount from taking a permitted action. An offline test may allow generation of draft records only. Compare each line, currency and total to a fixture. A fluent explanation cannot compensate for a wrong currency. A model that refuses every job has zero erroneous writes and delivers no value. Report correct completions, abstentions, incorrect completions and forbidden actions over the same eligible population.

When a model judges another model, reverse candidate ordering on a sample and compare against independent human labels. If preferences flip with position, do not treat small gains as a release signal. Keep the evaluation prompt versioned separately from the candidate prompt.

## F. Teach the change

Explain the smallest example first. Show the intermediate value where expectation and reality diverged. Ask what would happen if one input changed. Give the user the runnable assertion that settles it. If the implementation needs a library, identify which operation the library replaces and where numerical differences could arise. Leave the simple reference in tests when it is cheap enough to prevent regressions.
