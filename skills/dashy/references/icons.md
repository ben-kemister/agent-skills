# Dashy Icons

Icons appear on both sections and items via the `icon` field. Choosing the right source matters for looks *and* load performance — every external icon is fetched at page-load time.

## Selection guide

| Need | Use | Example |
|---|---|---|
| Self-hosted service with a logo in a curated set | `hl-<name>` (Homarr dashboard-icons) | `hl-jellyfin`, `hl-grafana` |
| Well-known brand, no Dashy-specific set entry | `si-<slug>` (Simple Icons) | `si-github`, `si-kubernetes` |
| Self-hosted tool, Simple Icons lacks it | `sh-<name>` (selfh.st) | `sh-rustfs`, `sh-bitwarden` |
| Generic UI concept (camera, weather, clock...) | `mdi-<name>` or Font Awesome | `mdi-camera`, `fas fa-cloud-sun` |
| No set has it — use the service's own icon | direct image URL | `https://host.example.net/favicon.png` |
| Nothing better available | `favicon` (auto-resolved) | `favicon` |
| Placeholder / decorative | `generative` or emoji | `generative`, 🚀 |

Conventions worth knowing:

- **Homarr (`hl-`)** is the richest source for homelab apps; names come from https://github.com/homarr-labs/dashboard-icons (SVG preferred, PNG fallback, served via jsDelivr).
- **Simple Icons (`si-`)** slugs live at https://simpleicons.org — brand names only, no generic concepts.
- **selfh.st (`sh-`)** also fetches from jsDelivr; good coverage of smaller self-hosted projects.
- **Font Awesome** identifiers are `category name`, e.g. `fas fa-rocket`, `far fa-bell`, `fab fa-github`. Pro icons need `appConfig.fontAwesomeKey`.
- **Material Design** slugs: https://pictogrammers.com/library/mdi/, prefixed `mdi-`.

## Favicons

`icon: favicon` resolves the item's own favicon automatically. The resolver API is set globally via `appConfig.faviconApi` (default `allesedv`) or per item with `icon: favicon-<api>`:

`local`, `allesedv`, `iconhorse`, `faviconkit`, `besticon`, `mcapi`, `duckduckgo`, `google`, `yandex`, `webmasterapi`

Notes: some APIs are unreliable/offline — if one fails, try another or use the service's icon URL directly (find it via browser dev tools). `local` just fetches `/favicon.ico` with no external service.

## Emoji

Three equivalent forms render the same emoji: literal (`🚀`), shortcode (`':rocket:'`), unicode (`'U+1F680'`). Find shortcodes on Emojipedia or an emoji cheat sheet.

## Generative icons

`icon: generative` produces a deterministic DiceBear-style icon hashed from the service's domain/IP — useful when several similar hosts have no branded icon.

## Local icons (offline / air-gapped)

`hl-`, `si-` and `sh-` icons come from a CDN, so offline Dashy instances need local copies: put files in `user-data/item-icons/` (mount a volume there in Docker/K8s) and reference by filename, optionally with subfolders: `icon: maltrail.png` or `icon: networking/monit.png`.

## Defaults & colour

- `appConfig.defaultIcon` applies to items that set no icon.
- Omit `icon` entirely for no icon.
- `color` tints text + icon (FA/SI/MDI follow it); `iconColor` tints only the icon: `iconColor: '#ffa500'`.

## Performance notes

- Mixing many icon sources increases page-load fetches; consolidate where possible.
- Downscale large icons (128×128 or 64×64 is plenty) — especially URL-based ones.
- Respect each provider's licence/privacy policy for external icons.