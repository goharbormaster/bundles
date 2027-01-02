# HarborMaster bundles

The built-in app bundle definitions for
[HarborMaster](https://github.com/goharbormaster/harbormaster).

This repository is included as a git submodule at `scripts/bundles` in the
HarborMaster checkout - `bundles.yaml` there is the single source of truth for
`bundles/builtin/**` (generated, gitignored in the main repository and served
resolved at `GET /api/bundles`).

| File | Purpose |
|---|---|
| `bundles.yaml` | Bundle definitions: id, name, description, `extends`, ordered `apps` (with `a\|b` alternatives) and a short readme |
| `bundle_template.yaml` | Commented starting point for a new bundle |

Conventions: one concern per bundle, short readmes, apps in install order. An
extending bundle continues after the inherited order
(`max(inherited) + order`); duplicates keep their first position.

## Generate the bundles

From a HarborMaster checkout (submodule initialized):

```bash
go run ./cmd/tools/makebuiltinbundles          # bundles/builtin/**
go run ./cmd/tools/makebuiltinbundles -check   # fail on drift
```

## Validate

CI (`.github/workflows/validate.yml`) parses `bundles.yaml` and fails on
duplicate bundle ids or `extends` of an unknown bundle.

Licensed under Apache-2.0 - see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
