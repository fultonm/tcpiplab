# Assignment 03: Slow Start

Read first:
- Chapter 4
- Chapter 5

Goal:
- Demonstrate and explain exponential growth behavior at connection startup.

Exercises:
1. Predict how bytes-in-flight should evolve over the first several RTTs.
2. Collect a transfer where startup dominates and derive inferred congestion window growth from timing and flight size.
3. Mark the point where growth behavior changes and propose the trigger.
4. Compare two runs with different path conditions and explain the differences in startup trajectory.

Deliverables:
- Submit one report named `submission_03.md`.
- Include pre-run predictions of first 5 RTT windows (expected trend, not exact bytes).
- Include an RTT-bucketed growth chart with at least 6 buckets and labeled units.
- Include a derived-flight-size section showing how you inferred growth from packet timing/ACKs.
- Include a transition-point section identifying where startup behavior changes and why.
- Include one limitations section with at least 2 inference caveats.
- Include one chapter alignment section with 2 concept-to-observation links.

Reflection:
- What single observation made slow start feel concrete instead of abstract?
