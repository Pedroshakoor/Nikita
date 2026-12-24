# Andrej Karpathy • evidence and limits

## Building a system you can understand
In [A Recipe for Training Neural Networks](https://karpathy.github.io/2019/04/25/recipe/) the expensive run comes late. Inspect examples, earn confidence in the plumbing, then buy complexity. A small batch that refuses to fit is useful evidence of a wiring error. A batch that fits says nothing about generalisation. In [micrograd](https://github.com/karpathy/micrograd), scalar operations make the computation graph legible and tests compare against PyTorch. Carry the reference test into the faster implementation.

At [1:28:30 in the Fridman interview](https://lexfridman.com/andrej-karpathy), the Tesla data engine connects failures in the field to training examples. The transferable part is the feedback loop. Keep a separate natural-frequency sample when deliberately collecting difficult cases. Otherwise a better system can look worse as the test set hardens.

## What ships
[Throwaway coding](https://x.com/karpathy/status/1886192184808149383) describes giving up detailed understanding for speed. The [anniversary retrospective](https://x.com/karpathy/status/2019137879310836075) distinguishes professional agent supervision. Decide who must maintain an artefact before deciding how much review to buy. [HackerTube](https://x.com/karpathy/status/2116957135661945283) starts with one frustrating recommendation feed and an existing comment corpus. The [map experiment](https://x.com/karpathy/status/2125779541952246039) combines heterogeneous data. Both suggest starting with a visible end result. For production, test source freshness, rights, missing joins and cherry-picked outputs.

[Autoresearch](https://github.com/karpathy/autoresearch) fixes the evaluator and time budget while allowing changes to training. A comparable run still needs comparable hardware. A search over many trials can overfit validation.

## Economics
The [Eureka Labs announcement](https://x.com/karpathy/status/1813263734707790301) proposes pairing expert-built material with AI assistance. It establishes an education product thesis. It does not disclose profit, pricing or retention. Test whether learners finish a fresh problem unaided, then price the inference and human help per successful learner. This is our proposed test.

## Compare six different engineering choices

### Where to draw the abstraction boundary

[Micrograd engine](https://github.com/karpathy/micrograd/blob/master/micrograd/engine.py) represents scalar values with local backward rules. The revealing case is a repeated operand. In x times x, a traversal may visit the same parent once, yet both contributions must reach its gradient. The implementation accumulates them. [The comparison tests](https://github.com/karpathy/micrograd/blob/master/test/test_engine.py) exercise forward values and derivatives against a separate implementation. A developer can transfer that pattern to pricing or permissions by constructing independent expected outputs. Duplicating the same helper in the test would preserve its bug.

[MinBPE](https://github.com/karpathy/minbpe) separates a basic implementation from a regex-aware tokenizer. Even when a merge procedure is correct, a different pre-split changes the pairs available for merging. Special tokens introduce policy choices. A round trip to the original text therefore establishes less than parity with a particular model. Compare token IDs for the same strings and settings. Start debugging at the earliest differing segmentation. A tokenizer change can invalidate stored offsets, cached counts and cost estimates.

### Where to put the reference

[llm.c](https://github.com/karpathy/llm.c) puts a PyTorch path beside lower-level implementations. Inspect [the C check](https://github.com/karpathy/llm.c/blob/master/test_gpt2.c) for intermediate comparisons across training steps. A kernel may produce plausible logits yet update weights incorrectly. To isolate the first divergence, freeze initial state and compare output, loss, gradient and subsequent state separately. If translating a legacy service, record the first state write that differs. Matching the final screen alone can hide wrong persisted data.

[Zero to Hero](https://github.com/karpathy/nn-zero-to-hero) builds from small language models to larger mechanisms. Each successive version makes a previously hard-to-explain limitation visible. For a teaching request, start with a case where the cheap approach works. Give the learner a nearby case where it cannot work. Introduce the mechanism that separates them and ask for a prediction on a third case.

### What should stay fixed

[Nanochat](https://github.com/karpathy/nanochat) presents an end-to-end chat system with a training efficiency target defined against a quality threshold and hardware configuration. [Autoresearch](https://github.com/karpathy/autoresearch/blob/master/program.md) instead holds the training duration fixed and asks whether validation improves. In one experiment quality is constrained, in the other time is constrained. A third problem, serving, may constrain both and minimise money per accepted answer. Specify which contract applies before making a leaderboard.

The [training recipe](https://karpathy.github.io/2019/04/25/recipe/) recommends spending real time looking at the data. A useful application is to display a few examples after the last transformation, exactly as the network sees them. In a support assistant this means inspecting the final context after truncation. A relevant document in a search result is no help if the evidence is beyond the cut.

### How much autonomy to allow

The casual coding post and later discussion of agent oversight describe different stakes. Distinguish a disposable chart with no writes, a reusable feature with tests and a tool that can affect an account. For the last, measure the decision to act as well as the text. Require an independent authorisation boundary. A correct-looking answer after an unwanted write is a failure.

For commercial analysis use the published education thesis as a starting hypothesis. Compare an unaided exercise, a worked example and guided practice on a fresh transfer task. A longer session might mean engagement or confusion. Measure independent completion and human support minutes together. Avoid claims about the company's actual revenues.
