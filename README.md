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

1. Logs in to AWS with GitHub OIDC (repo variable `AWS_DEPLOY_ROLE_ARN`). No AWS keys stored in GitHub
2. Builds the arm64 image on a native arm64 runner, tagged with the commit ID
3. Pushes it to ECR `sandbox/dev/hello`
4. Updates the Lambda to that exact image (by digest) and publishes a new version
5. Moves the `live` alias to the new version. This is when it goes live
6. Calls the API and fails the run if it doesn't return 200

You can also run it by hand: Actions tab → Deploy → Run workflow.

Only one deploy runs at a time. Re-running for the same commit reuses the existing image.

**Rollback:** point `live` back at the previous version:

```bash
aws lambda update-alias --function-name sandbox-dev-hello --name live \
  --function-version <previous-version> --profile devez-sandbox
```

## Adding a function

1. Copy `functions/hello` to `functions/<name>`.
2. Add `<name>` under `functions:` in the infra repo's `devez.yaml`, with its route.
3. Push an image to its ECR repo, then `tofu apply` in the infra repo.
