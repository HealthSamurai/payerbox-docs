---
description: Deploy the full Payerbox stack to a Kubernetes cluster with the payerbox umbrella Helm chart — FHIR App Portal, Interop APIs, Prior Auth, and two Aidbox FHIR servers.
---

# Deploy

The **`payerbox`** umbrella Helm chart deploys the whole Payerbox stack into a single namespace
with one release:

- **FHIR App Portal** — admin + developer portals
- **Interop APIs** — Patient / Provider / Payer-to-Payer / Provider Directory
- **Prior Auth** — CRD / DTR / PAS
- **Two Aidbox FHIR servers** — `aidbox-admin` (production data) and `aidbox-sandbox` (developer/test data)

You do **not** need Aidbox installed beforehand — the chart brings both Aidbox instances. The chart
deploys only the applications and Aidbox; you provide the **database**, **Secrets**, **Gateway or ingress**,
and **Aidbox licenses** (everything below). For the component topology, see
[Architecture](architecture.md).

## Prerequisites

| Requirement | Notes |
|---|---|
| **Kubernetes cluster** + `kubectl` | any conformant cluster (managed or self-hosted) |
| **Helm** 3.14+ | `helm version` |
| **PostgreSQL** with two databases (`portal`, `sandbox`) | a managed service (Cloud SQL, RDS, Azure Database for PostgreSQL) or an operator in the cluster |
| **Gateway API `Gateway`** with HTTPS listeners | the default way to expose the portals and Aidbox; an [ingress controller](#use-ingress-instead) also works |
| **Outbound access** | `fs.get-ig.org` and `storage.googleapis.com` (FHIR packages), `tx.health-samurai.io` (terminology) |
| **Two Aidbox licenses** | one for `aidbox-admin`, one for `aidbox-sandbox` |
| **DNS** for four hostnames | the two portals and the two Aidbox instances |

{% hint style="warning" %}
Each Aidbox instance needs its own **license** — a JWT string starting with `eyJhbGciOiJ...`.
Obtain them from the Aidbox User Portal at [portal.health-samurai.io](https://portal.health-samurai.io). Aidbox will not boot
without a valid `BOX_LICENSE`.
{% endhint %}

Pick the four hostnames you'll serve and create DNS records pointing at the
address of your Gateway or ingress controller. This guide uses these placeholders — substitute your own throughout:

| Hostname | Serves |
|---|---|
| `portal.example.com` | admin portal |
| `portal-sandbox.example.com` | developer portal |
| `aidbox.example.com` | admin Aidbox |
| `aidbox-sandbox.example.com` | sandbox Aidbox |

## Step 1 — PostgreSQL

Create the namespace and a password for the database role:

```bash
kubectl create namespace payerbox
DBPASS=$(openssl rand -hex 16)
```

Then create two databases, `portal` (admin Aidbox) and `sandbox`, owned by that role. The chart does
not run PostgreSQL.

{% tabs %}
{% tab title="Managed service" %}
Run on an instance the cluster can reach, with the value of `$DBPASS`:

```sql
CREATE ROLE aidbox LOGIN PASSWORD '<DBPASS>';
CREATE DATABASE portal  OWNER aidbox;
CREATE DATABASE sandbox OWNER aidbox;
```

`BOX_DB_HOST` in Step 3 is the host of the instance.
{% endtab %}
{% tab title="CloudNativePG" %}
Install the [CloudNativePG](https://cloudnative-pg.io/) operator:

```bash
kubectl apply --server-side -f \
  https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/v1.29.1/releases/cnpg-1.29.1.yaml
kubectl -n cnpg-system wait --for=condition=Available deploy/cnpg-controller-manager --timeout=180s
```

Create the role's Secret and a single-instance cluster:

```bash
kubectl -n payerbox create secret generic payerbox-db-credentials \
  --type=kubernetes.io/basic-auth --from-literal=username=aidbox --from-literal=password="$DBPASS"

kubectl -n payerbox apply -f - <<'YAML'
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: payerbox-db
spec:
  instances: 1
  bootstrap:
    initdb:
      database: portal
      owner: aidbox
      secret: { name: payerbox-db-credentials }
      postInitSQL:
        - CREATE DATABASE sandbox OWNER aidbox;
  storage:
    size: 10Gi
YAML

kubectl -n payerbox wait --for=condition=Ready cluster/payerbox-db --timeout=300s
```

`BOX_DB_HOST` in Step 3 is `payerbox-db-rw`. For replicas and backups, see the chart's
[PREREQUISITES.md](https://github.com/HealthSamurai/helm-charts/blob/main/payerbox/PREREQUISITES.md#3-postgresql).
{% endtab %}
{% endtabs %}

## Step 2 — Secrets

The chart consumes these Secrets via `envFrom` — they must exist **before** install. The names
below are the chart defaults.

| Secret | Used by | Required keys |
|---|---|---|
| `aidbox-admin-env` | admin Aidbox | `BOX_LICENSE`, `BOX_DB_USER`, `BOX_DB_PASSWORD`, `BOX_ADMIN_PASSWORD`, `BOX_ROOT_CLIENT_SECRET`, `ADMIN_API_CLIENT_SECRET`, `INTEROP_APP_CLIENT_SECRET`, `PRIOR_AUTH_APP_CLIENT_SECRET` |
| `aidbox-sandbox-env` | sandbox Aidbox | `BOX_LICENSE`, `BOX_DB_USER`, `BOX_DB_PASSWORD`, `BOX_ADMIN_PASSWORD`, `BOX_ROOT_CLIENT_SECRET`, `DEVELOPER_API_CLIENT_SECRET` |
| `fhir-app-portal-secrets` | FHIR App Portal | `SESSION_SECRET`, `ADMIN_API_CLIENT_SECRET`, `DEVELOPER_API_CLIENT_SECRET` |
| `interop-secrets` | Interop APIs | `AIDBOX_CLIENT_SECRET`, `AIDBOX_APP_SECRET` |
| `prior-auth-secrets` | Prior Auth | `AIDBOX_CLIENT_SECRET`, `AIDBOX_APP_SECRET` |

{% hint style="warning" %}
**Two consistency rules** — the deployment silently fails to authenticate if either is broken:

1. `aidbox-*-env.BOX_DB_USER` / `BOX_DB_PASSWORD` **must equal** the PostgreSQL role from Step 1.
2. The client secrets in `aidbox-admin-env` **must equal** the matching app Secret —
   `ADMIN_API_CLIENT_SECRET` ↔ `fhir-app-portal-secrets`, `INTEROP_APP_CLIENT_SECRET` ↔
   `interop-secrets.AIDBOX_CLIENT_SECRET`, `PRIOR_AUTH_APP_CLIENT_SECRET` ↔
   `prior-auth-secrets.AIDBOX_CLIENT_SECRET`.
{% endhint %}

For production, manage these with the [External Secrets Operator](https://external-secrets.io/) or
sealed-secrets so values come from your secret manager. For a quick start you can create them by
hand — reusing the `$DBPASS` from Step 1 and a few shared client-secret values:

```bash
NS=payerbox
mkenv(){ kubectl -n $NS create secret generic "$1" "${@:2}" --dry-run=client -o yaml | kubectl apply -f -; }

mkenv aidbox-admin-env \
  --from-literal=BOX_DB_USER=aidbox --from-literal=BOX_DB_PASSWORD="$DBPASS" \
  --from-literal=BOX_LICENSE=REPLACE_ME --from-literal=BOX_ADMIN_PASSWORD="$(openssl rand -hex 12)" \
  --from-literal=BOX_ROOT_CLIENT_SECRET="$(openssl rand -hex 16)" \
  --from-literal=ADMIN_API_CLIENT_SECRET=admin-api-secret \
  --from-literal=INTEROP_APP_CLIENT_SECRET=interop-secret \
  --from-literal=PRIOR_AUTH_APP_CLIENT_SECRET=prior-auth-secret

mkenv aidbox-sandbox-env \
  --from-literal=BOX_DB_USER=aidbox --from-literal=BOX_DB_PASSWORD="$DBPASS" \
  --from-literal=BOX_LICENSE=REPLACE_ME --from-literal=BOX_ADMIN_PASSWORD="$(openssl rand -hex 12)" \
  --from-literal=BOX_ROOT_CLIENT_SECRET="$(openssl rand -hex 16)" \
  --from-literal=DEVELOPER_API_CLIENT_SECRET=developer-api-secret

mkenv fhir-app-portal-secrets \
  --from-literal=SESSION_SECRET="$(openssl rand -hex 32)" \
  --from-literal=ADMIN_API_CLIENT_SECRET=admin-api-secret \
  --from-literal=DEVELOPER_API_CLIENT_SECRET=developer-api-secret
mkenv interop-secrets    --from-literal=AIDBOX_CLIENT_SECRET=interop-secret    --from-literal=AIDBOX_APP_SECRET="$(openssl rand -hex 16)"
mkenv prior-auth-secrets --from-literal=AIDBOX_CLIENT_SECRET=prior-auth-secret --from-literal=AIDBOX_APP_SECRET="$(openssl rand -hex 16)"
```

`BOX_LICENSE` is a placeholder here — you'll set the real licenses in Step 4.

## Step 3 — Install the chart

Add the Helm repository:

```bash
helm repo add healthsamurai https://healthsamurai.github.io/helm-charts
helm repo update healthsamurai
```

Create a `values.yaml` with your hostnames, database host, and Gateway:

{% code title="values.yaml" %}
```yaml
aidbox-admin:
  host: aidbox.example.com                    # public URL and OAuth token issuer
  route: { main: { parentRefs: [ { name: main-gateway, namespace: gateway-system } ] } }
  config:
    BOX_DB_HOST: 10.20.0.5                    # from Step 1
    ADMIN_FRONTEND_URL: https://portal.example.com

aidbox-sandbox:
  host: aidbox-sandbox.example.com
  route: { main: { parentRefs: [ { name: main-gateway, namespace: gateway-system } ] } }
  config:
    BOX_DB_HOST: 10.20.0.5
    DEVELOPER_FRONTEND_URL: https://portal-sandbox.example.com
    ADMIN_AIDBOX_PUBLIC_URL: https://aidbox.example.com

fhir-app-portal:
  portalHost: portal.example.com
  sandboxHost: portal-sandbox.example.com
  route:
    portal: { parentRefs: [ { name: main-gateway, namespace: gateway-system } ] }
    dev-portal: { parentRefs: [ { name: main-gateway, namespace: gateway-system } ] }
  config:
    CORS_ORIGINS: "https://portal.example.com,https://portal-sandbox.example.com"
    ADMIN_FRONTEND_URL: "https://portal.example.com"
    DEVELOPER_FRONTEND_URL: "https://portal-sandbox.example.com"
    AIDBOX_ADMIN_PUBLIC_URL: "https://aidbox.example.com"
    ADMIN_AIDBOX_PUBLIC_URL: "https://aidbox.example.com"
    AIDBOX_DEV_PUBLIC_URL: "https://aidbox-sandbox.example.com"
    DEVELOPER_AIDBOX_PUBLIC_URL: "https://aidbox-sandbox.example.com"
```
{% endcode %}

`main-gateway` and `gateway-system` are the name and namespace of your existing Gateway.

Install:

```bash
helm upgrade --install payerbox healthsamurai/payerbox \
  --namespace payerbox \
  --values values.yaml
```

### SMART patient compartment

The chart turns on the SMART patient compartment for both Aidbox instances since version 0.2.0: apps
with `patient/` scopes cannot read `Account`, `AuditEvent`, `Group`, `List`, or `Person` (see
[Scopes](../api-reference/authentication.md#scopes)). It needs Aidbox 2611 or newer. On 2610 and
earlier every `Patient` request fails with `500`, so unset it before you pin an older `image.tag`:

```yaml
aidbox-admin:
  config: { BOX_SECURITY_SMART_PATIENT_COMPARTMENT: null }
aidbox-sandbox:
  config: { BOX_SECURITY_SMART_PATIENT_COMPARTMENT: null }
```

If you run Aidbox without the chart, add two things to both instances:

- `CompartmentDefinition/smartbox-smart-patient` in the init bundle, copied from the
  [quickstart admin bundle](https://storage.googleapis.com/payerbox-public/init-bundle-admin.json)
- `BOX_SECURITY_SMART_PATIENT_COMPARTMENT: http://smartbox.hs/CompartmentDefinition/smart-patient`

{% hint style="danger" %}
Set the variable only when the init bundle carries the CompartmentDefinition. If the URL does not
resolve, Aidbox denies all patient-level access. An empty value does the same.
{% endhint %}

## Step 4 — Add the licenses and verify

Set the real Aidbox licenses, then roll the Aidbox pods to pick them up:

```bash
ADMIN_LIC='eyJhbGciOiJ...'      # license for aidbox-admin
SANDBOX_LIC='eyJhbGciOiJ...'    # license for aidbox-sandbox
kubectl -n payerbox patch secret aidbox-admin-env   --type=merge -p "{\"stringData\":{\"BOX_LICENSE\":\"$ADMIN_LIC\"}}"
kubectl -n payerbox patch secret aidbox-sandbox-env --type=merge -p "{\"stringData\":{\"BOX_LICENSE\":\"$SANDBOX_LIC\"}}"
kubectl -n payerbox rollout restart deploy/aidbox-admin deploy/aidbox-sandbox

kubectl -n payerbox get pods -w
```

Expected — all pods `1/1 Running` (`payerbox-db-1` only with CloudNativePG):

```text
aidbox-admin       1/1 Running
aidbox-sandbox     1/1 Running
fhir-app-portal    1/1 Running
interop            1/1 Running
prior-auth         1/1 Running
payerbox-db-1      1/1 Running
```

Confirm Aidbox booted and the portal answers:

```bash
kubectl -n payerbox logs deploy/aidbox-admin --tail=5     # "Aidbox instance is up and running on: ..."
curl -sI https://aidbox.example.com/health                # 200
curl -sI https://portal.example.com/                      # 200 (allow ~1-2 min for the TLS cert)
```

Then open `https://portal.example.com` (admin) and sign in as `admin` with the `BOX_ADMIN_PASSWORD`
from `aidbox-admin-env`. The developer portal is at `https://portal-sandbox.example.com`.

Before members use the **Data sharing** page, replace the two consent forms, which name a fictional
"Example Health Plan", and fill in [Consent Settings](../fhir-app-portal/consent-settings.md).

## Routing and TLS

The chart creates an `HTTPRoute` for each Aidbox and each portal and attaches it to the Gateway in
`parentRefs`. It does not create the Gateway, and TLS terminates on the Gateway's listeners. If the
Gateway is in another namespace, its listener must admit routes from `payerbox`.

Interop APIs and Prior Auth stay internal: callers reach them through Aidbox.

### Use Ingress instead

Turn the routes off and the ingresses on. With the cert-manager annotation, you need
[cert-manager](https://cert-manager.io/) and a `ClusterIssuer`:

```yaml
aidbox-admin:
  route: { main: { enabled: false } }
  ingress:
    enabled: true
    className: nginx
    annotations: { cert-manager.io/cluster-issuer: letsencrypt }

aidbox-sandbox:
  route: { main: { enabled: false } }
  ingress:
    enabled: true
    className: nginx
    annotations: { cert-manager.io/cluster-issuer: letsencrypt }

fhir-app-portal:
  route:
    portal: { enabled: false }
    dev-portal: { enabled: false }
  ingress: { enabled: true, className: nginx }
  tlsSecretName: fhir-portal-tls
```

### Path prefixes

If your reverse proxy strips a path prefix before forwarding requests to Aidbox, set the
optional `X-Original-URI` header to the URI the client requested. This preserves the public
prefix in status URLs for `$bulk-member-match`, `$provider-member-match`, and `$davinci-data-export`.
For example, a proxy that strips `/gw` can forward this kick-off request to Aidbox:

```http
POST /fhir/Group/$bulk-member-match HTTP/1.1
X-Original-URI: https://payer.example/gw/fhir/Group/$bulk-member-match
```

The response includes `Content-Location: https://payer.example/gw/fhir/Group/$bulk-member-match-status/<task-id>`.
For both member-match operations, also set the header on each status request so the manifest's
download URL keeps the public prefix.

The header accepts an absolute HTTP(S) URI or a path beginning with `/`. For a path-only value,
Interop takes the scheme and host from Aidbox's `BOX_WEB_BASE_URL`. The path must end with the
route Aidbox receives. If the header is absent or unusable, Interop falls back to
`AIDBOX_PUBLIC_URL`, which defaults to `AIDBOX_URL`.

## Troubleshooting

{% hint style="info" %}
**`permission denied to create extension "pg_stat_statements"` in the Aidbox log is harmless.**
It's an optional extension; Aidbox logs the warning and continues to boot. Pre-create it as a
PostgreSQL superuser only if you specifically want it.
{% endhint %}

- **A pod isn't `Running`** — `kubectl -n payerbox describe pod <name>` and `logs <name>`. The most
  common causes are a missing/placeholder `BOX_LICENSE`, a database-credential mismatch (Step 2
  rule 1), or insufficient memory (each Aidbox wants ~1–2 GiB).
- **A hostname does not respond**: run `kubectl -n payerbox get httproute -o yaml`. Each route must be
  `Accepted` by the Gateway. If not, check `parentRefs` and the listener's `allowedRoutes`.
- **Login redirects to the wrong host, or to `example.com`** — the portal builds its URLs from
  `fhir-app-portal.config` at container start. After changing those values, restart the portal:
  `kubectl -n payerbox rollout restart deploy/fhir-app-portal`.
- **OAuth and cross-instance auth** depend on the Aidbox init-bundle being substituted with your
  real hosts. The chart does this automatically at every pod start (no manual step), driven by the
  `aidbox-*.config` values above — so make sure those URLs match your hostnames.

## Upgrade and uninstall

```bash
# upgrade (re-applies values; Aidbox init-bundles re-render on the new pods automatically)
helm upgrade payerbox healthsamurai/payerbox -n payerbox --values values.yaml

# uninstall (leaves the database and Secrets in place)
helm uninstall payerbox -n payerbox
```

### Upgrade from an older chart

Version 0.2.0 moves Aidbox and the applications to `2611` and changes defaults. Before you upgrade:

- **Ingress users:** add the values from [Use Ingress instead](#use-ingress-instead). Aidbox is
  exposed through Gateway API by default.
- **CloudNativePG users:** set `BOX_DB_HOST: payerbox-db-rw` for both Aidbox instances. The default is
  now a placeholder.
- **Restricted egress:** allow `tx.health-samurai.io` and `storage.googleapis.com`.

{% hint style="danger" %}
Charts 0.1.x created `portal-admin`, an administrator of the admin Aidbox with a publicly known
password. The upgrade stops creating this user but does not delete it. Check that you can sign in as
`admin`, then delete it:

```bash
BOX_ROOT_CLIENT_SECRET=$(kubectl -n payerbox get secret aidbox-admin-env \
  -o jsonpath='{.data.BOX_ROOT_CLIENT_SECRET}' | base64 -d)
curl -u "root:$BOX_ROOT_CLIENT_SECRET" -X DELETE https://aidbox.example.com/User/portal-admin
```
{% endhint %}

Other changed defaults are listed in the
[chart README](https://github.com/HealthSamurai/helm-charts/blob/main/payerbox/README.md#upgrading-from-01x).

## Next steps

- [Architecture](architecture.md) — component topology, network, and the authentication chain
- [Maintain](maintain/README.md) — day-2 operations, observability, and upgrades
- [Interop APIs](../interop-apis/README.md) · [Prior Auth (ePA) APIs](../prior-auth/README.md) · [FHIR App Portal](../fhir-app-portal/README.md)
