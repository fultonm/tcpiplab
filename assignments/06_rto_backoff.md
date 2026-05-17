# Assignment 06: RTO and Backoff

Read first:
- Chapter 8
- Chapter 9

Goal:
- Validate timeout-based retransmission and exponential backoff behavior.

Exercises:
1. Build a case where ACK-driven recovery is not possible.
2. Record retransmission attempt intervals and test whether backoff follows powers-of-two trend.
3. Relate observed timeout decisions to RTT variation and estimator uncertainty.
4. Explain operational consequences of aggressive versus conservative timeout behavior.

Deliverables:
- Submit one report named `submission_06.md`.
- Include a retransmission interval table with at least 4 attempts and measured deltas.
- Include a backoff-evaluation section checking whether intervals follow near-doubling behavior.
- Include one RTT-estimator interpretation section linking variance/jitter to timeout uncertainty.
- Include one operational tradeoff section (false timeout risk vs recovery delay).
- Include one chapter alignment section with 2 concept-to-evidence links.

Reflection:
- What did this assignment change about your intuition for "network is slow" versus "packet is lost"?
