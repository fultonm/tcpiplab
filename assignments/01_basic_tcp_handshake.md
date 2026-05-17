# Assignment 01: Basic TCP Handshake

Read first:
- Chapter 1
- Chapter 2
- Chapter 3

Goal:
- Explain what each handshake segment establishes and why negotiated options matter for later behavior.

Exercises:
1. Predict the exact sequence of events for a fresh connection, including what state transitions should occur on both endpoints.
2. Capture at least one normal 3-way handshake and annotate each segment with flags, sequence/ack roles, and option meaning.
3. Compare at least two handshakes from different application patterns and identify what stayed invariant versus what changed.
4. Identify the first data segment after establishment and explain how the handshake constraints shape it.

Deliverables:
- Submit one report named `submission_01.md`.
- Include a hypothesis section with 3-5 explicit predictions before capture.
- Include one annotated handshake artifact (`.pcap`, screenshot, or packet table) with frame/packet numbers referenced in text.
- Include a bidirectional state timeline (client and server) with at least 6 ordered events.
- Include an options analysis table with columns: Option, Observed Value, Negotiation Rule, Observed Effect.
- Include one "chapter alignment" section citing 2 concepts from the reading and how your evidence supports or challenges each concept.
- Include one "uncertainty" section listing at least 2 possible interpretation errors.

Reflection:
- Which field in the TCP header felt most counterintuitive at first, and what observation fixed it?
