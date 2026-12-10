---
type: Reference
description: Decisions for the project index page.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-10}
---

# Decisions

- No build step and no dependencies. Plain HTML plus Basecoat CSS from a pinned CDN URL.
- 2026-12-10: Clear Paper retired (workspace UI rule). `clear-paper.css` deleted; the page uses
  the Basecoat default look.
- No `CNAME` file and no Pages custom domain (Pages API `cname: null`, checked 2026-12-10).
  Vanity hosts (is-a.dev, thedev.id, is-a-good.dev, is-cool.dev) CNAME here. A custom domain
  would move every `chirag127.github.io/<repo>/` project page, so it needs owner approval.
- 2026-12-10: Canonical roles. This page is the project index and its own canonical URL.
  `chirag127.com` is the portfolio (rebuild pending, DNS not live). `me.oriz.in` is the media hub.
- The list shows only public repos that exist, and only live links that answer. On 2026-12-10
  77 deleted or private repos and 32 dead live links (NXDOMAIN or 404) were removed.
