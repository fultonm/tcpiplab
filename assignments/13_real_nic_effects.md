# Assignment 13: Real NIC Effects (Offloads, RSS, Interrupts)

Read:
- Before: none required from the book
- After: revisit Chapters 4-7 and 8-12

Goal:
- Understand why host and NIC features can distort or reshape what packet captures appear to show.

Exercises:
1. Observe the same workload from different vantage points and compare packetization appearance.
2. Identify signs of segmentation or receive offload in traces and host metrics.
3. Relate queueing and CPU distribution behavior to RSS and interrupt policy.
4. Explain which observations are transport reality versus instrumentation artifact.

Deliverables:
- Submit one report named `submission_13.md`.
- Include a "reality vs artifact" table with at least 5 observations and classification rationale.
- Include one multi-vantage comparison section (at least 2 capture points or perspectives) highlighting differences.
- Include one measurement-controls section listing at least 3 steps you used to reduce misinterpretation.
- Include one reinterpretation section revisiting a prior assignment conclusion in light of NIC effects.
- Include one chapter alignment section with 2 concept-to-evidence links from the post-lab chapter revisit.

Reflection:
- Which prior conclusion would you now qualify after seeing NIC effects?
