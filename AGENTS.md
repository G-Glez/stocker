# STOCKER

REST API in Go deployed as a single AWS Lambda behind an HTTP API v2 API Gateway.

## Technologies

- **Go 1.27.4**
- **Gin**, adapted to Lambda with `aws-lambda-go-api-proxy` (payload 2.0)
- **Terraform** with an S3 backend (`infra/`)
- **GitHub Actions** with OIDC authentication to AWS

## Structure

```
cmd/lambda/                 # Entrypoint, handler and composition (DI)
internal/presentation/api/  # HTTP router and controllers
internal/domain/core/       # Domain (ready to grow)
internal/infra/             # Infrastructure adapters
pkg/apidef/                 # Reusable endpoint definitions
infra/                      # Terraform (envs/dev.tfvars, envs/prod.tfvars)
```

## Commands

All commands are run with `make` (see `make help`).

| Command | Description |
|---|---|
| `make build-lambda` | Builds `build/lambda/bootstrap` (linux amd64) |
| `make test` | Runs the tests |
| `make tf-plan-dev` / `make tf-plan-prod` | Terraform plan via Docker |
| `make tf-apply-dev` / `make tf-apply-prod` | Terraform apply via Docker |
| `make clean` | Removes build artifacts |

## Infrastructure

- Region: `eu-west-1`. The AWS account ID is provided through the `AWS_ACCOUNT_ID` GitHub secret.
- State: S3 bucket `terraform-infra-<account-id>`, key `stocker/{env}/terraform.tfstate`.
- Resources: one Lambda `stocker-api-{env}` (`provided.al2023`), an HTTP API API Gateway, a log group and IAM roles.
- The GitHub OIDC provider is reused from the `trama` project (same AWS account).
- Terraform roles: `stocker-github-{env}`; Lambda role: `stocker-lambda-{env}`.
- CORS origins are controlled with the `cors_origins` variable (currently `*` in both environments).

## CI/CD

`.github/workflows/deploy.yml`: push to `main` or `workflow_dispatch` (dev/prod), OIDC, Lambda build and `terraform apply`.
Required secret: `AWS_ACCOUNT_ID`.

## Conventions

- Documentation comments for exported symbols; see `internal/presentation/api/router.go`.
- Errors: return early and wrap them with `fmt.Errorf("context: %w", err)`.
- Tests `*_test.go` alongside the code; HTTP handlers tested with `httptest`.
- No commented-out code or secrets in the repository: configuration via environment variables (`caarlos0/env`).
- Do not commit, push or create branches/PRs unless explicitly requested.
