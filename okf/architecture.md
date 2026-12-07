---
type: Architecture
description: Layout of the static links page and how it is served.
tags: [architecture, github-pages, clear-paper]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

- `index.html` is the whole site. It has a header, a Links section, a table of project groups, and one section per group.
- Groups: Userscripts, Browser and editor extensions, MCP servers, Apps and tools, Websites, Data APIs, Agent plugins and skills, Other projects.
- Styles come from `clear-paper.css` plus a small inline `<style>` block.
- Fonts load from Google Fonts (Atkinson Hyperlegible and its Mono variant).
- The canonical link points to `https://chirag127.com/`.
- GitHub Pages serves `main` from the root. There is no build step.
