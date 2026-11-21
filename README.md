# TatuHQ repository template

Start new repositories from this template ("Use this template") so they satisfy
the organisation policy on day one.

Every repository in `tatuhq` is expected to carry:

| File | Purpose |
| --- | --- |
| `renovate.json` | dependency updates (Renovate runs daily against the org) |
| `.forgejo/workflows/container-scan.yml` | Trivy image/firmware scan, CRITICAL+HIGH gate, weekly schedule |
| `.forgejo/workflows/policy.yml` | fails the build when either of the above is missing |

Branch protection on `main` requires the `Policy / policy (pull_request)` and
`Container scan / container-scan (pull_request)` checks before a pull request
can merge.

## After creating a repo

1. Keep both workflow files and `renovate.json`.
2. Adjust the Dockerfile detection: the scan workflow builds and scans an image
   when a `Dockerfile` exists at the repo root, and falls back to a filesystem
   scan otherwise.
3. In Forgejo: *Settings → Branches → Add protection rule* for `main` with
   "Enable status check" and both contexts selected (or copy the rule the other
   repos already have).
