# Assignment 08: Delayed ACK and Nagle Interaction

Read first:
- Chapter 10
- Chapter 14

Goal:
- Explain latency pathologies when tiny writes meet delayed acknowledgment policy.

Exercises:
1. Design a small-write request/response pattern likely to expose delayed ACK timing.
2. Observe inter-packet gaps and correlate them to sender and receiver decision points.
3. Compare behavior with altered application write strategy and explain what improved.
4. Explain when Nagle helps efficiency and when it hurts responsiveness.

Deliverables:
- Submit one report named `submission_08.md`.
- Include one timing-focused artifact with at least 6 labeled packet timing gaps.
- Include one causality chain section that links application writes, ACK policy, and observed stalls.
- Include one comparison scenario with changed write strategy and quantified latency difference.
- Include one design-guidance section with at least 3 application-level recommendations.
- Include one chapter alignment section with 2 concept-to-evidence links.

Reflection:
- Which assumption about "small packets are always bad" did you revise?
