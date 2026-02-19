# CODING_STANDARDS.md
## Binding Coding Standards for This Repository

These standards apply to all code in this repository.
They are mandatory for automated agents and human contributors.

The goals are:
- Clarity
- Predictability
- Auditability
- Acquisition readiness

---

## 1. General Principles

- Prefer clarity over cleverness
- Optimize for future readers, not authors
- Avoid abstraction unless reuse is proven
- Fewer concepts are better than flexible concepts
- Explicit is always better than implicit

If a change increases cognitive load, it must justify itself.

---

## 2. Repository Discipline

- All production code must live under the `app/` directory
- Documentation lives in `/docs` or root-level markdown files
- Tests live under `/tests`
- No experimental or abandoned code may remain committed
- No commented-out code blocks

The repository must be legible to a third-party reviewer with no context.

---

## 3. Python Standards

### 3.1 Language Version
- Target a single, explicit Python version
- Do not rely on version-specific undefined behavior

### 3.2 Typing
- Type hints are required everywhere
- Public functions must be fully typed
- Avoid `Any` unless absolutely necessary
- Prefer explicit models over loose dictionaries

### 3.3 Imports
- No unused imports
- No wildcard imports
- Standard library imports first, then third-party, then local

---

## 4. Functions and Modules

- Functions must do one thing
- Functions should fit on one screen when possible
- Avoid deeply nested logic
- Prefer early returns over nested conditionals

Modules should:
- Have a single responsibility
- Avoid side effects at import time
- Be named after what they do, not how they do it

---

## 5. Comments and Documentation

### 5.1 Commenting Rules

Comments must explain **why**, not **what**.

Good:
- Explaining legal constraints
- Explaining non-obvious decisions
- Explaining tradeoffs

Bad:
- Restating code behavior
- Narrative commentary
- TODOs without references

### 5.2 Docstrings

- Required for public functions and modules
- Describe inputs, outputs, and failure modes
- No marketing language
- No legal claims

---

## 6. Error Handling

- Fail explicitly
- Never silently swallow exceptions
- Catch exceptions only when meaningful recovery is possible
- Log errors with context, not stack noise

User-facing errors must:
- Be non-technical
- Avoid blame
- Avoid implying fault or liability
- Avoid legal conclusions

---

## 7. Validation

- All user input must be validated
- Validation rules belong in schema models
- Do not duplicate validation logic across layers
- Reject invalid input early

Never “fix up” user input silently.

---

## 8. Tests

### 8.1 General Rules
- Tests assert observable behavior, not implementation
- No snapshot tests for PDFs
- Tests must be deterministic
- No reliance on external services

### 8.2 Coverage Expectations
- Core generation paths must be covered
- Error paths must be tested
- Schema validation must be tested

Tests should be boring and explicit.

---

## 9. Configuration

- Configuration must be explicit
- No magic environment detection
- Use `.env.example` to document required settings
- Never commit secrets

---

## 10. Security Discipline

- Treat all input as untrusted
- Avoid dynamic code execution
- Avoid eval-like behavior
- Avoid deserializing untrusted objects

Security fixes take priority over refactors.

---

## 11. Logging

- Logs must be structured
- Avoid logging user content
- Avoid logging sensitive fields
- Logs must be suitable for audit review

---

## 12. Change Hygiene

Every change should answer:
- What changed?
- Why was it necessary?
- Does it introduce risk?
- Does it expand scope?

If those answers are unclear, the change is incomplete.

---

End of coding standards.

