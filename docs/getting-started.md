# Getting started

Scope Guard compares declared Shopify app scopes with evidence it can find in the
app's source. It runs locally without Shopify credentials or network access.

## Run a first audit

Use Node.js 22 or later, install the package as a development dependency, and
scan the app root

```sh
npm install --save-dev shopify-scope-guard
npx shopify-scope-guard audit --api-version 2026-10
```

For a monorepo, pass the app directory to `audit`

```sh
npx shopify-scope-guard audit packages/storefront --api-version 2026-10
```

Use `--format json` or `--format sarif` when another tool consumes the report.
Run `npx shopify-scope-guard --help` for the available options.

## Review the results

- A missing-scope finding means supported code evidence requires a scope that
  the app has not declared as required.
- In the classic webhook summary, **EVIDENCED** means a mapped topic's required
  scope is declared. **NOT EVIDENCED** means it is missing or optional. This
  does not prove that a scope is unused.
- **UNKNOWN** means the code or API version is outside the bundled evidence.
  Review it manually.

The tool cannot inspect scopes granted by a merchant, protected customer-data
approval, or every runtime-generated operation. See
[limitations](limitations.md) and [supported patterns](supported-patterns.md)
before acting on findings.

## Add the GitHub Action

The Action needs `contents: read` and works without Shopify credentials. Copy
the pinned example from the [GitHub Action guide](github-action.md), then set
the API version and failure threshold appropriate for the app. The selected
Admin GraphQL API version and evidence coverage are reported with each run.
