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

Manual for now (CI coming next):

```bash
cd functions/hello
REPO=913039436764.dkr.ecr.ap-south-1.amazonaws.com/sandbox/dev/hello
TAG=$(git rev-parse --short HEAD)

aws ecr get-login-password --region ap-south-1 --profile devez-sandbox \
  | docker login --username AWS --password-stdin 913039436764.dkr.ecr.ap-south-1.amazonaws.com
docker build --platform linux/arm64 --provenance=false -t $REPO:$TAG .
docker push $REPO:$TAG
```

Then point the Lambda at the new image and move the `live` alias. CI will do all of this on push.

## Adding a function

1. Copy `functions/hello` to `functions/<name>`.
2. Add `<name>` under `functions:` in the infra repo's `devez.yaml`, with its route.
3. Push an image to its ECR repo, then `tofu apply` in the infra repo.
