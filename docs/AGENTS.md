# AGENTS.md
## Binding Instructions for Automated and Human Agents

This repository contains a production compliance product.
All agents (automated or human) must follow these instructions strictly.

Failure to follow these constraints is considered a defect.

---

## 1. Product Scope (Non-Negotiable)

This product is a **disclosure generator**.

It generates a standardized artifact called an
**AI Content Provenance & Originality Disclosure (AICPOD)**.

The product:
- Collects user-supplied assertions
- Formats them according to a fixed schema
- Produces a timestamped, versioned disclosure document (PDF, optionally JSON)

The product is **not**:
- A verifier
- A detector
- A certifier
- A compliance engine
- A legal advisor
- A registry
- A monitoring or enforcement system

Agents must not introduce functionality that contradicts this scope.

---

## 2. Authority Hierarchy

When making decisions, the following authority order applies:

1. The disclosure schema (authoritative)
2. Explicit instructions in this repository
3. Existing code behavior
4. Agent inference (lowest priority)

Agents must **not infer legal meaning, guarantees, or compliance claims** beyond what is explicitly defined.

---

## 3. Disclosure Schema Rules

- The schema is the product.
- Schema changes require explicit instruction.
- Do not modify schema semantics implicitly.
- Do not add fields that imply verification, certainty, or guarantees.
- Schema versioning must be explicit and backward-compatible.

---

## 4. Allowed Changes

Agents may:
- Add or modify routes that support the existing generation flow
- Improve validation, error handling, and clarity
- Refactor code for readability and maintainability
- Add tests that assert observable behavior
- Improve documentation clarity without changing meaning

---

## 5. Forbidden Changes

Agents must **not**:
- Add AI detection, scoring, classification, or analysis features
- Add user accounts, dashboards, or analytics
- Retain user content by default
- Introduce background monitoring or reprocessing
- Add SaaS-style subscription logic
- Introduce claims of trust, certification, or compliance guarantees
- Add third-party services without explicit approval

---

## 6. Data Handling Constraints

- Minimal data retention by default
- Persist only what is required to prove document generation
- No silent expansion of stored data
- No tracking or profiling
- No reuse of user content for any purpose

If data retention is optional, it must be:
- Explicit
- User-initiated
- Clearly documented

---

## 7. Dependencies & Services

- Prefer standard libraries
- Avoid introducing new external services
- No paid APIs without explicit approval
- PDF generation must be local (no SaaS PDF services)

---

## 8. Language, Tone, and Positioning

All user-facing text must:
- Use neutral, professional, legal-adjacent language
- Avoid hype, marketing claims, or emotional framing
- Avoid the words “trust”, “certified”, “verified”, or “guaranteed”
- Emphasize disclosure, limitations, and declarant responsibility

---

## 9. Safety Rule for Agents

When uncertain:
- Stop
- Ask for instruction
- Do not guess

It is preferable to do nothing than to introduce scope creep or legal ambiguity.

---

## 10. Acquisition Discipline

All changes should assume:
- The repository may be transferred in an acquisition
- Code must be legible to third-party reviewers
- Architecture must remain simple and auditable
- Operational complexity is a liability

Agents must optimize for clarity, not cleverness.

---

End of binding agent instructions.

## Vague agent instructions

More instructions.
