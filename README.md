# PolyCLI Translate — GitHub Action

Translate your locale files on every push using [PolyCLI](https://polycli.dev).

## Prerequisites

1. A `buildtranslator.json` file committed to your repository — see the [configuration reference](https://polycli.dev/docs/configuration) for all fields.
2. A PolyCLI API key stored as a repository secret named `POLYCLI_API_KEY` — get yours at [Dashboard → API Key](https://polycli.dev/dashboard/api-key).
3. `.translator-lock.json` committed to your repository. Without it, every CI run re-translates everything from scratch and consumes all your credits.

## Usage

```yaml
# .github/workflows/translate.yml
name: Translate

on:
  push:
    branches: [main]
    paths:
      - 'locales/en.json'

jobs:
  translate:
    runs-on: ubuntu-latest
    permissions:
      contents: write  # required only when auto-commit: true
    steps:
      - uses: actions/checkout@v4

      - uses: polycli/action@v1
        with:
          api-key: ${{ secrets.POLYCLI_API_KEY }}
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `api-key` | yes | — | Your PolyCLI API key. Store it as a repository secret. |
| `working-directory` | no | `.` | Directory containing `buildtranslator.json`. |
| `review` | no | `false` | Enable AI reviewer (3× credit cost). See [AI Reviewer docs](https://polycli.dev/docs/ai-reviewer). |
| `auto-commit` | no | `false` | Commit and push translated files automatically. |
| `commit-message` | no | `chore: update translations` | Commit message (only used when `auto-commit: true`). |

## Auto-commit example

```yaml
- uses: polycli/action@v1
  with:
    api-key: ${{ secrets.POLYCLI_API_KEY }}
    auto-commit: true
    commit-message: 'chore: update translations [skip ci]'
```

## Configuration

The action reads `buildtranslator.json` from the repository root (or `working-directory` if set). Minimum required fields:

```json
{
  "sourceLanguage": "en",
  "targetLanguages": ["es", "fr", "de", "it"],
  "localesPath": "./locales"
}
```

Full field reference: [polycli.dev/docs/configuration](https://polycli.dev/docs/configuration)

## Get your API key

[Sign in to PolyCLI](https://polycli.dev) → [Dashboard → API Key](https://polycli.dev/dashboard/api-key).

Add it as a repository secret:
**GitHub repo → Settings → Secrets and variables → Actions → New repository secret**
Name: `POLYCLI_API_KEY`

## Further reading

- [Configuration reference](https://polycli.dev/docs/configuration) — all `buildtranslator.json` fields
- [CI/CD integration guide](https://polycli.dev/docs/ci-cd) — GitLab CI, CircleCI, Bitbucket, Vercel, Netlify
- [AI Reviewer](https://polycli.dev/docs/ai-reviewer) — human-quality review pass on every translation
- [Quickstart](https://polycli.dev/docs/quickstart) — set up PolyCLI locally before adding CI
