---
type: mental-model
tags: [software-engineering, distributed-systems]
---

# Backpressure: make overload visible

## Idea
When downstream cannot keep up, signal that upstream should slow down. A bigger queue can absorb a short burst, but it cannot fix a sustained capacity gap.

## When it helps
Use this model when request latency keeps rising even though workers are still processing jobs.

## Example
If 1,200 jobs arrive each second but workers can finish only 1,000, the backlog grows by roughly 200 jobs each second until conditions change. Bound the queue, watch the age of the oldest job, and decide what producers should do when the queue fills.

## Limits
Slowing a producer is only useful if it can actually slow down. If it cannot, choose explicitly which work to reject, defer, or degrade.
