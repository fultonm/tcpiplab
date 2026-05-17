# Assignment 16: Application Interaction with TCP

Read first:
- Chapter 21

Goal:
- Connect application I/O patterns and buffering decisions to transport-level behavior.

Exercises:
1. Compare at least two producer/consumer patterns (for example, bursty writer vs paced writer).
2. Analyze how read/write granularity affects packetization, ACK behavior, and latency.
3. Observe effects of slow reader or blocked writer on socket queues and throughput.
4. Recommend application design changes that improve transport outcomes without changing network conditions.

Deliverables:
- Submit one report named `submission_16.md`.
- Include a behavior matrix comparing at least 2 application I/O patterns with measured transport outcomes.
- Include one backpressure analysis section with evidence from queueing, pacing, or latency effects.
- Include one causality section mapping user-space actions to packet-level consequences.
- Include one design-guidance section with at least 3 concrete recommendations and expected impact.
- Include one chapter alignment section with 2 concept-to-evidence links.

Reflection:
- Which application-level change produced the largest TCP-level improvement?
