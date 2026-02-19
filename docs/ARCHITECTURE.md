
Generators are isolated from one another.
Shared services are strictly mechanical (PDF generation, hashing, timestamps).

This allows additional disclosure types to be added without altering existing ones.

---

## 6. Schema as the Product

The disclosure schema is the most valuable asset in the repository.

- Schemas define allowed inputs and meanings
- Schemas are versioned explicitly
- Schema changes are intentional and reviewable
- Backward compatibility is preserved where possible

Schemas do not encode:
- Legal guarantees
- Risk scoring
- Certainty claims

They encode **user assertions and limitations only**.

---

## 7. Data Model and Persistence

The system uses **minimal data retention** by default.

Persisted data is limited to what is required to prove document generation, such as:
- Document identifier
- Schema version
- Timestamp
- Cryptographic hash
- Payment reference
- Disclosure type

User content is not retained unless explicitly enabled.

The database is treated as **replaceable infrastructure**, not a core dependency.

---

## 8. Stateless Operation

The application is designed to be stateless:

- No session state is required
- No background jobs are required for correctness
- No long-lived user context is assumed

This simplifies:
- Deployment
- Scaling
- Migration
- Acquisition handover

---

## 9. Rendering and PDF Generation

Disclosures are rendered using:
- Server-side HTML templates
- Local PDF generation (no external PDF services)

The PDF output is the authoritative artifact.

CSS and templates are constrained to ensure:
- Print safety
- Consistent rendering
- Long-term reproducibility

---

## 10. Payments and Access

Payments are handled via a third-party payment processor.

The system itself:
- Does not store payment credentials
- Does not implement billing logic
- Uses payment confirmation only to unlock artifact delivery

Pricing tiers affect **framing and metadata exposure**, not schema structure.

---

## 11. Security and Risk Posture

The system minimizes risk by design:

- No execution of untrusted code
- No reuse of user content
- No model inference or analysis
- No automated decision-making

Security risk is primarily limited to:
- Input validation
- PDF rendering correctness
- Standard web application concerns

---

## 12. Extensibility Boundaries

The architecture allows:
- Additional disclosure generators
- New schema versions
- Additional output formats (e.g. JSON)

The architecture does **not** allow:
- Feature creep into verification or certification
- Silent expansion of data retention
- Cross-generator coupling

Extensibility is permitted only within disclosure generation.

---

## 13. Acquisition Considerations

This system is designed to be easy to acquire:

- Single repository
- Clear IP boundaries
- No hidden dependencies
- No proprietary infrastructure assumptions
- No long-term user data entanglement

A buyer acquires:
- The schema(s)
- The generator logic
- The rendering and delivery pipeline
- The repository and database schema

Secrets and credentials are rotated at transfer, as expected.

---

## 14. Summary

This is a narrowly scoped, schema-driven disclosure generator.

Its value lies in:
- Standardization
- Clarity
- Predictability
- Low operational overhead

The architecture intentionally avoids complexity that would increase legal,
operational, or acquisition risk.

---

End of architecture overview.

