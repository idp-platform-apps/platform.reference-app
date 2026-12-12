# platform.reference-app

The platform's reference app, published from this repository's CI on main. Every service the idp-platform service template creates starts on this repository's signed v1 digest, before its own repository's first build (ADR-0029). It is the same C# (.NET 10) API the template copies into each new repository, so a new service is ready on its first claim.

- `GET /healthz/live` answers while the process serves HTTP. `GET /healthz/ready` answers 200 only once migrations are applied and the database responds; the platform's health checks use it.
- `POST /items` with `{"name": "..."}` writes a row, `GET /items/{id}` and `GET /items` read them.
- The connection comes from the service's Database binding (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_SSLMODE`, and `DB_PASSWORD` from its cloud's secret store). Nothing is configured in this repository.

A merge to main publishes a linux/amd64 and linux/arm64 image to ECR Public, runs `scripts/release-gate.sh` on that exact digest, then signs it and attests its CycloneDX SBOM with cosign keyless signing. The digest in the job summary is the one the service template's first claim names. Changing it is a pull request on idp-platform, never a retag here.

Do not delete this repository or its ECR Public repository, because every new service's first claim pulls from it.
