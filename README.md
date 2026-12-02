# ia462-lab4-supply-chain

IA 462 — Week 8 Lab 4: Dependency Management & Version Control for GitHub.

A minimal Flask app, packaged in a Docker container, that is used to show how the software supply chain can be secured: every dependency is pinned, GitHub's dependency-security features are on, and a CI/CD pipeline blocks any pull request that brings in a known-vulnerable package.

```
.
├── .github/
│   ├── dependabot.yml                 # automated update PRs (pip, docker, actions)
│   └── workflows/
│       ├── security-pipeline.yml      # build → Trivy + SBOM, plus pip-audit
│       └── dependency-review.yml      # PR gate on new vulnerable/denied deps
├── app/app.py                         # Flask app
├── Dockerfile                         # digest-pinned base, non-root user
├── requirements.txt                   # exact top-level pins
├── requirements.lock                  # full hashed lock (pip-compile)
└── sboms/                             # committed SBOM snapshot (SPDX, CycloneDX, table)
```

## Supply-chain controls, mapped to the Week 8 slides

### Pinning vs. Floating Dependencies
- `requirements.txt` pins exact versions (`flask==3.1.3`, `werkzeug==3.1.9`) instead of ranges, so a new upstream release can't change the build without anyone noticing.
- `requirements.lock` is produced with `pip-compile --generate-hashes` and pins **every** transitive dependency (blinker, click, itsdangerous, jinja2, markupsafe) to a version **and** a SHA-256 hash. The Dockerfile installs it with `pip install --require-hashes`, so a tampered package fails to install.
- The base image is pinned by digest (`python:3.11-slim@sha256:…`), not by the floating `3.11-slim` tag, which the publisher re-points on every rebuild.
- I bumped the lab's starting pins (flask 3.0.3 / werkzeug 3.0.3) because pip-audit reported 8 advisories against werkzeug 3.0.3. A pin is only as safe as the version you pin to, and it needs maintaining.

### GitHub Dependency Security Tools
Enabled under *Settings → Code security and analysis*:
- **Dependency graph**: parses the repo's manifests to know what we depend on.
- **Dependabot alerts**: notify us when a dependency in the graph gets an advisory.
- **Dependabot security updates**: open fix PRs automatically.
- **Secret scanning + push protection**: block pushes that contain credentials.
- `.github/dependabot.yml` also schedules weekly **version updates** for three ecosystems: `pip`, `docker` (base-image digest), and `github-actions` (pinned SHAs). Without this, pins slowly go stale and turn into vulnerabilities.
- **Branch protection on `main`**: PR required with 1 approval, all status checks required, conversations must be resolved, no bypass. Every control below is enforced at merge time.

### Dependency Confusion & Supply Chain Attacks
- Hash-pinned installs defeat a registry or mirror serving a different file under the same name and version.
- Exact pins plus a lock file stop a lookalike or higher-versioned "confusion" package from being resolved silently.
- The vulnerable-PR demo (below) shows the gate rejecting a known-bad dependency before it reaches `main`.

### Securing Dependencies in GitHub Actions
- Every third-party action is pinned to a **full 40-char commit SHA** with the version in a comment. Tags are mutable and SHAs are not.
- **Real-world case (March 2026):** attackers with stolen credentials force-pushed almost every version tag of `aquasecurity/trivy-action` (and the `setup-trivy` tags) to credential-stealing commits. Workflows that referenced `@0.x` tags ran the malware, and workflows pinned to SHAs did not.
- **Lesson I found while building this lab:** the lab's original Trivy pin (`6c175e9…`, which is actually v0.30.0, not v0.28.0 as its comment said) internally calls `aquasecurity/setup-trivy@v0.2.2` **by tag**. That tag was deleted during incident cleanup, so the pinned action breaks. Pinning the top-level action does **not** pin the actions *it* uses. I moved to v0.36.0 (`ed142fd…`), which pins `setup-trivy` by SHA internally.
- Workflow `permissions:` default to `contents: read` (least privilege). Only the dependency-review job gets `pull-requests: write`, so it can post its summary comment.
- The Syft installer is pinned to a release tag (`v1.57.2`) instead of being piped from the moving `main` branch.

### Software Bill of Materials (SBOM)
- The `sbom` job runs Syft on every build and uploads `sbom.spdx.json` (SPDX) and a human-readable table as artifacts.
- `sboms/` holds a committed snapshot in SPDX, CycloneDX, and table formats, generated locally from the same Dockerfile.
- GitHub can also export its own SPDX SBOM from *Insights → Dependency graph → Export SBOM*.

### Integrating Dependency Scanning into CI/CD
`security-pipeline.yml` runs on every push and PR to `main`:

| Job | Tool | Fails when |
|---|---|---|
| `build` | Docker Buildx | image doesn't build (incl. a hash mismatch in the lock) |
| `vulnerability-scan` | Trivy | fixable CRITICAL/HIGH CVE in OS packages or Python libs in the image |
| `sbom` | Syft | SBOM can't be generated |
| `dependency-audit` | pip-audit `--strict` | any known vulnerability in `requirements.txt` |

### GitHub's Dependency Review Action
`dependency-review.yml` runs on every pull request. It compares the dependency graph of the PR against `main` and fails if the PR **adds** a dependency with a `high`-or-worse advisory, or one licensed under GPL-2.0 or AGPL-3.0. It posts a summary comment on the PR. It is a required status check, so a failing PR can't be merged.

## How to reproduce the vulnerable-PR demo

1. Branch from `main`: `git checkout -b test/introduce-vulnerable-dep`
2. Downgrade `requirements.txt` to:
   ```
   flask==2.0.0
   werkzeug==2.0.0
   ```
3. Regenerate the lock:
   ```bash
   python3 -m venv .venv && source .venv/bin/activate
   pip install --upgrade pip pip-tools
   pip-compile --generate-hashes --output-file=requirements.lock requirements.txt
   deactivate
   ```
4. Commit and push, then open a PR against `main`.
5. Expected result:
   - **Dependency Review: fails.** It lists flask 2.0.0 and werkzeug 2.0.0 with their advisories (e.g. Flask's session-cookie disclosure, fixed in 2.2.5/2.3.2).
   - **pip-audit: fails.** Lists multiple advisories against both flask and werkzeug.
   - **Trivy:** may also fail on the same Python CVEs found inside the image.
   - Merge is blocked by branch protection.
6. Close the PR **without merging**. `main` stays green.

## Findings while building this lab
- **Trivy flagged the base image, not my app.** `python:3.11-slim` ships `setuptools` (bundling a vulnerable `jaraco.context`) and `wheel`; both HIGH. The app doesn't need them, so the Dockerfile removes them — smaller attack surface.
- **A Debian OS package (`libzstd1`) had a HIGH CVE** fixed upstream after the pinned digest was built. The Dockerfile now runs `apt-get upgrade` at build time. Trade-off: digest pinning gives reproducibility; build-time patching + Dependabot's weekly `docker` digest bump keep it secure.
- **pip-audit writes no file when nothing is found**, so the workflow now uses `tee` to always save `audit-results.txt` as an artifact.
- **SBOM snapshot:** `sboms/` holds SPDX, CycloneDX and table SBOMs — **104 packages** in the SPDX document.
- **Merging as a solo owner:** branch protection requires 1 approval and GitHub blocks self-approval, so I temporarily allowed admin bypass to merge PRs whose checks had all passed, then re-enabled "Do not allow bypassing".
