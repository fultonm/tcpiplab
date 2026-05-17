# Assignment 12: Path MTU Discovery

Read first:
- Chapter 17

Goal:
- Analyze how endpoint behavior changes when path MTU signals are present, missing, or blocked.

Exercises:
1. Form a hypothesis for expected behavior with successful PMTUD versus black-hole conditions.
2. Observe segment sizing and retransmission patterns under each condition.
3. Explain symptoms of ICMP filtering in terms of TCP-level effects.
4. Propose mitigations and their tradeoffs for real deployments.

Deliverables:
- Submit one report named `submission_12.md`.
- Include a two-scenario comparison section: PMTUD functioning vs PMTUD impaired.
- Include packet evidence references for segment size evolution and retransmission symptoms in both scenarios.
- Include one diagnosis section that distinguishes MTU issues from generic congestion.
- Include one mitigation memo with at least 2 options and explicit tradeoffs.
- Include one chapter alignment section with 2 concept-to-evidence links.

Reflection:
- Which observation most clearly distinguished MTU problems from congestion problems?
