# CSS_STANDARDS.md
## Binding CSS and Styling Standards

These standards apply to all CSS used in this repository, including:
- Marketing pages
- User-facing forms
- Disclosure previews
- PDF-rendered documents

The goals are:
- Predictable rendering
- PDF safety
- Auditability
- Generator-agnostic extensibility

---

## 1. Core Principles

- CSS must be boring, explicit, and deterministic
- Styling must not affect product semantics
- PDF output correctness is higher priority than visual flair
- CSS must be readable by non-front-end engineers
- CSS naming must not assume a single disclosure type

If a style choice risks inconsistent rendering, it is forbidden.

---

## 2. Naming Conventions

### 2.1 Global Prefix

- All class names must be prefixed with `pd-`
- The prefix represents the **Provenance Disclosure** product family
- No generator-specific assumptions at the global level

Example:
- `pd-form-section`
- `pd-disclosure-header`
- `pd-signature-block`

### 2.2 Generator-Specific Extensions (Optional)

If generator-specific styling is required, it must be **additive**, not replacing the global prefix.

Example:
- `pd-aicpod-header`
- `pd-aicpod-disclaimer`

Never use a generator-specific prefix alone.

---

## 3. File Structure

- Use a single primary stylesheet where possible
- If split, files must be clearly scoped and documented
- No inline `<style>` blocks in templates
- No inline `style=""` attributes

All CSS must be committed and version-controlled.

---

## 4. Allowed CSS Features

Only use widely supported, stable CSS features.

Allowed:
- Basic layout (block, inline, flex)
- Explicit margins and padding
- Font sizing with fixed units
- Explicit page breaks for PDF output

Avoid:
- Experimental selectors
- Advanced layout tricks
- Browser-specific hacks

---

## 5. Forbidden CSS Practices

- No `!important`
- No JavaScript-generated CSS
- No dynamic class injection
- No media queries for PDF output
- No animations or transitions
- No external CSS frameworks

---

## 6. PDF-Specific Rules

PDF rendering is authoritative for disclosures.

- All disclosure styling must render correctly in WeasyPrint
- Use explicit page margins
- Define page breaks intentionally
- Avoid unsupported CSS properties
- Test layout with realistic content lengths

If a style renders differently between HTML preview and PDF, the PDF wins.

---

## 7. Typography

- Use system fonts only
- No external font loading
- Explicitly define font families
- Avoid decorative typography

Typography must remain legible when printed in black-and-white.

---

## 8. Color Usage

- Color must not convey semantic meaning
- All information must remain understandable without color
- Avoid low-contrast combinations
- Avoid branding-heavy color usage in disclosures

Disclosures must remain valid when printed or photocopied.

---

## 9. Comments and Organization

- CSS files must be sectioned with comments
- Each major block must explain its purpose
- Avoid commented-out rules

Example:
```css
/* Disclosure header layout */

