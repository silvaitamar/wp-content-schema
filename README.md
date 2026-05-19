# wp-content-schema

**A content modeling protocol for WordPress block themes.**  
Extract layout-aware content schemas from Gutenberg pages, generate copy with any AI assistant, apply it back — preserving block structure.

> Built while developing the [GutenLab](https://github.com/silvaitamar) workflow for automated block theme implementation. Starts as a manual tool. Evolves toward an autonomous agent.

---

## The problem

You have a custom WordPress block theme — a landing page, an institutional site, a product page. The layout is done. Now you need content that fits it.

Existing AI tools for WordPress fall into two categories:

- **AI content writers** (GetGenie, AI Engine, Jetpack AI) — generate free-form text inside the editor. They don't know the text they're writing is a hero headline with a 22-character limit, or a bento grid that requires exactly 4 cards.
- **AI website builders** (Starter Templates, Elementor AI) — generate layout + content together, once, at site creation. You can't take a custom layout and populate it. Not iterable, not portable, vendor lock-in.

Neither understands **layout constraints**. Neither works with your custom layout. Neither is portable across AI assistants.

## The solution

A two-file protocol per layout:

| File | What it is | Who reads it |
|------|-----------|-------------|
| `schema/<layout>.md` | Template with `{{slots}}` + constraints in frontmatter | Any AI assistant |
| `instances/<site>-<page>.md` | Schema filled with the current page content | Human reviewer / AI assistant |

The **schema** defines what fits in each space. The **instance** is what's there now.

Any AI assistant that can read Markdown can use this protocol. No plugins required to generate content. No vendor lock-in.

---

## How it works

```
1. Export                    2. Generate                  3. Apply
─────────────────────        ─────────────────────────    ──────────────────────
Read page post_content  →    Pass instance.md + business  →  AI fills {{slots}}
Map text to slots            briefing to any LLM              respecting constraints
Write instance.md            Claude, GPT, Cursor, etc.       Apply back via WP-CLI
```

### Step 1 — Export a page as Content Schema

Using Studio Code (or any environment with WP-CLI access):

```
"Read docs/FORMAT.md and docs/SKILLS.md.
 Export the content of page ID 5 as a Content Schema."
```

Output: `instances/my-site-home.md` with all text slots filled.

### Step 2 — Generate new copy

Take `instances/my-site-home.md` to any AI assistant with your business briefing:

```
This is a Content Schema for a WordPress landing page.
The slots contain the current content.

My business: [describe your business]
Product: [what you're offering]  
Audience: [who your ideal customer is]
Tone: [formal / conversational / technical]
Key differentiators: [what makes your product unique]

Rewrite the content for my business. Respect the constraints
in the frontmatter (max_chars, count, style). Report any
violations before returning.
```

### Step 3 — Apply the result

Back in your coding environment:

```
"Apply the content from instances/my-site-home.md to page ID 5.
 Validate constraints and preserve block structure."
```

---

## Quick start

### Prerequisites

- WordPress site with WP-CLI access
- Any AI assistant (Claude, GPT-4, Cursor AI, Claude Code, Studio Code)

### Installation

```bash
# Clone into your project's .gutenlab directory (or anywhere you prefer)
git clone https://github.com/silvaitamar/wp-content-schema.git

# Or copy the files you need
cp docs/FORMAT.md docs/SKILLS.md your-project/
```

No WordPress plugin to install. No API keys. No configuration.

### Export your first schema

```bash
# Get your page content
wp post get 5 --field=post_content > /tmp/page-content.html

# Then pass it to your AI assistant along with FORMAT.md and SKILLS.md
# The assistant will generate instances/<your-site>-<page>.md
```

---

## File structure

```
wp-content-schema/
├── README.md                          ← you are here
├── LICENSE
├── docs/
│   ├── FORMAT.md                      ← content schema format specification
│   ├── SKILLS.md                      ← export and apply operations
│   ├── PORTABILITY.md                 ← how to use in any environment
│   └── MARKET-RESEARCH.md             ← landscape analysis (2026-05)
├── schema/
│   └── single-product-lead-capture.md ← reusable layout template (slots empty)
├── instances/
│   └── .gitkeep                       ← your filled instances go here (gitignored)
├── src/
│   └── (future: PHP helper, WP-CLI command, plugin scaffold)
└── examples/
    └── ia-wordpress/
        └── home.md                    ← real-world example instance
```

---

## Format overview

Each schema file has a YAML frontmatter defining slot constraints and a Markdown body with `{{slot}}` placeholders:

```markdown
---
schema: content-schema/v1
layout: single-product-lead-capture
sections:
  hero:
    role: "Above the fold. Single goal: email capture."
    slots:
      headline_l1: { type: text, max_chars: 22, style: uppercase-noun, required: true }
      headline_l2: { type: text, max_chars: 22, style: uppercase-noun, required: true }
      headline_l3: { type: text, max_chars: 30, html_em: 1,            required: true }
      description: { type: paragraph, max_chars: 200,                  required: true }
      cta_label:   { type: button_label, max_chars: 25, style: uppercase-imperative, required: true }
---

## hero
> Above the fold. Value proposition in under 5 seconds.

**headline** `{{headline_l1}}` / `{{headline_l2}}` / `{{headline_l3}}`
**description** `{{description}}`
**cta_label** `{{cta_label}}`
```

Full specification in [`docs/FORMAT.md`](docs/FORMAT.md).

---

## Available schemas

| Schema | Layout description | Sections |
|--------|--------------------|----------|
| [`single-product-lead-capture`](schema/single-product-lead-capture.md) | Single product landing page with email capture | Hero, Problem, Benefits (bento), Contents, Author, CTA |

**Want to contribute a schema for a different layout?** See [Contributing](#contributing).

---

## Environments

| Environment | How to use |
|-------------|-----------|
| **WP Studio Code** | Reference `docs/FORMAT.md` + `docs/SKILLS.md` in your request. WP-CLI is native. |
| **Cursor AI** | `@mention` both docs files. Provide WP path for WP-CLI commands. |
| **Claude Code** | Read both docs files at the start of each session. |
| **Claude.ai / ChatGPT** | Paste `FORMAT.md` content + WP-CLI output manually. Apply result via terminal. |

---

## Roadmap

- [x] **v0.1 — Manual protocol** *(current)* — export and apply via AI assistant instructions
- [ ] **v0.2 — WP-CLI command** — `wp content-schema export <page_id>` and `wp content-schema apply <file>`
- [ ] **v0.3 — Schema inference** — generate schema from any existing page automatically
- [ ] **v1.0 — WordPress plugin** — GUI in wp-admin, schema editor, one-click apply with diff preview

---

## Contributing

Contributions welcome. The most useful contributions right now:

- **New schemas** for common layouts (blog homepage, about page, pricing page, WooCommerce product)
- **Examples** — real-world filled instances showing how the protocol works in practice
- **Translations** — the format is language-agnostic; examples in other languages help

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for guidelines.

---

## License

GPL v2 or later — same license as WordPress core.  
See [`LICENSE`](LICENSE) for the full text.

---

## Author

**Itamar Silva** — Full-stack developer specialized in WordPress, FSE, and block theme architecture.  
Built as part of the [GutenLab](https://github.com/silvaitamar) project.

[GitHub](https://github.com/silvaitamar) · [WordPress.org](https://profiles.wordpress.org/silvaitamar)
