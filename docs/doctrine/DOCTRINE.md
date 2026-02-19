---

# DOCTRINE.md

**Product Doctrine and Execution Constraints**
**Status:** Authoritative
**Scope:** Internal (not user-facing)

---

## 1. Purpose of This File

This document captures **decisions already made** about the Provenance Disclosure product.
Its purpose is to:

* Preserve institutional memory
* Prevent re-litigation of settled questions
* Provide Codex and developers with a stable execution reference
* Distinguish *product intent* from *implementation detail*

This file is **not** a roadmap, marketing document, or schema definition.

---

## 2. Product Identity and Non-Goals

### What This Product Is

* A **disclosure generator**
* Produces a **human-readable, signable document**
* Documents **intent and process**, not truth or compliance
* Based entirely on **user-supplied declarations**
* Output is suitable for attachment to submissions, publications, contracts, or disputes

### What This Product Is Not

* Not a verifier
* Not a certifier
* Not a compliance authority
* Not a detector
* Not an AI classifier
* Not legal advice
* Not DocuSign
* Not a workflow engine
* Not multi-party signing

These are **explicit non-goals** and must not be reintroduced implicitly.

---

## 3. Disclosure Philosophy

* Users **select language**, not abstract categories
* Boilerplate is preferred where meaning can be standardized
* Narrative text is reserved for:

  * nuance
  * context
  * limitations
* The UI must feel like **authoring a document**, not filling a schema
* The document must read as **intentional and conservative**, never promotional

If a choice can be standardized **without legal risk**, it should be selectable.

---

## 4. Declared vs Contextual Content (Internal Only)

Internally, the system distinguishes between:

* **Declared content**
  Content that is explicitly attested to and anchors responsibility.

* **Contextual (disclosed) content**
  Narrative explanations that inform interpretation but are not sworn facts.

This distinction:

* Exists for schema, hashing, and liability posture
* **Must never be exposed in the UI or final document**
* Must not appear as labels, headings, or explanations in user-facing views

The final document must read as a single, coherent disclosure.

---

## 5. Attestation Rules (Hard Constraints)

* Exactly **one signatory** per disclosure
* No joint, multiple, ordered, or partial signatures
* Users **select an attestation sentence**
* Attestation text is **not free-editable**
* Internal enums or types must never be exposed

Users sign **words**, not categories.

---

## 6. Form Control Doctrine

### Control Selection Rules

* **Dropdowns / radios**

  * Mutually exclusive standardized choices
  * Legal language must be exact
* **Checkboxes**

  * Multiple applicable facts
  * Affirmations of involvement
* **Textareas**

  * Nuance, explanation, limitations
  * Never used to stand in for structured data

### Explicit Prohibitions

* No JSON in user-facing inputs
* No schema terminology in the UI
* No “illustrative enum” controls
* No free-text replacement for structured identity fields

The system encodes meaning.
The user authors intent.

---

## 7. Boilerplate Strategy

* Large blocks of boilerplate are **intentional**
* Boilerplate must be:

  * selectable
  * visible before selection
  * editable after insertion (unless explicitly locked)
* Boilerplate exists for:

  * disclosures
  * limitations
  * some attestation contexts

This mirrors how professional legal and tax software operates.

---

## 8. Example and Documentation Hierarchy

Authoritative source order:

1. **SCHEMA.md**
   Structural truth. Never user-facing.

2. **disclosure.example.json**
   Complete specimen output.
   Used for preview fallback and example output.

3. **docs/examples/*.md**
   Human-readable authoring guidance and example language.

Schema **never leaks** into UI.
Examples **never redefine structure**.

---

## 9. Editorial Authority and Tone

* Language may evolve without schema changes
* Tone must be:

  * neutral
  * conservative
  * non-assertive
* No marketing language inside the document
* No promises, guarantees, or claims of compliance
* Every sentence should withstand hostile reading

If wording feels clever, it is wrong.

---

## 10. HTML, CSS, and Layout Doctrine

### HTML

* Semantic, minimal markup
* Document-first structure
* No div soup
* No presentational HTML

### CSS

* Single global stylesheet
* No inline CSS
* Class names should be descriptive, not clever
* No unnecessary prefixes, but consistency required
* Layout should resemble a **printable document**, not an app
* Responsiveness is secondary to document integrity

Current CSS direction is acceptable; do not regress.

---

## 11. JavaScript Policy

* JavaScript is **allowed**
* JavaScript is **not required**
* Use JS only to:

  * improve usability
  * auto-populate boilerplate
  * synchronize previews
* No JS frameworks
* No heavy client logic
* No state duplication

The product must remain usable without JavaScript.

---

## 12. PHP Doctrine

* PHP is the application layer
* Follow PSR-4
* Single public entry point
* Clear separation between:

  * routing
  * controllers
  * rendering
* No business logic in templates
* No schema logic in views

The codebase should be acquirer-readable.

---

## 13. Comments and Documentation

* Comments explain **why**, not what
* No redundant comments
* No apologetic comments
* No TODO sprawl
* Instructional docs belong in `/docs`, not inline

---

## 14. Prohibited Style and Tone

* No emojis
* No jokes
* No casual language in documents
* No “friendly” legal phrasing
* No developer meta language exposed to users

If something feels informal, remove it.

---

## 15. Change Discipline

* This doctrine should change **rarely**
* Changes must be deliberate and explicit
* If a future decision contradicts this file, update this file first

Silence does not imply permission.

---

**End of DOCTRINE.md**

---
