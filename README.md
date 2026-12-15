# cert-manager-webhook-nameshield

A cert-manager ACME DNS01 solver webhook for the [Nameshield DNS API](https://docs.nameshield.net/).
It lets cert-manager complete Let's Encrypt (or any ACME) `dns-01` challenges by
creating and deleting `_acme-challenge` TXT records in zones managed by Nameshield.

Based on [cert-manager/webhook-example](https://github.com/cert-manager/webhook-example).

Documentation: [dotinfra.github.io/cert-manager-webhook-nameshield](https://dotinfra.github.io/cert-manager-webhook-nameshield) —
published on GitHub Pages from the same `gh-pages` branch that serves the Helm chart repository.

## How it works

For each challenge, cert-manager sends a `ChallengeRequest` to the webhook, which:

1. Resolves the Nameshield API token:
   - from the Kubernetes Secret referenced by `apiTokenSecretRef`, or
   - from the `NAMESHIELD_TOKEN` environment variable when ambient credentials are allowed (test suite).
2. Determines the Nameshield zone:
   1. explicit `zoneName` from the solver configuration if set;
   2. otherwise the zone resolved by cert-manager (`resolvedZone`), when it exists in the account;
   3. otherwise discovery by probing parent names, most specific first.
3. `Present`: creates the TXT record (idempotent), then calls the zone validation
   endpoint, because the Nameshield API keeps changes pending until validated.
4. `CleanUp`: finds the TXT record by name and value, deletes it, then validates the zone again.

Nameshield API specifics handled by this webhook:

- Authentication: `Authorization: Bearer <token>`.
- TXT record data must be wrapped in double quotes.
- Changes are only applied after `POST /zones/{zone}/validate`.
- Rate limit of 600 requests per 5 minutes per token, with `Retry-After` handling and retry on 429/5xx.
- Record deletion requires the record ID, obtained by listing records.

## Solver configuration

The webhook solver configuration, set in the Issuer's `webhook.config` stanza:

| Field | Type | Description |
|---|---|---|
| `apiUrl` | string | Nameshield DNS API base URL. Default: `https://api.nameshield.net/dns/v4`. Use `https://ote-api.nameshield.net/dns/v4` for the OTE environment. |
| `apiTokenSecretRef` | object | Required. `name` and `key` of the Secret holding the API token. Optional `namespace`; defaults to the challenge namespace (the cert-manager namespace for ClusterIssuers). |
| `zoneName` | string | Optional. Forces the Nameshield zone to update, bypassing zone resolution and discovery. |
| `ttl` | int | Optional. TTL of created TXT records. Provider default when unset. |
| `includeOtherUsersChanges` | bool | Optional, default false. Set to true to also apply pending zone changes made by other users when validating. |
| `allowedDomains` | list of strings | Optional. Allowlist of DNS names the solver acts on (an entry also covers its subdomains and wildcards, e.g. `example.com` covers `www.example.com`). Non-matching challenges fail fast before any API call. |
| `excludedDomains` | list of strings | Optional. Denylist of DNS names the solver never acts on, same matching rules (e.g. `www.example.com`). Wins over `allowedDomains`. |

Note: cert-manager challenges every name in the Certificate's `dnsNames`; use
these options as a webhook-side guardrail, and the Certificate's `dnsNames` to
choose which names are validated at all.

## Installation

Pre-built artifacts are published automatically by the CI (see
[CI and releases](#ci-and-releases)):

- container image on GitHub Container Registry:
  `ghcr.io/dotinfra/cert-manager-webhook-nameshield` (tags `<version>`,
  `<major>.<minor>`, `<major>`, `latest` on stable releases, and
  `sha-<short-sha>` — `<version>` is the release semver `X.Y.Z`, i.e. the same
  value as the chart `version`/`appVersion` of that release);
- Helm chart repository on GitHub Pages:
  `https://dotinfra.github.io/cert-manager-webhook-nameshield`.

### 1. Install the Helm chart

```sh
helm repo add cert-manager-webhook-nameshield https://dotinfra.github.io/cert-manager-webhook-nameshield
helm repo update

helm install cert-manager-webhook-nameshield cert-manager-webhook-nameshield/cert-manager-webhook-nameshield \
  --namespace cert-manager \
  --create-namespace \
  --set groupName=cert-manager-webhook-nameshield
```

The chart defaults to the published image
`ghcr.io/dotinfra/cert-manager-webhook-nameshield:<appVersion>`: the chart's
`image.tag` defaults to `.Chart.AppVersion`, so a released chart always points
at the Docker tag published for the same release (`X.Y.Z`). Override it with
`--set image.tag=<tag>`. To install from a local checkout with a self-built
image instead:

```sh
helm install cert-manager-webhook-nameshield deploy/cert-manager-webhook-nameshield \
  --namespace cert-manager \
  --set groupName=cert-manager-webhook-nameshield \
  --set image.repository=<your-registry>/cert-manager-webhook-nameshield \
  --set image.tag=<tag>
```

### 2. Create the API token Secret

The token must have DNS rights on the zones involved. For ClusterIssuers, the
Secret must exist in the cert-manager cluster resource namespace (default
`cert-manager`):

```sh
kubectl -n cert-manager create secret generic nameshield-api-token \
  --from-literal=token=<NAMESHIELD_TOKEN>
```

The `groupName` value names the Kubernetes APIService group of the webhook.
Here it is set to `cert-manager-webhook-nameshield`; it must be unique in the
cluster and stable once deployed.

By default the chart installs a Role granting the webhook read access to
Secrets in its own namespace only. If Issuers live in other namespaces and
`apiTokenSecretRef` does not specify a namespace, set
`rbac.allowClusterWideSecretAccess=true`.

### 3. Reference the solver in an Issuer

The webhook is now deployed. Create a `ClusterIssuer` (or `Issuer`) whose
`dns01` stanza uses the `webhook` solver with the `groupName` configured above
and the solver name `nameshield`:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-nameshield
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@example.com
    privateKeySecretRef:
      name: letsencrypt-account-key
    solvers:
      - dns01:
          webhook:
            groupName: cert-manager-webhook-nameshield
            solverName: nameshield
            config:
              apiTokenSecretRef:
                name: nameshield-api-token
                key: token
              # namespace: cert-manager  # rarely needed, see below
              # zoneName: example.com    # optional: force the Nameshield zone
              # apiUrl: https://ote-api.nameshield.net/dns/v4  # OTE environment
              # ttl: 60                  # optional TXT record TTL
```

The `config` stanza accepts the fields documented in
[Solver configuration](#solver-configuration). For a `ClusterIssuer`,
cert-manager resolves `apiTokenSecretRef` in its own cluster resource
namespace (`cert-manager` by default), so `namespace` can usually be omitted
and the Secret created in section 2 is found as-is. Set `namespace` explicitly
when it differs, or set `rbac.allowClusterWideSecretAccess=true` on the chart.

Then request a certificate:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: example-com
  namespace: default
spec:
  secretName: example-com-tls
  dnsNames:
    - example.com
    - www.example.com
  issuerRef:
    name: letsencrypt-nameshield
    kind: ClusterIssuer
```

### Building the image from source

```sh
make build-image IMAGE=ghcr.io/dotinfra/cert-manager-webhook-nameshield TAG=0.1.0
make push-image  IMAGE=ghcr.io/dotinfra/cert-manager-webhook-nameshield TAG=0.1.0
```

then install the chart from the local checkout as shown above.

## CI and releases

Three GitHub Actions workflows are defined in `.github/workflows/`:

- **`docs.yaml`** — builds the MkDocs site from `docs/` (`mkdocs.yml`) on every
  push/PR touching `docs/`, `mkdocs.yml` or the workflow itself, and publishes it
  on `main` to the root of the `gh-pages` branch, so it is the Pages home page,
  alongside the Helm chart repository (`index.yaml` and `*.tgz`) served from
  the same root (`https://dotinfra.github.io/cert-manager-webhook-nameshield/`);
- **`ci.yaml`** — runs on every push and pull request on `main`:
  - `gofmt` check, `go vet ./...` and unit tests (`go test ./nameshield/...`;
    the cert-manager DNS01 conformance suite in the root package needs the
    envtest binaries plus real `NAMESHIELD_ZONE`/`NAMESHIELD_TOKEN`, so it only
    runs via `make test`);
  - `helm lint` and `helm template` on `deploy/cert-manager-webhook-nameshield`;
  - a Docker image build (load only, no push) to validate the `Dockerfile`.
- **`release.yaml`** — runs on push of a `v*` tag only (one tag = one release,
  no extra chart tags or releases):
  - validates that the tag is a semantic version `vX.Y.Z` (prerelease suffix
    allowed);
  - builds the image for `linux/amd64` and `linux/arm64` and pushes it to GHCR
    as `ghcr.io/dotinfra/cert-manager-webhook-nameshield` with the semver tags
    `<version>`, `<major>.<minor>`, `<major>` derived from the tag, plus
    `latest` (stable releases only) and `sha-<short-sha>`;
  - generates a CycloneDX SBOM with Syft, signs the image with Cosign
    (keyless OIDC), and attaches the SBOM as a signed attestation
    (`cosign attest --type cyclonedx`);
  - verifies the signature and attestation with `cosign verify` and
    `cosign verify-attestation` — the pipeline fails if either check fails;
  - sets the chart's `version` and `appVersion` to the tag version `<version>`
    and packages it with `helm package`, then:
    - creates the single GitHub release on the tag (`vX.Y.Z`) with
      [softprops/action-gh-release](https://github.com/softprops/action-gh-release):
      generated release notes, links to the GHCR image and the Pages chart
      repository, the `.tgz` and `sbom.cdx.json` attached as assets, flagged as
      prerelease when the tag has a prerelease suffix;
    - publishes the `.tgz` and a regenerated `index.yaml` to the `gh-pages`
      branch (served by GitHub Pages), alongside the documentation site.
  - the workflow can be re-run manually (`workflow_dispatch`) on a tag, e.g.
    to retry a failed publication.

All workflows rely on the default `GITHUB_TOKEN` only — no extra secrets are
required (`packages: write` for GHCR, `contents: write` for the release and
the `gh-pages` branch).

### Cutting a release

Tag the repository with a semantic version and push the tag:

```sh
git tag vX.Y.Z
git push origin vX.Y.Z
```

The `release.yaml` workflow then:

1. validates the tag (`vX.Y.Z`, optional prerelease suffix);
2. builds the image, signs it with Cosign (keyless), generates a CycloneDX SBOM
   with Syft and attaches it as a signed attestation;
3. verifies the signature and attestation — the pipeline fails if either is
   missing or invalid;
4. creates the single GitHub release on the `vX.Y.Z` tag with generated release
   notes, links to the image and chart artifacts, and the packaged `.tgz` and
   `sbom.cdx.json` attached;
5. sets the chart `version` and `appVersion` to `X.Y.Z` and publishes the chart
   to GitHub Pages (`index.yaml` and `.tgz` at the root of
   `https://dotinfra.github.io/cert-manager-webhook-nameshield`);
6. pushes the image to GHCR with the tags `X.Y.Z`, `X.Y`, `X`,
   `latest` (stable releases only) and `sha-<short-sha>`.

Everything is aligned on the same release version: the Docker tag `X.Y.Z`, the
chart `version`/`appVersion` `X.Y.Z`, and the chart's default `image.tag`
(which equals `appVersion`, i.e. `X.Y.Z`).

### Chart `version` vs `appVersion`

The chart and the webhook image are released together in a 1:1 relationship,
so `version` and `appVersion` are kept equal: both are set to the release
version `X.Y.Z` taken from the git tag. Helm allows them to differ, but for a
single-application chart like this one there is no benefit — every chart change
ships with an app release anyway.

### One-time repository setup

- **GitHub Pages**: in *Settings → Pages*, set *Build and deployment* to
  *Deploy from a branch*, then select the `gh-pages` branch with the `/ (root)`
  folder. The documentation site is then served at the branch root
  `https://dotinfra.github.io/cert-manager-webhook-nameshield/` (the Pages home
  page), and the chart repository at
  `https://dotinfra.github.io/cert-manager-webhook-nameshield/index.yaml`, with
  the `.tgz` chart archives at the root too (all live on the same branch: the
  built MkDocs site and the chart repository files). The `gh-pages` branch
  itself is created automatically (as an empty orphan branch) by the release
  workflow on the first chart publication.
- **GHCR package**: the first image push creates the
  `cert-manager-webhook-nameshield` package under the repository owner. Link
  it to this repository (*Packages → package settings → Connect repository*)
  so that it inherits the repository visibility.

## Supply chain security

Every published container image is signed with [Cosign](https://docs.sigstore.dev/cosign/)
(keyless, using the GitHub Actions OIDC token) and carries a signed
[CycloneDX](https://cyclonedx.org/) SBOM attestation generated with
[Syft](https://github.com/anchore/syft). The SBOM is also published as a
release asset (`sbom.cdx.json`).

### Verifying an image (consumer side)

Install Cosign, then verify the signature and the SBOM attestation against the
image digest (always verify by digest, never by tag):

```sh
# Resolve the digest of the tag you want to verify
DIGEST=$(cosign digest ghcr.io/dotinfra/cert-manager-webhook-nameshield:<version>)

# Verify the image signature (keyless, GitHub Actions OIDC identity)
cosign verify \
  --certificate-identity-regexp "https://github.com/dotinfra/cert-manager-webhook-nameshield/.*" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  "ghcr.io/dotinfra/cert-manager-webhook-nameshield@${DIGEST}"

# Verify the SBOM attestation (CycloneDX predicate)
cosign verify-attestation \
  --type cyclonedx \
  --certificate-identity-regexp "https://github.com/dotinfra/cert-manager-webhook-nameshield/.*" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  "ghcr.io/dotinfra/cert-manager-webhook-nameshield@${DIGEST}"
```

Expected identity policy: the certificate must be issued by
`https://token.actions.githubusercontent.com` and belong to a workflow running in
this repository (`https://github.com/dotinfra/cert-manager-webhook-nameshield/...`).

The raw SBOM (CycloneDX JSON) is also attached to each GitHub release as
`sbom.cdx.json` for inspection without a registry.

## Test

Unit tests (no external dependency):

```sh
make unit-test
```

The cert-manager DNS01 conformance suite requires a real Nameshield zone and
API token, plus the envtest binaries (downloaded automatically):

```sh
export NAMESHIELD_ZONE=example.com       # a zone hosted by Nameshield
export NAMESHIELD_TOKEN=<api-token>       # token with DNS rights on that zone
make test
```

All DNS webhooks deployed publicly are expected to run and pass this suite.

## Project layout

```
.github/workflows/           CI (tests, lint, image build), docs (GitHub Pages) and release (GHCR image, Helm chart) workflows
main.go                      Entrypoint, registers the solver
nameshield/solver.go         webhook.Solver: Present / CleanUp / Initialize
nameshield/client.go         Nameshield DNS API v4 client (records, validation)
nameshield/config.go         Solver configuration schema
nameshield/solver_test.go    Unit tests
main_test.go                 cert-manager DNS01 conformance suite
testdata/nameshield/         Conformance suite solver configuration
docs/                        MkDocs documentation sources
mkdocs.yml                   MkDocs site configuration
deploy/...                   Helm chart
Dockerfile                   Multi-stage build
```

## Limitations

- A single API token is used for all zones managed by the webhook.
- Zone discovery probes successive parent names; with many unrelated zones per
  token, set `zoneName` explicitly in each solver config.
- The `ns` records at the zone apex are never touched by this webhook; all
  changes concern `_acme-challenge` TXT records and the zone validation endpoint.
