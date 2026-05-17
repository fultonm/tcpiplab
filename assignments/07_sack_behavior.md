# Assignment 07: SACK Behavior

Read first:
- Chapter 11
- Chapter 12

Goal:
- Interpret SACK blocks as receiver feedback about non-contiguous data reception.

Exercises:
1. Produce reordering or selective loss that yields non-contiguous receive state.
2. Identify SACK block evolution over time and map it to missing ranges.
3. Explain how sender recovery with SACK differs from cumulative-ACK-only recovery.
4. Evaluate one case where SACK reduces unnecessary retransmissions.

Deliverables:
- Submit one report named `submission_07.md`.
- Include a sequence-space diagram with at least 2 holes and corresponding SACK block updates over time.
- Include one SACK recovery timeline with at least 6 ordered steps and packet evidence references.
- Include one comparison table: SACK-enabled vs cumulative-ACK-only expected behavior.
- Include one efficiency section estimating avoided retransmissions or reduced recovery rounds.
- Include one chapter alignment section with 2 concept-to-evidence links.

Reflection:
- Which detail about SACK encoding was easiest to misread?
