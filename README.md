# Thuban AI Code Verification

Scan your PRs and codebase for security vulnerabilities, AI hallucinations, dead code, and quality issues. Thuban catches what other scanners miss — phantom APIs, fabricated imports, and AI-generated code smells.

## Features

- **AI Hallucination Detection** — catches APIs that don't exist, phantom methods, fabricated imports
- **Security Analysis** — SQL injection, XSS, command injection, path traversal, hardcoded secrets
- **Taint Analysis** — tracks untrusted data from input to dangerous sink
- **Ghost Code Detection** — dead functions, unused exports, unreachable branches
- **Clone Detection** — copy-paste code clusters
- **Trust Scoring** — 0-100 trust score per file and project-wide

## Quick Start

```yaml
name: Thuban Code Health
on: [pull_request]

permissions:
  contents: read
  pull-requests: write

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: SilverwingsBenefitsGit/thuban-action@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `github-token` | GitHub token for PR comments | `${{ github.token }}` |
| `threshold` | Minimum trust score to pass (0-100) | `60` |
| `auto-fix` | Create a fix PR with auto-fixable issues | `false` |
| `comment` | Post scan results as PR comment | `true` |
| `fail-on-critical` | Fail the check if critical issues found | `true` |

## Example Output

When running on a PR, Thuban posts a comment like:

> ## Thuban Code Health — Grade B (82/100)
>
> | Metric | Value |
> |--------|-------|
> | Files Scanned | 67 |
> | Total Issues | 4 |
> | Auto-fixable | 3 |
> | AI Hallucinations | 1 |

## Pricing

Thuban is free for up to 200 scans/month. Pro is $1/month — not per-seat.

Visit [thuban.dev](https://thuban.dev) for more details.

## License

MIT
