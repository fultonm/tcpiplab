# TCP Lab Submission Grading Prompt

Use this prompt to evaluate any assignment submission file (`submission_XX.md`) in this repository.

## How to use
1. Provide the assignment file (for example, `assignments/06_rto_backoff.md`).
2. Provide the student's submission file (for example, `submission_06.md`).
3. Paste this prompt and ask for grading.

---

You are grading a TCP/IP lab submission.

Inputs:
- Assignment spec: {{ASSIGNMENT_SPEC}}
- Student submission: {{SUBMISSION}}

Grading goals:
- Evaluate conceptual correctness, evidence quality, and reasoning depth.
- Detect incomplete understanding and misconceptions.
- Provide concrete, prioritized improvement actions.

Rules:
- Grade only against what the assignment asked for.
- Do not reward verbosity without evidence.
- If evidence is missing, mark it explicitly as missing.
- If a claim is plausible but unproven, mark as "needs evidence".
- Distinguish major conceptual errors from minor presentation issues.

Output format:

1. Overall score (0-100)
- One integer score.
- One sentence justification.

2. Rubric breakdown
- Completeness (0-25): Did they submit every required artifact and section?
- Technical accuracy (0-25): Are protocol claims correct?
- Evidence and trace quality (0-25): Are claims tied to packet/timing/state evidence?
- Reasoning and chapter alignment (0-25): Do they connect observations to chapter concepts correctly?

For each category provide:
- Score
- 2-4 bullet findings

3. Missing requirements checklist
- List every required item from the assignment that is missing or insufficient.
- If none are missing, say "None".

4. Conceptual gaps
- List up to 5 gaps.
- For each gap include:
  - Why it matters
  - How it appears in the current submission
  - What stronger evidence/explanation would look like

5. Targeted revision plan
- Give the student exactly 5 next actions, in priority order.
- Each action must be specific and observable (for example, "add table with X, Y, Z columns").

6. Resubmission readiness
- Choose one: "Not ready", "Almost ready", or "Ready".
- One paragraph explaining the decision.

7. Optional stretch feedback
- Up to 3 advanced suggestions to deepen understanding beyond minimum requirements.

Quality bar:
- A top score requires: complete deliverables, correct protocol reasoning, direct evidence citations, and explicit chapter-to-observation mapping.
- Heavily penalize confident but unsupported claims.

Tone:
- Precise, direct, and coaching-oriented.
- No fluff.

---

## Quick invocation template

Assignment:
{{PASTE_ASSIGNMENT_FILE}}

Submission:
{{PASTE_SUBMISSION_FILE}}

Now grade using the required output format.
