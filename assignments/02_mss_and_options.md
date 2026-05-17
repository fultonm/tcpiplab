# Assignment 02: MSS Negotiation and Options

Read first:
- Chapter 3
- Chapter 13

Goal:
- Reason about option negotiation and its downstream effect on segmentation and acknowledgment behavior.

Exercises:
1. Form a hypothesis for how different path/interface assumptions change advertised MSS.
2. Collect multiple handshakes and compare option blocks by endpoint role.
3. Explain how each negotiated option affects sender or receiver logic during data transfer.
4. Correlate observed segment sizes with negotiated MSS and identify any mismatch causes.

Deliverables:
- Submit one report named `submission_02.md`.
- Include at least 3 handshake samples with a comparison table (rows: samples, columns: MSS, WSCALE, SACK-permitted, timestamps, option order).
- Include one negotiation-rules section explaining min/compatible value outcomes for each compared option.
- Include one segment-size validation section with at least 2 data packets tied to negotiated MSS.
- Include one anomaly section describing at least 1 mismatch or surprise and 2 plausible causes.
- Include one chapter alignment section with 2 direct concept-to-evidence mappings.

Reflection:
- Which option provides the biggest practical gain in your environment and why?
