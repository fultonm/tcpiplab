# Assignment 15: Multi-Flow Fairness

Read first:
- Chapter 20

Goal:
- Evaluate fairness behavior when multiple flows contend for the same bottleneck.

Exercises:
1. Run at least two long-lived competing flows with controlled start offsets.
2. Track per-flow throughput over time and identify convergence behavior.
3. Repeat with unequal RTT or different application behavior and explain fairness shift.
4. Discuss what "fair" means in practice and where standard metrics fall short.

Deliverables:
- Submit one report named `submission_15.md`.
- Include per-flow throughput time series for at least 2 competing flows and one clear convergence interval.
- Include one scenario-variation section (for example RTT asymmetry or staggered start) and observed fairness impact.
- Include one fairness-metric section defining your metric(s) and assumptions.
- Include one interpretation section explaining any dominance or instability pattern.
- Include one chapter alignment section with 2 concept-to-evidence links.

Reflection:
- Which variable had the biggest fairness impact in your tests?
