# AGENTS.md

## Cursor Cloud specific instructions

This is a Salesforce DX (SFDX) project, configured via `sfdx-project.json`. The
development toolchain is the Salesforce CLI (`sf`, package `@salesforce/cli`),
which the startup update script installs globally (available at `/usr/bin/sf`).

Key non-obvious notes:

- There is no locally runnable server/app here. SFDX projects deploy metadata to
  a Salesforce org. Deploy/retrieve/scratch-org commands (e.g.
  `sf project deploy start`, `sf org create scratch`) require authenticating to a
  Salesforce org / Dev Hub first via `sf org login web` (or `sf org login sfdx-url`),
  which needs credentials that are not present in this environment.
- Org-free CLI workflows do work offline and are the fastest way to sanity-check
  the toolchain, e.g. `sf project convert source --root-dir <dir> --output-dir <out>`
  (source→Metadata API format) and `sf project generate manifest --source-dir <dir>`.
- The repo currently ships no metadata source. `sfdx-project.json` points its
  default package directory at `unpackaged`, which does not exist yet, so commands
  that scan package directories (e.g. `sf project list ignored`) fail with
  `MissingPackageDirectoryError` until metadata is added under `unpackaged/`. This
  is expected for the placeholder repo, not an environment problem.
- There is no `package.json`, no lint config, and no automated test suite in the
  repo, so there are no `npm`/lint/test commands to run against it.
