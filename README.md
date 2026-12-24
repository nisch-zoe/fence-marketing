# Fence Marketing Materials

This repository contains the marketing artifacts for the Fence project, organized for focused iteration and independent version control.

## Hosted Documentation

Docs are configured with [Just the Docs](https://just-the-docs.com/) for GitHub Pages (no build step) at:
`https://nisch-zoe.github.io/fence-marketing/`

## Folder structure

- `strategy/` — Campaign plans and onboarding strategy.
- `copywriting/` — Core messaging and long-form copy assets (brand narrative, copy bank, landing page spec).
- `research/` — Competitive analysis.
- `drafts/` — Working drafts, hooks, and social media templates.
- `archive/` — Superseded documents kept for historical reference (e.g., early naming research).

## Adding a new document

Add a `.md` file inside any folder with YAML front matter at the top:

```yaml
---
title: Your Page Title
parent: Strategy # or Copywriting, Research, Drafts
---
```

The page will automatically appear in the collapsible sidebar and on its parent section's index page. (`layout: default` is applied automatically via `_config.yml`.)
