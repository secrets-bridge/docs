---
description: "Secret providers the Secrets Bridge agent supports: Vault KV v2 and AWS Secrets Manager, with GCP, Azure and Kubernetes wired but not yet certified."
---

# Providers supported

The agent's `ResolverByType` dispatches to one resolver per
`target_provider_type` string. The CP's metadata layer is provider-
agnostic; every provider implements the same `core.Provider`
interface.

| `target_provider_type` | Resolver status | Auth options | Config keys |
|---|---|---|---|
| `vault` | ✅ ships | Token (`SB_VAULT_TOKEN`) or Kubernetes (`SB_VAULT_KUBERNETES_ROLE`) | `address`, `kvMount` (default `kv`), `kvPrefix`, `namespace` |
| `aws-sm` | ✅ ships | Standard AWS SDK chain (IRSA / instance role / `AWS_*` env / shared profile) | `region` (required), `roleArn` (cross-account), `endpoint` (LocalStack) |
| `gcp-sm` | wired, not certified | Application Default Credentials (GKE Workload Identity / GCE metadata / `GOOGLE_APPLICATION_CREDENTIALS`) | `project` (required), `location`, `endpoint`, `replication`, `replicaLocations`, `labelAllowlist`, `annotations`, `labelFilter` |
| `kubernetes` | wired, not certified | In-cluster only, from the pod's projected ServiceAccount token | `namespace` or `namespaceAllowlist` (one required), `valueKey`, `fieldManager`, `annotationAllowlist`, `timeoutSeconds` |
| `azure-kv` | wired, not certified | Workload identity (AKS), managed identity, or the `AZURE_*` environment variables | `vaultURL` (required, https), `authMethod`, `clientID`, `tenantID`, `labelAllowlist`, `includeManaged`, `allowBinary`, `tagFilter` |

