# chirag127.github.io

[![Pages](https://img.shields.io/badge/GitHub%20Pages-live-brightgreen?style=flat-square&logo=github)](https://chirag127.github.io)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

Project index for Chirag Singhal, served by GitHub Pages at
[chirag127.github.io](https://chirag127.github.io). One static page lists the public
GitHub projects, grouped by type.

## Where things live

| Site | Purpose |
| --- | --- |
| [chirag127.github.io](https://chirag127.github.io) | This page: project index and CNAME target |
| [chirag127.com](https://chirag127.com) | Portfolio (being rebuilt, not live yet) |
| [me.oriz.in](https://me.oriz.in) | Media hub and personal dashboard |
| [oriz.in](https://oriz.in) | Free tools and sites |

## Vanity subdomains

| Subdomain | Registrar |
| --- | --- |
| `chirag127.is-a.dev` | is-a.dev |
| `chirag127.thedev.id` | thedev.id |
| `chirag127.is-a-good.dev` | is-a-good.dev |
| `chirag127.is-cool.dev` | open-domains |

Each one is a DNS CNAME to `chirag127.github.io`. The repo has no `CNAME` file and Pages has
no custom domain, so `chirag127.github.io/<repo>/` project pages keep working.

## Structure

```text
index.html        the whole page (Basecoat CSS from jsDelivr, small layout <style>)
AGENTS.md         agent rules
okf/              knowledge notes (start at okf/index.md)
LICENSE           MIT
.mega-linter.yml  MegaLinter config
```

## Run and check

```bash
python -m http.server 8000          # preview at http://localhost:8000
npx --yes html-validate@9 index.html  # lint, no output means clean
```

No build step, no dependencies and no test suite.

## License

MIT. Conventional commits are the changelog.
