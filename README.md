# shared-workflows
Central repository for reusable GitHub Actions workflows.

## Node service CI

Call the reusable workflow from a Node microservice repository:

```yaml
jobs:
  ci:
    uses: miudetalles/shared-workflows/.github/workflows/node-service-ci.yml@main
    with:
      node-version: '22'
      install-command: 'npm ci --ignore-scripts'
      test-command: 'npm test -- --runInBand'
      build-command: 'npm run build'
      working-directory: '.'
      cache-dependency-path: 'package-lock.json'
      docker-build: true
      docker-file: Dockerfile
      docker-context: .
      image-name: miu-ms-category
```

## Security scanning

`node-service-ci` and `node-frontend-ci` run these automatically; callers change nothing and grant no new permissions.

| Gate | What it scans | Blocks |
| --- | --- | --- |
| Gitleaks 8.30.1 | Commits being built (see range below) | image build and push |
| Trivy 0.77.0 `fs` | Lockfiles (production dependencies) and Dockerfile/IaC misconfiguration | image build and push |
| Trivy 0.77.0 `image` | The built image (OS and library packages), before it is pushed | image push |

Trivy fails only on **HIGH/CRITICAL findings that have a fix**. Tool binaries are SHA-256 verified.
`node-package-publish` and `rust-desktop-ci` are not scanned.

**Gitleaks range.** In the caller repo (`CI_MODE=local`): the PR or push range. Event-driven (dispatch) runs:
`merge-base(main, sha)..sha` for branches, and only the tip commit (or what a merge brought in) on `main`.
It is not a full-history audit; run one with `gitleaks git --redact .`.

### Overrides

Files in the **service repository** root (work in both CI modes):

- `.trivyignore`: one ID per line, with a reason and preferably an expiry.
  `CVE-2026-12345 exp:2027-03-31`. `.trivyignore.yaml` is used instead if present (supports `paths`).
- `.gitleaksignore`: one finding fingerprint (`commit:file:rule:line`) per line. `.gitleaks.toml` for allowlists.
  A leaked real secret must be **rotated**, not ignored.

Repository or organization **variables**, read from the repo that runs the workflow (the runner repo for
dispatch runs, so there they apply to every service):

| Variable | Values | Effect |
| --- | --- | --- |
| `SECURITY_SCAN_MODE` | `enforce` (default), `warn`, `off` | All scans |
| `SECURITY_IMAGE_SCAN_MODE` | same | Image scan only; wins over the above |
| `SECURITY_SCAN_DETAILS` | `true` | Print finding details in dispatch runs |

`warn` still fails if a scanner itself cannot run. Dispatch runs print **counts only** by default, because the
runner repo is public and the services are not. Reproduce locally:

```sh
trivy fs --scanners vuln,misconfig --severity HIGH,CRITICAL --ignore-unfixed .
docker build -t scan-me . && trivy image --scanners vuln --severity HIGH,CRITICAL --ignore-unfixed scan-me
gitleaks git --redact --verbose --log-opts="origin/main..HEAD" .
```

Common image fix for Node runtime stages (npm is not needed to run `node dist/server.js`), placed after the
last `npm` command and before `USER node`:

```dockerfile
RUN apk upgrade --no-cache \
    && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx
```

### Updating the tools

Change the version and the SHA-256 values (from the release `checksums.txt`) together. Trivy appears in
`security-scan.yml`, `node-service-ci.yml` and `node-frontend-ci.yml`; Gitleaks only in `security-scan.yml`.

## Dependabot template (backend repos)

Copy to `.github/dependabot.yml` in each service repository:

```yaml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
    open-pull-requests-limit: 5
    groups:
      npm-minor-patch:
        update-types: [minor, patch]
    # Only if package.json depends on @miudetalles/* packages from GitHub Packages:
    # registries: [github-packages]

  - package-ecosystem: docker
    directory: /
    schedule:
      interval: weekly

  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: monthly

# registries:
#   github-packages:
#     type: npm-registry
#     url: https://npm.pkg.github.com
#     token: ${{ secrets.DEPENDABOT_PACKAGES_PAT }}   # Dependabot secret, read:packages
```

Dependabot-triggered runs only see **Dependabot secrets**: add `RUNNER_DISPATCH_PAT` (or `NPM_TOKEN` for local
mode) there too, or CI fails on its PRs.
