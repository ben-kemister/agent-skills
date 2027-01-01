# Dashy on Kubernetes with Kustomize

A single-level Kustomize directory holds the plain manifests and wraps each Dashy config file in its own ConfigMap. Apply manually with `kubectl apply -k .`, or let GitOps (e.g. Argo CD) sync it. For general Kubernetes/Kustomize guidance beyond this pattern, consult the `kubernetes-specialist` and `kustomize` skills (https://github.com/ben-kemister/k8s-agent-skills.git).

All examples below are sanitised — substitute your own hosts, registry and secrets.

## Directory layout

```
dashy/
├── kustomization.yaml        resource list + ConfigMap generators
├── config/
│   ├── conf.yml              main app config  -> dashy-main-config ConfigMap
│   └── pages/                one file per extra dashboard page
│       ├── devops.yml        -> dashy-page-devops ConfigMap
│       └── infra.yml         -> dashy-page-infra ConfigMap
└── resources/
    ├── dashy-deployment.yaml
    ├── dashy-service.yaml    ClusterIP :8080
    └── dashy-networkpolicy.yaml
```

Labels: every resource carries `app.kubernetes.io/name: dashy`; selectors and the NetworkPolicy key off it. Set the target namespace with the top-level `namespace:` field in `kustomization.yaml`, or leave it to whoever applies the manifests.

## kustomization.yaml

```yaml
---
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - resources/dashy-deployment.yaml
  - resources/dashy-service.yaml
  - resources/dashy-networkpolicy.yaml

# Wrap the Dashy configuration files in ConfigMaps.
#
# The default name-suffix hash is intentionally kept (i.e. no disableNameSuffixHash):
# whenever a config file changes, the generated ConfigMap name changes and Kustomize
# rewrites the volume references in the Deployment, which automatically rolls the pods.
configMapGenerator:
  - name: dashy-main-config
    files:
      - conf.yml=config/conf.yml

  # Each page is mounted at /app/user-data/<filename> and referenced by the
  # top-level 'pages' list in conf.yml.
  - name: dashy-page-infra
    files:
      - infra.yml=config/pages/infra.yml
  - name: dashy-page-devops
    files:
      - devops.yml=config/pages/devops.yml
```

## How config reaches the pod

1. `kustomization.yaml` wraps each YAML file in its own ConfigMap via `configMapGenerator` (shown above).
2. The Deployment mounts each ConfigMap at the exact path Dashy expects, using `subPath` so files land as individual files (not a directory merge):

```yaml
volumes:
  - name: main-config
    configMap:
      name: dashy-main-config
volumeMounts:
  - name: main-config
    mountPath: /app/user-data/conf.yml
    subPath: conf.yml
```

Sub-page files mount the same way, at `/app/user-data/<filename>` — flat, because Dashy requires sub-pages directly in `user-data/`.

3. **Hash-driven rollouts.** Keep Kustomize's default name-suffix hash (never set `disableNameSuffixHash`, never add `checksum/` annotations). When a config file changes, the generated ConfigMap *name* changes (`dashy-main-config-<hash>`), Kustomize rewrites the Deployment's volume references, the pod spec changes, and the pods roll automatically. This matters because `subPath` mounts do **not** update in place — without the rename trick, new config would never reach a running pod.

Corollaries:

- A config-only change rolls the Deployment; no manual restart needed after apply/sync.
- To force a rollout with *no* config change (e.g. an env var tweak outside the hash), use `kubectl rollout restart deployment/dashy -n <ns>` or patch something that changes the pod spec.
- Env var changes on the Deployment itself roll pods via the normal spec-diff path.

## Adding a new dashboard page — the four-point checklist

A new page only works when **all four** edits exist and agree on the filename:

1. **Create the file**: `config/pages/<name>.yml` with its own `pageInfo` + `sections`.
2. **Register it** in the main `conf.yml` top-level `pages:` list (filename only, no path prefix):

```yaml
pages:
  - name: My New Page
    path: '<name>.yml'
```

3. **Generate the ConfigMap** in `kustomization.yaml`:

```yaml
  - name: dashy-page-<name>
    files:
      - <name>.yml=config/pages/<name>.yml
```

4. **Mount it** in `resources/dashy-deployment.yaml` — both a volume and a matching volumeMount:

```yaml
volumes:
  - name: <name>-yml
    configMap:
      name: dashy-page-<name>
volumeMounts:
  - name: <name>-yml
    mountPath: /app/user-data/<name>.yml
    subPath: <name>.yml
```

Consistency rules: the `pages:` path, the generator's key, the volume's ConfigMap name and the mount's filename must all reference the same `<name>.yml`. The Deployment's volume list is static YAML — there's no automatic discovery, so a missing entry is a silent failure (page absent from nav; file missing inside the container).

## Exposing Dashy off-cluster

How traffic reaches Dashy from outside the cluster depends on the platform. Pick the resource the target cluster actually provides:

| Platform / pattern | Resource | TLS notes |
|---|---|---|
| Vanilla Kubernetes with an ingress controller | `Ingress` | cert-manager can automate certs **if installed**; otherwise certs come from the platform or an upstream LB |
| OpenShift | `Route` | The platform handles edge TLS (re-encrypt/passthrough per Route config); no Ingress or cert-manager needed |
| Gateway API clusters | `HTTPRoute` bound to a `Gateway` | TLS typically terminates at the Gateway; certificate automation depends on the implementation |
| Simple / bare clusters | `LoadBalancer` or `NodePort` Service | TLS handled by whatever sits in front, or not at all internally |

Example Ingress (sanitised) — use it only when the cluster runs an ingress controller:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: dashy
  annotations:
    kubernetes.io/description: "Ingress routing dashy.example.net to the Dashy dashboard"
    # Only add this when cert-manager is installed in the cluster:
    # cert-manager.io/cluster-issuer: cert-manager-production
  labels:
    app.kubernetes.io/name: dashy
spec:
  rules:
    - host: dashy.example.net
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: dashy
                port:
                  number: 8080
  tls:
    - secretName: dashy-tls
      hosts:
        - dashy.example.net
```

**Don't assume cert-manager exists.** Before adding `cert-manager.io/cluster-issuer` annotations or `tls:` blocks that expect automatic certificates, check whether the cluster has cert-manager (or an equivalent issuer). If it doesn't, certificate provisioning happens elsewhere — platform-managed TLS, an upstream load balancer, or manual Secret creation — and the manifest should not reference issuers that don't exist.

## Upgrading the Dashy image

1. Check releases: https://dashy.to/updates (and the GitHub releases page).
2. Bump the tag on the single pinned line in `resources/dashy-deployment.yaml` (often via an internal registry proxy — keep the proxy prefix if used, e.g. `registry.example.net/docker_proxy/lissy93/dashy:<tag>`).
3. Render/verify (see checklist below), then apply or let GitOps sync; watch the rollout (`kubectl get pods -l app.kubernetes.io/name=dashy -n <ns> -w`).
4. Breaking changes are rare but check release notes for config schema shifts before bumping across major versions.

## Server environment variables

Set on the container (Deployment `env`), read before conf.yml loads. All optional:

| Variable | Purpose |
|---|---|
| `PORT` | Listen port (Docker default 8080) |
| `USER_DATA_DIR` | Config directory (default `user-data`) |
| `BACKUP_DIR` / `DISABLE_CONFIG_BACKUPS` | Config backup location / opt-out |
| `ENABLE_HTTP_AUTH` | Require conf.yml users on all server endpoints |
| `BASIC_AUTH_USERNAME` / `BASIC_AUTH_PASSWORD` | Static login protecting server endpoints |
| `DISABLE_PROXY_ENDPOINTS` | Turn off status-check, ping-check and CORS-proxy endpoints |
| `ENABLE_API` / `API_TOKEN` | REST API + bearer token |
| `SSL_PRIV_KEY_PATH` / `SSL_PUB_KEY_PATH` / `SSL_PORT` / `REDIRECT_HTTPS` | Built-in TLS options |
| `DASHY_*` | Runtime placeholders substituted into widget options (with `useProxy`) and `statusCheckHeaders` values |

`VITE_APP_*` vars are build-time only — they do nothing in a published image.

## NetworkPolicy notes

A typical policy allows ingress **only** from trusted namespaces (e.g. the ingress controller's) on port 8080, with `policyTypes: [Ingress]`. Consequences worth remembering:

- Status checks and widget proxying are **outbound** from the Dashy pod — an Ingress-only policy doesn't block them. If they fail, suspect the target (cert, auth, codes), not the policy.
- If you later add `Egress` policyTypes, allow DNS + the service subnets/ports Dashy must reach, or every status check and proxied widget will break.
- Reachability for *browsers* comes through the cluster's exposure path (Ingress/Route/HTTPRoute/LB), not pod-to-pod — make sure that path's source namespaces are allowed by the policy.

## Verification checklist (no cluster required)

After editing config or manifests:

1. **Parse every touched YAML file** — a syntax error anywhere breaks `kubectl kustomize`/apply later:
   `python -c "import yaml,sys; [yaml.safe_load(open(p)) for p in sys.argv[1:]]" file1.yml file2.yaml`
   (or any YAML parser available locally).
2. **Render check** if kubectl exists: `kubectl kustomize .` — confirms Kustomize resolves and generators produce the expected names.
3. **Grep the rendered output** for the new/changed ConfigMap name and confirm the Deployment's volumes/volumeMounts reference it consistently.
4. Confirm each page file listed in `pages:` has a matching generator + volume + mount (see the four-point checklist).

With cluster access (optional): apply, then `kubectl get pods,cm -l app.kubernetes.io/name=dashy -n <ns>` and check pod logs for config load errors.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| New page missing from nav | One of the four wiring points absent; compare filenames character-for-character |
| Page loads but sections empty | Malformed `sections:` in the page file (parse-check it); sub-pages support only `pageInfo`/`sections`/`appConfig` |
| Config edit didn't take effect | Pod didn't roll: check the ConfigMap name hash changed in the rendered manifest; remember `subPath` mounts don't update in place |
| Status dot red for a healthy service | Self-signed cert → `statusCheckAllowInsecure`; non-2xx answer → `statusCheckAcceptCodes`; wrong endpoint → `statusCheckUrl`; auth needed → `statusCheckHeaders` (use a `DASHY_` placeholder) |
| Widget shows CORS error | Set `useProxy: true` on the widget, or add CORS headers on the target service |
| Widget secret placeholder sent literally | `DASHY_*` substitution requires `useProxy: true` and a real env var on the container |
| Image pull errors after bump | Tag typo, or the registry proxy path changed; verify with `kubectl describe pod` events |
| Dashboard unreachable from outside | Check the cluster's exposure resource (Ingress/Route/HTTPRoute/LB) exists, its backend points at `service/dashy:8080`, and the NetworkPolicy allows the controller/proxy namespace; TLS issues may mean cert automation isn't available on this cluster |