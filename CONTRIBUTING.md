# Contributing to wp-content-schema

Thank you for your interest. This project is in early stage — contributions
that validate, extend, or stress-test the protocol are the most valuable right now.

---

## What's most useful today

### 1. New schemas for common layouts

The protocol is only as useful as the schemas available. High-priority layouts:

- `blog-homepage` — featured post, recent posts grid, newsletter signup
- `about-page` — hero, team, values, history, CTA
- `pricing-page` — header, plan comparison table, FAQ, CTA
- `woocommerce-product` — product hero, features, reviews, add-to-cart
- `portfolio-item` — project overview, challenge, solution, results, CTA

To contribute a schema:

1. Fork the repository
2. Create `schema/<layout-slug>.md` following the format in `docs/FORMAT.md`
3. Add a real-world example in `examples/<your-site>-<page>.md`
4. Open a pull request with a brief description of the layout

### 2. Real-world examples

Filled instances showing the protocol working on real sites are more convincing
than any documentation. Sanitize personal data before committing.

File location: `examples/<descriptive-name>.md`

### 3. Corrections and clarifications to FORMAT.md

If you find ambiguity, edge cases, or errors in the format specification,
open an issue or submit a PR directly.

### 4. Environment-specific instructions

If you've used the protocol with a tool not covered in `docs/PORTABILITY.md`
(n8n, LangChain, a custom agent, a specific IDE), document it.

---

## Format rules for schemas

- Use `content-schema/v1` in the frontmatter `schema` field
- Every slot must have `type`, `required`, and at least one constraint
- Include a `role` string for every section — it's what teaches the AI assistant
  what the section is for
- Notes in the body (blockquotes `>`) should explain *why* a constraint exists,
  not just *what* it is

---

## Opening issues

Use issues for:
- Bugs in the format specification (ambiguous rules, contradictions)
- Requests for new slot types or constraint types
- Questions about using the protocol in a specific environment

Not suitable for issues:
- "Generate a schema for my site" — that's a use case, not a bug
- General WordPress questions

---

## Code of conduct

Be direct and specific. This is a technical project — precision matters more than politeness.
That said, be respectful of people's time when reviewing contributions.
