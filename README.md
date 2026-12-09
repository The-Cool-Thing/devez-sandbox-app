# devez-sandbox-app

Source code for the **sandbox** app. Deployed by devEZ to the `devez-sandbox` AWS account.

This repo only holds code. What infrastructure the app gets (routes, WAF, memory, etc.) is described in [devez-sandbox-infra](https://github.com/The-Cool-Thing/devez-sandbox-infra) → `envs/<env>/devez.yaml`.

## Layout

```
functions/
  hello/          ← one folder per function in devez.yaml (folder name = function key)
    src/          ← TypeScript source
    test/         ← local tests, no AWS needed
    Dockerfile    ← builds the image Lambda runs (arm64)
```

## Functions

| Function | Route | Lambda |
|---|---|---|
| `hello` | `GET /hello` | `sandbox-dev-hello` |

## Run a function locally

```bash
cd functions/hello
npm install
npm test
```

## Deploy

**Automatic.** Every push to `main` that changes `functions/` runs [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml):

1. **Detect:** finds which function folders changed in this push. A manual run, or a change to the workflow itself, deploys all of them
2. **Deploy, one parallel job per function:**
   - log in to AWS with GitHub OIDC (repo variable `AWS_DEPLOY_ROLE_ARN`). No AWS keys stored in GitHub
   - check the Lambda exists. If not, the job fails with "add it to devez.yaml in the infra repo first"
   - build the arm64 image on a native arm64 runner, tagged with the commit ID, and push it to ECR
   - update the Lambda to that exact image (by digest) and publish a new version
   - move the `live` alias to it. This is when it goes live
   - verify `live` points at the new version and it's Active

Naming convention that ties it together: `functions/<fn>` → ECR `sandbox/dev/<fn>` → Lambda `sandbox-dev-<fn>`.

You can also run it by hand: Actions tab → Deploy → Run workflow (deploys all functions).

Only one deploy run at a time. One function failing doesn't stop the others. Re-running for the same commit reuses the existing image.

**Rollback:** point `live` back at the previous version:

```bash
aws lambda update-alias --function-name sandbox-dev-hello --name live \
  --function-version <previous-version> --profile devez-sandbox
```

## Adding a function

1. Copy `functions/hello` to `functions/<name>`.
2. Add `<name>` under `functions:` in the infra repo's `devez.yaml`, with its route.
3. Push an image to its ECR repo, then `tofu apply` in the infra repo.
