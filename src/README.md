# src/

Future home of programmatic implementations of the Content Schema protocol.

## Planned

### v0.2 — WP-CLI command package

A Composer package registering two WP-CLI commands:

```bash
# Export a page as Content Schema
wp content-schema export <page_id> [--layout=<layout>] [--output=<file>]

# Apply a filled instance back to a page
wp content-schema apply <file> [--page_id=<id>] [--dry-run] [--diff]
```

**`export` behavior:**
1. Read `post_content` of the given page
2. Detect or receive the layout slug
3. Load the corresponding schema from `schema/<layout>.md`
4. Map each text node in the block tree to its slot
5. Write the filled instance to `--output` (default: `instances/<site>-<slug>.md`)

**`apply` behavior:**
1. Parse the filled instance slot by slot
2. Load the current `post_content`
3. Validate each slot against frontmatter constraints — report violations
4. Substitute text in the block tree (both JSON attrs and rendered HTML)
5. Update the post via `wp post update`
6. Optionally show a `--diff` of what changed

### v1.0 — WordPress plugin

A lightweight plugin adding:
- WP-Admin screen: Schema Manager (list schemas, edit slots, view instances)
- Block sidebar integration: "Content Schema" panel showing the slot for the selected block
- One-click export / apply with diff preview before publishing
- REST API endpoint for headless use

---

## Contributing code

If you want to start on the WP-CLI package before the official implementation,
open an issue to coordinate. The interface above is the target API — implementation
details are open for discussion.

Requirements for any code contribution to `src/`:
- PHP 7.4+
- WordPress coding standards (WPCS)
- No external dependencies beyond WP core and WP-CLI framework
