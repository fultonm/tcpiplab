# Assignment 14: ECN

Read first:
- Chapter 19

Goal:
- Show how congestion can be signaled without dropping packets and how senders react.

Exercises:
1. Identify setup conditions required for ECN-capable negotiation.
2. Observe a flow with congestion marking and track sender rate/cwnd response.
3. Compare marked-congestion behavior to drop-based congestion behavior.
4. Evaluate whether ECN changed latency, loss, or throughput profile in your test.

Deliverables:
- Submit one report named `submission_14.md`.
- Include one negotiation artifact showing ECN capability setup during connection establishment.
- Include one marking-feedback timeline with CE, ECE, and CWR events in order.
- Include one comparison table: ECN-marked congestion vs drop-signaled congestion (loss, latency, throughput, recovery behavior).
- Include one caveats section naming at least 2 deployment limitations.
- Include one chapter alignment section with 2 concept-to-evidence links.

Reflection:
- In your environment, did ECN feel meaningfully different from loss-based control?