"Wired, not certified" means the connector and the agent resolver both exist
and the chart can configure them, but no live round-trip against a real
instance has been run. See [What "supported" actually
means](#what-supported-actually-means) for why that distinction is kept.

## HashiCorp Vault

**KV v2 only.** Path layout depends on the `kvMount` config (default
`kv`). The agent pins its mount from `SB_VAULT_KV_MOUNT` and refuses a
job that names a different one, so set it to the provider connection's
`mount`. The agent reads via `{mount}/data/{ref}` and writes the
KV v2 `{"data": {...}}` envelope.

### Authentication

| Method | Required env | When |
|---|---|---|
| Token | `SB_VAULT_TOKEN` | Local dev against a Vault dev server (see [Running locally](../operations/docker-compose.md)) |
| Kubernetes | `SB_VAULT_KUBERNETES_ROLE` | Production on K8s. Uses the projected SA token, lease-tracked + refresh |

The token method auto-renews within `tokenRefreshMargin = 30s`
of expiry. The Kubernetes method re-authenticates from the SA
token on lease expiry.

### Refused payload keys

The Vault resolver refuses these keys in the request's
`target_provider_config` (defends against an api PR that
accidentally tries to ship credentials):

- `token`

A future PR will refuse more.

### Tag preservation

Vault `custom_metadata` is surfaced verbatim into the CP's
`secrets.labels` jsonb on discovery, so a `Team: billing` tag in
Vault becomes a filterable label in the UI's Secrets page.

## AWS Secrets Manager

The agent uses the AWS SDK Go v2 client. All credential resolution
goes through the standard SDK chain: **no new credential env vars
are introduced**. This is deliberate: adding `SB_AWS_*_KEY` would
duplicate the chain and invite operators to mix sources.

### Authentication

| Method | What |
|---|---|
| IRSA | Recommended for EKS deployments |
| Instance role | EC2 / Fargate |
| `AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY` | Local dev / non-AWS hosts |
| Shared profile (`~/.aws/credentials`) | Developer machine |

Cross-account access via `SB_AWS_ROLE_ARN` triggers an
`AssumeRole` through STS.

### Refused payload keys

The AWS SM resolver refuses **seven** credential-shaped keys in
the request's `target_provider_config` (table-driven check):

```
awsAccessKeyID
awsSecretAccessKey
awsSessionToken
accessKeyID
secretAccessKey
sessionToken
credentials
```

### Tag preservation

AWS Tags are surfaced as labels on discovery, same pattern as
Vault `custom_metadata`.

### Text and binary values

A Secrets Manager secret holds its value in either `SecretString` or
`SecretBinary`, and most tools only read `SecretString`. The agent writes text
values, including the JSON bundles it builds for a patch, to `SecretString`,
and reserves `SecretBinary` for a value whose content type says binary or
whose bytes are not valid UTF-8.

An existing secret keeps the field its current version already uses, so a write
through Secrets Bridge never turns a text secret into a binary one. A text
secret refuses a value that is not valid UTF-8 rather than change its field.

Agents older than 2026-12-06 wrote every value to `SecretBinary`. A secret they
wrote stays binary, because the rule above preserves the existing field, and
the AWS console will not display it. Re-write each one once as a string and
later writes keep it that way:

```bash
umask 077
aws secretsmanager get-secret-value --secret-id <name> \
  --query SecretBinary --output text | base64 -d > ./value.json
aws secretsmanager put-secret-value --secret-id <name> \
  --secret-string file://value.json
shred -u ./value.json
```

The value itself does not change. External Secrets Operator reads both fields,
so it is unaffected either way.

## GCP Secret Manager

Reads and writes secret versions in one Google Cloud project. The agent
pins the project from `SB_GCP_PROJECT` rather than taking it from a job,
so a job can never choose which project it reads from.

### Authentication

Application Default Credentials, with no credential setting of our own.
On GKE that means Workload Identity, wired through an annotation on the
agent's ServiceAccount:

```yaml
serviceAccount:
  annotations:
    iam.gke.io/gcp-service-account: secrets-bridge-agent@my-project.iam.gserviceaccount.com
```

On GCE the metadata server supplies them, and in local development
`GOOGLE_APPLICATION_CREDENTIALS` points at a key file.

### Configuration

| Env | Meaning |
|---|---|
| `SB_GCP_PROJECT` | Required. The project that holds the secrets. |
| `SB_GCP_LOCATION` | Set for a regional instance. The connector derives the regional endpoint from it. |
| `SB_GCP_ENDPOINT` | API endpoint override. Leave empty unless you have a Private Service Connect endpoint. |
| `SB_GCP_REPLICATION` | `automatic` (default) or `user-managed`, for secrets the agent creates. |
| `SB_GCP_REPLICA_LOCATIONS` | Comma-separated. Required with `user-managed`. |
| `SB_GCP_LABEL_ALLOWLIST` | Comma-separated label keys allowed into discovery output. Empty exposes every label. |
| `SB_GCP_ANNOTATIONS` | `true` folds annotations into discovery labels. Off by default. |
| `SB_GCP_LABEL_FILTER` | JSON object. Every label listed has to be present, with the same value, for a secret to survive discovery. |

`SB_GCP_LABEL_FILTER` is the gcp-sm counterpart of `SB_AWS_TAG_FILTER`
and does the same job. Pair it with an IAM condition on the same label,
so the IAM condition gates the value fetch and the filter gates
enumeration.

A job payload may carry `labelFilter` and nothing else. It is ANDed with
`SB_GCP_LABEL_FILTER`, so a job can add a constraint and never drop or
change one.

### Two things to know before enabling it

`endpoint` is pinned to the agent and refused in a job payload.
Application Default Credentials mint a cloud-platform-scoped token and
the transport attaches it to every call whatever the host, so an
endpoint a requester chose would send the agent's Google credential to
that host, where it is replayable against the real API.

`SB_GCP_ANNOTATIONS=true` changes what `labelFilter` means. The
connector matches the filter against the same map it folds annotations
into, so an annotation can satisfy a label-scoped boundary. Leave
annotations off when `labelFilter` is your tenant boundary.

## Kubernetes Secrets

Reads and writes Secrets in the cluster the agent runs in. There is no
address and no credential setting: the connector authenticates
in-cluster only and refuses any configuration key that could name
another API server or carry a credential to it.

### Authentication

The pod's projected ServiceAccount token, read from
`/var/run/secrets/kubernetes.io/serviceaccount`. The agent chart mounts
it automatically when this provider is enabled.

### Configuration

| Env | Meaning |
|---|---|
| `SB_KUBERNETES_NAMESPACE` | The namespace for refs that carry no scope of their own. |
| `SB_KUBERNETES_NAMESPACE_ALLOWLIST` | Comma-separated. The namespaces any call may reach. |
| `SB_KUBERNETES_VALUE_KEY` | The data key a single-value secret is read from and written to. |
| `SB_KUBERNETES_FIELD_MANAGER` | Recorded on writes, so `kubectl get secret -o yaml` shows which component last set a field. |
| `SB_KUBERNETES_ANNOTATION_ALLOWLIST` | Comma-separated annotation keys allowed into discovery labels. Empty promotes none. |
| `SB_KUBERNETES_TIMEOUT_SECONDS` | Per-request timeout. |

Set `SB_KUBERNETES_NAMESPACE`, the allowlist, or both. One is required:
an empty namespace would list Secrets across the whole cluster, and the
connector refuses to start that way.

A job payload carries nothing for this provider. There is no narrowing
key to offer, because a ref's scope already names the namespace and the
connector checks it against the allowlist on every call.

### RBAC

The agent's ServiceAccount needs `get`, `list`, `create` and `patch` on
`secrets` in each namespace it may reach. The agent chart creates a Role
and RoleBinding per namespace by default
(`providers.kubernetes.rbac.create`), namespaced rather than a
ClusterRole, so the agent cannot reach a Secret in a namespace the
allowlist does not name whatever a job asks for.

`get` on `secrets` returns the values. That is what this provider is
for, and the agent is the only component allowed to touch values, but it
is a real grant: keep the allowlist as small as the work needs. The
[Gateway](../components/gateway.md) is forbidden the same verb for the
same reason, because it has no business reading values at all.

## Azure Key Vault

Reads and writes secrets in one Key Vault. One client is pinned to one
vault, so `SB_AZURE_VAULT_URL` is the scope boundary rather than just an
address, and a job can never set it.

### Authentication

| Method | When |
|---|---|
| `workload-identity` (default) | AKS with the workload-identity webhook, which sets `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` and `AZURE_FEDERATED_TOKEN_FILE` for the pod |
| `managed-identity` | A system- or user-assigned managed identity. Set `SB_AZURE_CLIENT_ID` for a user-assigned one |
| `environment` | The `AZURE_*` variables the SDK reads |
| `default` | The SDK's own chain, for local development |

There is no `SB_AZURE_TOKEN_FILE_PATH`. The connector accepts a
`tokenFilePath`, but on AKS the webhook sets
`AZURE_FEDERATED_TOKEN_FILE` and the SDK reads it, and the path has
changed before, so the agent does not offer a second way to set it.

### Configuration

| Env | Meaning |
|---|---|
| `SB_AZURE_VAULT_URL` | Required, `https` only. For example `https://example-vault.vault.azure.net/`. |
| `SB_AZURE_AUTH_METHOD` | One of the four above. Defaults to `workload-identity`. |
| `SB_AZURE_CLIENT_ID` / `SB_AZURE_TENANT_ID` | Override what the webhook or environment supplies. |
| `SB_AZURE_LABEL_ALLOWLIST` | Comma-separated tag keys allowed into discovery output. Empty exposes every tag. |
| `SB_AZURE_INCLUDE_MANAGED` | `true` includes certificate-backed secrets in discovery. Off by default: Key Vault manages those, not an operator. |
| `SB_AZURE_ALLOW_BINARY` | `true` lets a write base64-wrap a non-UTF-8 value instead of refusing it, declaring the wrap in the content type. Off by default, because every other reader of the vault then sees base64 text rather than the bytes. |
| `SB_AZURE_TAG_FILTER` | JSON object. Every tag listed has to be present, with the same value, for a secret to survive discovery. |

A job payload may carry `tagFilter` and nothing else, ANDed with
`SB_AZURE_TAG_FILTER`. `includeManaged` and `allowBinary` both change
what the agent is willing to do, so both are refused in a payload.

## What "supported" actually means

A provider ships when **three things** are true:

1. The `core.Provider` interface is implemented in `core/providers/<kind>`
2. The agent's `ResolverByType` registers the kind
3. There's a live e2e against a real instance of the provider (or
   LocalStack), verified plaintext round-trip end-to-end, canary
   scan returns zero matches

