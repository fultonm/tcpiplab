# Assignment 05: Fast Retransmit and Fast Recovery

Read first:
- Chapter 7

Goal:
- Explain duplicate ACK driven loss recovery without timeout.

Exercises:
1. Create loss that preserves enough subsequent traffic to generate duplicate ACKs.
2. Identify the exact sequence: missing segment, duplicate ACK train, retransmission, post-recovery behavior.
3. Compare one fast-retransmit recovery against one timeout recovery and explain why the path diverged.
4. Describe what this mechanism optimizes for and what assumptions it relies on.

Deliverables:
- Submit one report named `submission_05.md`.
- Include one ordered event timeline with at least 8 steps: loss point, dupACK train, retransmission, recovery progression.
- Include packet evidence references for each step (packet/frame IDs or timestamps).
- Include one comparison table: fast recovery case vs timeout case (trigger, latency impact, retransmission count, throughput effect).
- Include one assumptions-and-limitations section with at least 2 conditions where fast retransmit may not trigger.
- Include one chapter alignment section with 2 concept-to-evidence links.

Reflection:
- Which packet pattern is your strongest indicator of fast recovery being active?
