# Assignment 11: Connection Teardown and TIME_WAIT

Read first:
- Chapter 18

Goal:
- Explain FIN/ACK teardown sequencing and why TIME_WAIT exists.

Exercises:
1. Capture normal active close and passive close patterns.
2. Track socket state transitions around teardown and identify which side enters TIME_WAIT.
3. Generate many short-lived connections and analyze resource pressure symptoms.
4. Explain the reliability and safety rationale for TIME_WAIT duration.

Deliverables:
- Submit one report named `submission_11.md`.
- Include one bidirectional teardown timeline with at least 6 ordered packets/events.
- Include one socket-state mapping section that names active closer and TIME_WAIT owner.
- Include one churn experiment summary with at least 2 resource indicators (for example, socket count trend, port reuse pressure, latency side-effects).
- Include one tradeoff section discussing reliability risk vs resource efficiency.
- Include one chapter alignment section with 2 concept-to-evidence links.

Reflection:
- Which teardown edge case changed your understanding of connection lifecycle?
