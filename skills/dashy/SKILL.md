---
name: dashy
description: Configure and maintain the Dashy self-hosted personal dashboard - editing its YAML configuration (conf.yml, pages, sections, items, widgets, icons, status checks) and deploying or updating it on Kubernetes with Kustomize. Use this skill whenever the user mentions Dashy or conf.yml, asks to add, remove or reorganise dashboard links, pages, sections or widgets, debug status indicators, icons or widgets, bump the Dashy image version, or change its ConfigMap wiring, exposure route or NetworkPolicy - even when they only say "my dashboard" and the working files are Dashy config.
---

# Dashy — Configuration & Deployment

Dashy is a self-hosted personal dashboard driven entirely by YAML configuration. Its container reads `/app/user-data/conf.yml` on startup, and additional "pages" are sibling YAML files registered in the top-level `pages:` list. This skill covers editing that configuration safely and maintaining its Kubernetes/Kustomize deployment.

## When this skill applies

- Editing any Dashy config file (`conf.yml`, or page files in the repo's `config/pages/` directory)
- Adding, removing, renaming or reorganising links, sections, pages, widgets or nav links
- Debugging status indicators, icons, or misbehaving widgets
- Maintaining the Kubernetes deployment: ConfigMap wiring, image version bumps, exposure routes, NetworkPolicy

## Mental model

- **Everything is YAML.** Structure is `pageInfo` (branding), `pages[]` (extra pages), `appConfig` (app behaviour), `sections[]` (each with `items`, `widgets`, `displayData`, `icon`).
- **Config edits are live after a browser refresh.** A container restart is only needed for `auth` changes, `preventWriteToDisk`, or environment variable changes. This makes the YAML-in-Git workflow fast: edit, commit, sync.
- **Pages are flat files.** A sub-page's path in `pages:` is just its filename (e.g. `infra.yml`) because Dashy expects sub-page files directly inside `/app/user-data/`, never in subfolders. Remote URLs are also allowed as page paths.
- **Sub-pages inherit selectively.** They support `pageInfo`, `sections` and `appConfig` (merged over the main config), but `appConfig.auth` and `pages` always come from the main `conf.yml`.
- **Server behaviour lives in env vars**, not YAML: `PORT`, `USER_DATA_DIR`, `ENABLE_HTTP_AUTH`, `DISABLE_PROXY_ENDPOINTS`, `ENABLE_API`/`API_TOKEN`, SSL paths. See `references/deployment-kustomize.md`.

## Where things go

| Change | File / mechanism |
|---|---|
| Default dashboard content | main `conf.yml` (`sections:`) |
| A new tabbed page | new file in `config/pages/` + entry in `pages:` of `conf.yml` + Kustomize wiring (see checklist below) |
| Nav bar links | `pageInfo.navLinks` (max 6; per page) |
| Title, description, favicon, footer colour | `pageInfo` (per page; values swap as you navigate) |
| Theme, layout, icon size, status checks globally | `appConfig` in main `conf.yml` |
| Server port / auth enforcement / API access | container env vars on the Deployment |

## Deployment on Kubernetes (Kustomize)

The reference pattern is a **single-level Kustomize directory**: a `kustomization.yaml` listing plain manifests from `resources/` and wrapping each Dashy config file in its own ConfigMap. Apply with `kubectl apply -k .`, or let GitOps sync it. Full walkthrough, wiring checklist, exposure options and troubleshooting live in `references/deployment-kustomize.md`; the key facts:

- Each config file becomes its own `configMapGenerator` entry (`dashy-main-config`, `dashy-page-<name>`), mounted into `/app/user-data/` via `subPath`.
- **The name-suffix hash is the rollout mechanism.** Keep `disableNameSuffixHash` off and add no checksum annotations: editing a config file changes the generated ConfigMap name, Kustomize rewrites the Deployment's volume references, and the pods roll automatically. Because mounts use `subPath`, in-place ConfigMap updates would *not* reach running pods — the rename is what makes config changes take effect.
- Adding any new config file requires **four coordinated edits**: the file itself, the `pages:` list (if it's a page), a `configMapGenerator` entry, and a volume + volumeMount in the Deployment. Miss one and the content silently fails to appear.
- The image tag is pinned in the Deployment manifest (often via an internal registry proxy). Upgrades = bump that one tag; check https://dashy.to/updates for releases.
- **Exposing Dashy off-cluster varies by platform.** An Ingress is the common default, but a cluster may instead use an OpenShift `Route`, Gateway API `HTTPRoute`, or a LoadBalancer/NodePort Service. Adapt the exposure resource to whatever the target cluster provides — see `references/deployment-kustomize.md`.
- **Don't assume cert-manager is installed.** Certificate automation (e.g. `cert-manager.io/cluster-issuer` annotations) only works where cert-manager (or an equivalent) exists; otherwise TLS is terminated by the platform, an upstream load balancer, or provisioned manually. Verify before adding cert-specific annotations.
- For deeper Kubernetes or Kustomize guidance — workload hardening, resource limits, RBAC, NetworkPolicy patterns, Kustomize fundamentals — consult the **`kubernetes-specialist`** and **`kustomize`** skills (from https://github.com/ben-kemister/k8s-agent-skills.git) when they are installed in the environment.

## Safe editing workflow

1. **Read first.** Open the target file and at least one sibling (page or section) to learn the local conventions: comment headers, quoting style, key order, indentation, `displayData` shape.
2. **Decide placement.** Default view content goes in `conf.yml`; anything that deserves its own tab gets a page file. Within a file, put new content in the section whose theme matches — or create a sibling section nearby if nothing fits.
3. **Make the minimal diff.** Change only what was asked. Preserve comments, blank lines, quoting and key ordering; never reformat untouched regions. This keeps review diffs readable and avoids accidental semantic drift.
4. **Copy, don't invent, structure.** For a new section or item, mirror the `displayData` block and field order used by siblings so the dashboard stays visually consistent.
5. **Never invent values.** Don't guess URLs, API keys, or descriptions — ask the user, or reuse an existing entry for the same service. Icon slugs can be *derived* by convention (e.g. `hl-<service>`), but say plainly that they're unverified when you can't check.
6. **Validate before finishing.** Parse every touched YAML file (e.g. `python -c "import yaml,sys; yaml.safe_load(open(sys.argv[1]))" <file>`, or an equivalent parser available in the environment). If `kubectl` happens to be installed, also run `kubectl kustomize .` as a bonus render check — but never assume it exists.
7. **Report clearly.** Summarise which files changed, what was added/removed where, and anything you noticed but didn't touch (stale entries, plaintext secrets, typos in titles).

## Organising sections and items

- Group items by domain or audience the way the file already does (Monitoring, Media, Smart Home...). Don't mix unrelated services into one section just because it's convenient.
- A new section belongs next to its related sections in the list; match the icon family convention in use (`fas fa-*`, `mdi-*`, ...).
- Item titles are the service's own product name; descriptions are one short phrase; `target: newtab` is the common default — follow whatever the file already uses.
- Use `subItems` only for genuinely nested groups (e.g. several environments of one tool), and `collapsed: true` in `displayData` for long or rarely-used sections.
- Keep `pages:` entries ordered sensibly (main config first is typical); page names are what users see in the nav, so make them human-readable.

## Icons at a glance

| Syntax | Source | Example |
|---|---|---|
| `hl-<name>` | Homarr dashboard-icons (best for self-hosted apps) | `hl-jellyfin` |
| `si-<slug>` | Simple Icons brand set | `si-github` |
| `sh-<name>` | selfh.st icon set | `sh-rustfs` |
| `mdi-<name>` | Material Design icons | `mdi-camera` |
| `fas`/`far`/`fab fa-<name>` | Font Awesome (category + name) | `fas fa-rocket` |
| `favicon` | auto-fetched from the item's URL | `favicon` |
| `<emoji>` / `:shortcode:` / `U+XXXX` | emoji | 🚀 |
| `generative` | deterministic generated icon | `generative` |
| full image URL | any reachable PNG/JPG/SVG | `https://host/icon.png` |
| `<file>.png` | local file in `user-data/item-icons/` | `maltrail.png` |

Prefer `hl-` for self-hosted services, fall back to `si-`/`sh-`, and use a direct URL when no set has the service. Details, favicon APIs and offline considerations: `references/icons.md`.

## Status checks (health dots)

Global enablement is `appConfig.statusCheck: true` (or `pingCheckEnabled: true` for ICMP), overridable per item with `statusCheck:`/`pingCheckEnabled:`. Checks are issued **server-side from the Dashy container**, so an Ingress-only NetworkPolicy never blocks them; failures usually mean cert, auth or status-code issues on the target:

| Symptom | Fix on the item |
|---|---|
| Self-signed / invalid certificate | `statusCheckAllowInsecure: true` |
| Service answers non-2xx but is healthy | `statusCheckAcceptCodes: '401'` (comma-separated) |
| Main URL redirects or needs a health path | `statusCheckUrl: <health-endpoint>` |
| Endpoint requires an auth header | `statusCheckHeaders: { Authorization: DASHY_MY_TOKEN }` |

Full knob list (intervals, ping params, accessibility shapes): `references/config-schema.md`.

## Secrets and sensitive data

- Config YAML is stored and served in plaintext — treat any literal `apiKey`, `token`, or password value you find as an exposure. When you notice one, **mention it to the user and offer to migrate it**; never silently rewrite or copy secrets anywhere.
- Dashy substitutes env-var *names* at runtime for two specific cases: widget options (works only with `useProxy: true`) and `statusCheckHeaders` values. Write the placeholder name (e.g. `apiKey: DASHY_WEATHER_TOKEN`) and set the real value as a `DASHY_`-prefixed env var on the Deployment.
- Only `DASHY_`/`VITE_APP_`/`VUE_APP_` prefixed vars are eligible for substitution; other env vars are never exposed into config values.
- When adding anything secret-shaped to a file, add a comment marking it as required-env, and remind the user where the value should live (env var / Secret), not in git.

## References & official docs

Read on demand — don't load everything upfront:

- `references/config-schema.md` — condensed field tables for every config level (pageInfo, appConfig, sections, items, displayData, widgets wrapper)
- `references/icons.md` — icon sources, favicon APIs, local icons
- `references/deployment-kustomize.md` — the single-level Kustomize layout, four-point wiring checklist, off-cluster exposure options, image upgrades, verification and troubleshooting
- **`kubernetes-specialist`** and **`kustomize`** skills (https://github.com/ben-kemister/k8s-agent-skills.git) — deeper Kubernetes/Kustomize deployment guidance; load them when the task goes beyond Dashy-specific config

Official docs (authoritative, always freshest):

- Config reference: https://dashy.to/docs/configuring/
- Pages & sections: https://dashy.to/docs/pages-and-sections/
- Widgets catalogue: https://dashy.to/docs/widgets/ — **widget types and their options change between releases; always check the live docs before adding a widget you haven't seen in this repo's config**
- Status indicators: https://dashy.to/docs/status-indicators/
- Management (env vars, backups, updates): https://dashy.to/docs/management/