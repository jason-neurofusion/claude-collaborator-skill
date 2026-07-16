# Evidence packet patterns

Use one packet per independent question. Prefer excerpts and diffs over whole repositories.

## Review

```text
TASK
What the artifact is supposed to accomplish.

CONSTRAINTS
Required behavior, rubric, compatibility, and explicit non-goals.

ARTIFACT
The answer, diff, query, design, or relevant excerpt.

KNOWN CHECKS
Tests or evidence already collected, including failures.

REVIEW QUESTION
Find material correctness, security, completeness, or reasoning defects.
```

## Consultation

```text
DECISION
The single decision or diagnosis in question.

EVIDENCE
Observed facts with provenance; label assumptions separately.

OPTIONS
Concrete alternatives and constraints.

QUESTION
Choose or challenge an option and name the cheapest discriminating test.
```

## Plan

```text
GOAL
Desired outcome and acceptance criteria.

CURRENT STATE
Relevant architecture, interfaces, and constraints.

BOUNDARY
Files or systems in scope and prohibited changes.

QUESTION
Propose a sequence, risks, and verification plan. Do not claim execution.
```

## Redaction check

Before sending, remove secrets, tokens, credentials, private keys, customer data, unrelated logs, environment dumps, and content not needed to answer the question. If safe redaction would remove decisive evidence, skip Claude or ask the user before sharing.
