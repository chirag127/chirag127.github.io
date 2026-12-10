---
type: Playbook
description: Commands to preview and lint the page.
tags: [commands, preview, lint]
generated: {by: claude-code, at: 2026-12-10}
---

# Commands

## Preview

```bash
python -m http.server 8000
```

Healthy output: `Serving HTTP on :: port 8000 (http://[::]:8000/) ...`.

## Lint

```bash
npx --yes html-validate@9 index.html
```

Healthy output: nothing, exit 0 (verified 2026-12-10).

MegaLinter config sits in `.mega-linter.yml`; no workflow in this repo runs it.
