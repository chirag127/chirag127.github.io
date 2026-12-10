---
type: Architecture
description: Layout of the static project index and how it is served.
tags: [architecture, github-pages, basecoat]
generated: {by: claude-code, at: 2026-12-10}
---

# Architecture

- `index.html` is the whole site: header, Links list, a list of project groups, and one
  section per group (Userscripts, Browser and editor extensions, MCP servers, Apps and tools,
  Websites, Data APIs, Agent plugins and skills, Other projects).
- Styles: Basecoat 1.4.5 default bundle (Vega) and Basecoat Typeset from jsDelivr, pinned
  with SRI `integrity` hashes. A small inline `<style>` sets only layout (width, skip link,
  `sr-only`, link rows).
- Dark mode: an inline script adds the `dark` class when the system prefers dark.
- Canonical link points to `https://chirag127.github.io/`.
- GitHub Pages serves `main` from the root (legacy build). No build step.
