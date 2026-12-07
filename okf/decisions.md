---
type: Reference
description: Decisions visible in the code and git history.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- No build step and no dependencies. The page is plain HTML and CSS.
- Clear Paper styling. `clear-paper.css` is a full copy of the shared file; refresh it by copying the whole file.
- Accessibility rules: one H1, skip link, landmarks, underlined links, 48px targets, no motion.
- The repo `CNAME` file was removed (commit `5ebfed1`) so Pages serves `chirag127.github.io`. AGENTS.md still mentions `CNAME`; the Pages API reported custom domain `gh.oriz.in` on 2026-12-07.
- Canonical URL is `https://chirag127.com/` (commit `75b6a3c`).
