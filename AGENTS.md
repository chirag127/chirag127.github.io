# chirag127.github.io

GitHub Pages user site, served from `main` (root). One static `index.html`, no build step.

- Look: Basecoat 1.4.5 default (Vega) from jsDelivr, with SRI hashes, plus Basecoat Typeset.
  Light and dark follow the system setting. Keep the inline `<style>` to layout only.
  Clear Paper is retired; do not bring it back.
- Keep one H1, the skip link, landmarks and `sr-only` labels on repeated "Source" links.
- No `CNAME` file and no Pages custom domain. The vanity hosts `chirag127.is-a.dev`,
  `chirag127.thedev.id`, `chirag127.is-a-good.dev` and `chirag127.is-cool.dev` CNAME to
  `chirag127.github.io`. Adding a custom domain would move every project Pages path
  (`chirag127.github.io/<repo>/`), so it needs the owner's approval.
- Canonical URL is this page. `chirag127.com` is the portfolio (not live yet);
  `me.oriz.in` is the media hub. This page is the project index and CNAME target.
- List only public, existing repos and live links that return 200.
- OKF: read `okf/index.md` first. Update or delete notes in place; never deprecate,
  never create `log.md`. Notes follow OKF v0.3.

## Commands

| Job | Command | Healthy output |
| --- | --- | --- |
| Build | none (static file) | n/a |
| Preview | `python -m http.server 8000` | `Serving HTTP on :: port 8000` |
| Lint | `npx --yes html-validate@9 index.html` | no output, exit 0 |
| Test | none | n/a |
