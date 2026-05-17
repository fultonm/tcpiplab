# Assignment 10: Window Scaling and Large Transfers

Read first:
- Chapter 13
- Chapter 16

Goal:
- Show why scaled windows are necessary for high bandwidth-delay environments.

Exercises:
1. Estimate required in-flight data for your test path and compare to unscaled window limits.
2. Observe negotiated scaling factors and explain their effect on advertised receive window.
3. Compare throughput and in-flight behavior between constrained and unconstrained receive-window conditions.
4. Explain how bandwidth-delay product reasoning predicts your results.

Deliverables:
- Submit one report named `submission_10.md`.
- Include a BDP estimate with stated assumptions (bandwidth, RTT) and computed target in-flight bytes.
- Include one window-scaling decode table (raw window, scale factor, effective window) for at least 3 packets.
- Include one constrained-vs-unconstrained comparison with throughput and flight-size evidence.
- Include one interpretation section linking observed ceiling behavior to receive-window limits.
- Include one chapter alignment section with 2 concept-to-evidence links.

Reflection:
- What surprised you most when comparing theoretical BDP to measured throughput?