Where each provider stands:

| Provider | (1) connector | (2) resolver | (3) live e2e |
|---|---|---|---|
| `vault` | yes | yes | yes, against a Vault dev instance |
| `aws-sm` | yes | yes | yes, against LocalStack |
| `gcp-sm` | yes | yes | no |
| `kubernetes` | yes | yes | no |
| `azure-kv` | yes | yes | no |

`gcp-sm`, `kubernetes` and `azure-kv` are all at step (2). They are
usable and the chart configures them, but until someone runs step (3)
against a real project, cluster or vault, treat them as untested rather
than supported. The e2e needs credentials for a real instance, which is
why it waits on a design partner rather than on code.

## Adding a new provider

The pattern is established. The next provider lands as:

1. New package `core/providers/<kind>/<kind>.go` implementing
   `Provider`. Take the SDK client as an interface (subset
   interface so unit tests inject a fake).
2. `Register(*providers.Registry)` function, no `init()`.
3. Unit tests in `<kind>_test.go` covering: registration,
   pagination if applicable, `NotFound` mapping to
   `providers.ErrNotFound`, no-leak assertion on error messages.
4. Agent: add to `internal/executor/resolvers.go` under
   `ResolverByType`. Refuse credential-shaped keys in the payload.
5. Live e2e: bring up a real (or LocalStack) instance, enroll an
   agent against it, submit a patch + read, verify round-trip.
6. Open one PR per repo (`core` for the connector, `agent` for the
   resolver). Cross-link them.
