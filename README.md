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
