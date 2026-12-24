# Trace one good unit

Draw the path from order to acceptance. Give every step an owner, constraint source, waiting time, touch time, parallel capacity, yield and rework destination. Use one unit and time basis. A growing queue plus an exhausted downstream resource is stronger evidence than a long task alone.

For a serial line with scrap only, convert each station's input rate to final good units by multiplying through remaining yields including its own. Take the minimum and cap by demand. For return loops count repeat visits against capacity instead. Check downtime and batch arrivals before trusting averages.

Classify each requirement as physical, legal, protective, contractual or historical. For a historical rule, replay past cases without the step in a sandbox. Ask what defect would escape. Preserve protective controls and require responsible review for real-world changes. If a rule survives, narrow its scope before adding speed. Recompute the next bottleneck.

## Worked example • hypothetical
Intake handles 60 orders/hour. Review handles 40 and rejects 10% permanently. Dispatch accepts 45. Good output is 36/hour. Doubling intake adds zero. A reversible template test that raises review to 52 at the same yield moves the ceiling to 45. At $8 contribution per good unit and $40 extra hourly labour, the maximum gain is $32/hour. With demand of 38 the change loses $24/hour. Sample defects independently and revert on deterioration. Check upfront cash and time to payback separately.

## 1. Draw the boundary

A requirement such as “build a dashboard” describes a proposed component. Ask what someone must decide, when they need the answer and what delay costs. If a daily exception list supports the decision, prove that path first. If operators need intervention within seconds, test a streaming path against the deadline. Keep the real user and the acceptance event visible in both designs.

Separate latency for one item from completions per hour. In a serial chain add processing and wait times for a single item. For pipelined capacity use the slowest effective station. For parallel branches use the longest dependency path plus coordination overhead. A sum of worker durations is not elapsed time.

Write down a lower bound. A request that must read 200 MB across a measured 50 MB/s link needs at least four seconds of transfer without overlap or compression. A one-second target requires a smaller transfer, pre-positioned data or different bandwidth. Tuning a parser cannot close that gap. Validate actual bytes on the wire and include protocol overhead.

## 2. Instrument the handoff

Use an existing trace ID. Capture enqueue, start, finish, acceptance, rejection reason and repeat attempts. Compare normal traffic, a burst and a dependency failure. Calculate queue time separately from service time. When clocks disagree, use local monotonic durations. Track accepted unique IDs rather than raw completions. A retry storm can make the busiest worker look productive.

If arrivals exceed departures by 15 per minute, the queue grows by 900 per hour at that rate. After arrivals slow to 20 per minute against capacity of 35, it takes another hour to drain those 900. Provision for recovery as well as steady load. A long queue beside idle workers suggests a lock, routing problem or rate limit. Increasing worker count may intensify contention.

## 3. Challenge the step

For repeated work, identify the true equivalence key. Two equal IDs from different tenants, permission sets or versions are not interchangeable. Prefer request-local reuse for pure reads. Preserve order, multiplicity, error propagation and cancellation. Never merge writes solely because their payloads look alike. If a step enforces a guarantee, demonstrate another path enforces the same guarantee before changing it.

For an approval step, replay past decisions without executing them. Identify cases where the reviewer prevented loss, corrected bad data or exercised discretion. Automate preparation, not authority. For build pipelines compare dependency graphs before and after. Cache only deterministic outputs with complete invalidation inputs. Include a clean build as a reference.

## 4. Measure leverage

Suppose a release takes 40 minutes. Compile takes 12, two test suites run concurrently for 21 and 8, and publishing takes 7. Eliminating the shorter suite saves no elapsed time and loses coverage. Splitting the longer suite into two balanced jobs with two minutes of setup each could reduce its duration to 12.5 minutes if enough runners are free. The new best estimate is 31.5 minutes. Verify runner wait and flaky reruns before reporting a saving.

Compare buying a tool with building it. A reusable system costs $12,000 to build and $40 per run to operate. A purchased alternative costs $100 per run. They tie at 200 runs before maintenance. If only 120 runs are likely, buying costs $12,000 against $16,800 to build. Revisit if usage or reliability changes. Keep one-time investment, marginal contribution and payment timing separate.

## 5. Ship the smallest reversible proof

Choose one cohort and a representative load. State the stop condition in advance. Preserve the prior path until acceptance, compare defects and verify the fallback. If a change improves median speed but delays the slowest buyers, report the distribution. Check the queue downstream after the improvement and look for work shifted to support. End with the measured constraint that now limits output, or the missing instrumentation needed to locate it.

## 6. Choose between local and shared work

A team wants a central renderer for 12 products. Each currently spends five engineer hours a month maintaining a local renderer. The proposed shared service requires 30 hours of support a month, plus two integration hours per product. At 12 products the saving is six hours per month before migration. If the migration costs 180 hours, static payback is 30 months. At ten products the saving disappears. Ask how many teams have committed, which interfaces change and whether one outage now affects everyone.

Test one representative integration end to end. Compare output fidelity, deployment coordination, permission scope, uptime and fallback effort. A reusable library may capture most of the gain without a new network boundary. If the alternative is a service, identify the minimum isolation and recovery contract before counting savings.

## 7. Distinguish demand from capability

A support queue may be long because each ticket waits for customer evidence. Measure the proportion of time waiting on a customer before adding agents. If half the requests lack the same required field, test collecting it at submission. Measure successful resolutions per eligible visitor, including abandoned submissions. A shorter queue created by driving people away is not an operational gain.

When physical operations are involved, use measured limits supplied by competent operators. Treat changes to interlocks, load ratings, regulated processes and safety margins as outside a software optimisation. A simulation that runs faster does not establish a safe real-world operating envelope.

## 8. Close the loop

Give the owner a decision table with the baseline, intervention, predicted ceiling, observed result and reversal signal. Name the owner of each assumption. If the result exceeds the calculated ceiling, check the measurement boundary before celebrating. If the constraint moves earlier, repeat the trace from intake. If demand is exhausted, stop looking for capacity.
