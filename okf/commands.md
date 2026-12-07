---
type: Playbook
description: Commands to preview the page locally.
tags: [commands, preview]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

## Preview locally

```bash
python -m http.server 8000
```

Healthy output: `Serving HTTP on :: port 8000 (http://[::]:8000/) ...`.
Then `curl -s -o /dev/null -w "%{http_code}" http://localhost:8000/clear-paper.css` prints `200`
(verified 2026-12-07 with Python 3.11.9).

## Lint

MegaLinter uses `.mega-linter.yml`. How it is run (CI or local) is not defined in this repo [GUESS: run by a workspace or org workflow].
