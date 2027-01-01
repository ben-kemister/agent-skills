# Dashy Config Schema (condensed)

Field reference for `/app/user-data/conf.yml` and page files. All fields are optional unless marked **Required**. This is a condensed version of https://dashy.to/docs/configuring/ — when in doubt, or for rarely-used options, consult the live docs.

## Top-level fields

| Field | Type | Required | Purpose |
|---|---|---|---|
| `pageInfo` | object | – | Branding: title, description, nav links, footer |
| `pages` | array | – | Extra page config files (multi-page dashboards) |
| `appConfig` | object | – | Application-wide behaviour, theme, checks |
| `sections` | array | Yes | The dashboard content: sections of items/widgets |

## `pageInfo`

| Field | Type | Notes |
|---|---|---|
| `title` | string | **Required.** Header title + browser tab text |
| `description` | string | Subtitle under the title |
| `navLinks` | array | Max 6 links in the nav bar; each needs `title` + `path`, optional `target` (`newtab`/`sametab`/`newwindow`/`top`/`parent`) |
| `footer` | string | Footer text; inline HTML allowed (sanitised) |
| `logo` | string | Path or URL to header image |
| `favicon` | string | Absolute, root-relative, or `data:` URI |
| `color` | string | Any CSS colour; tints mobile browser chrome |

## `pages[]`

| Field | Type | Notes |
|---|---|---|
| `name` | string | **Required.** Unique; shown in the nav |
| `path` | string | **Required.** Filename only for local sub-pages (they must sit directly in `/app/user-data/`), or a full URL for remote pages |
| `displayData` | object | Optional; same show/hide options as items |

Sub-page rules: sub-pages support `pageInfo`, `sections` and `appConfig` (merged over main); `appConfig.auth` and `pages` always come from the main config. URLs follow `/<view>/<page>/<section>` with names slugified to lowercase-dashes (`main` is the reserved id for the root config).

## `appConfig` — grouped

### Appearance & layout

| Field | Type | Default / values |
|---|---|---|
| `theme` | string | First-load theme name (e.g. `one-dark`) |
| `dayTheme` / `nightTheme` | string | Override `theme` per OS light/dark mode |
| `layout` | enum | `auto` (responsive grid), `horizontal`, `vertical`, `masonry` |
| `colCount` | number | 1–8; forces column count (overrides responsive default) |
| `contentMaxWidth` | string/number | Max width of the sections area |
| `iconSize` | enum | `small` / `medium` / `large` |
| `startingView` | enum | `home` / `minimal` / `workspace` (legacy `default` = `home`) |
| `backgroundImg` | string | Path or URL; slows initial load |
| `language` | string | ISO 639-1 code, e.g. `en` |

### Status & ping checks

| Field | Type | Notes |
|---|---|---|
| `statusCheck` | boolean | `false`. Master switch for HTTP status dots |
| `statusCheckInterval` | number | Seconds between polls; `0` = check on page load only; max 300; <10 hurts performance |
| `pingCheckEnabled` | boolean | `false`. Master switch for ICMP pings |
| `pingCheckInterval` | number | Min 5s when non-zero |
| `pingCheckCount` | number | Packets per check; max 5; `0` → 3 |
| `pingCheckTimeout` | number | ms; limited to 1000 ms per packet |
| `statusCheckAccessibility` / `pingCheckAccessibility` | boolean | Use shapes instead of colours for color-blind users |

### Search

| Field | Type | Notes |
|---|---|---|
| `webSearch.disableWebSearch` | boolean | Hides the search bar behaviour |
| `webSearch.searchEngine` | string | Built-in key or `custom` |
| `webSearch.customSearchEngine` | string | URL with query string; requires `searchEngine: custom` |
| `webSearch.openingMethod` | string | `newtab` / `sametab` / `workspace` |
| `webSearch.searchBangs` | object | Bang → engine key or URL template |
| `webSearch.openUrlsDirectly` | boolean | Open URL-looking queries directly |

### Component visibility

| Field | Type | Notes |
|---|---|---|
| `hideComponents.hideHeading` | boolean | Hide title/subtitle |
| `hideComponents.hideNav` | boolean | Hide nav menu |
| `hideComponents.hideSearch` | boolean | Hide search bar |
| `hideComponents.hideSettings` | boolean | Collapse settings menu initially |

### Auth (summary)

| Field | Notes |
|---|---|
| `auth.users[]` | `{ user, hash }` (SHA-256) or `{ user, password: VITE_APP_... }`; `type: admin` grants config-write rights. Client-side only — not for security-critical use |
| `auth.enableOidc` + `auth.oidc` | OIDC via `clientId` + `endpoint`; optional `adminRole`, `scope`, `showLoginPage`, etc. |
| `auth.enableKeycloak` + `auth.keycloak` | `serverUrl`, `realm`, `clientId`; optional `adminRole`/`adminGroup`/`idpHint` |
| `auth.enableHeaderAuth` + `auth.headerAuth` | Reverse-proxy auth: `userHeader` + `proxyWhitelist` (required) |
| `auth.enableGuestAccess` | Read-only unauthenticated access; requires users/OIDC/Keycloak configured |
| `auth.logoutRedirectUrl` | Where to send users after logout |

Full auth docs: https://dashy.to/docs/authentication/

### Write protection & misc

| Field | Type | Notes |
|---|---|---|
| `preventWriteToDisk` | boolean | Blocks UI config saves to disk (restart required) |
| `preventLocalSave` | boolean | Blocks browser-local saves |
| `disableConfiguration` | boolean | No UI config viewing/editing for anyone |
| `disableConfigurationForNonAdmin` | boolean | Admin-only UI config |
| `defaultOpeningMethod` | enum | Item default: `newtab`/`sametab`/`modal`/`workspace`/`clipboard`/`newwindow`/`top`/`parent` |
| `defaultIcon` | string | Icon for items with no icon set |
| `faviconApi` | enum | Favicon resolver when using `icon: favicon`; `local` avoids external APIs |
| `enableFontAwesome` / `enableMaterialDesignIcons` | boolean | Force icon-set loading on/off; default loads only when needed |
| `fontAwesomeKey` | string | FA Pro kit key (10-char) |
| `widgetsAlwaysUseProxy` | boolean | Force all widgets through the CORS proxy (may break some) |
| `disableSmartSort` | boolean | Disables open-count tracking and all dynamic `sortBy` |
| `enableServiceWorker` | boolean | Offline caching; can cache stale content |
| `showSplashScreen` / `enableErrorReporting` / `sentryDsn` | – | UX and telemetry knobs |

## `section`

| Field | Type | Required | Notes |
|---|---|---|---|
| `name` | string | Yes | Section title |
| `icon` | string | – | Any supported icon syntax |
| `items` | array | – | ≥1 item **or** ≥1 widget required |
| `widgets` | array | – | Widget list (see below) |
| `displayData` | object | – | Section display overrides |

## `item`

### Identity & appearance

| Field | Notes |
|---|---|
| `title` | **Required.** Display text |
| `description` | Tooltip / large-tile text |
| `url` | Click destination (include protocol!) |
| `localUrl` + `localUrlTimeout` (300–5000 ms) + `localUrlCheckInterval` (s, 0 = load/focus only) | LAN alternative preferred when reachable from the browser |
| `icon`, `color`, `iconColor`, `backgroundColor` | Visual overrides; colors override theme |
| `provider` | Shown in tooltip; useful for hosted services |
| `subItems` | Nested mini-icons; support `title`, `url`, `icon`, `target`, `color`, `backgroundColor` |

### Behaviour

| Field | Notes |
|---|---|
| `target` | Per-item open method; defaults to `appConfig.defaultOpeningMethod` |
| `hotkey` | 0–9 numeric shortcut |
| `alias` | Lowercase word that redirects `/<alias>` on the dashboard to this URL |
| `tags` | Search keywords |
| `rel` | Link `rel` attribute; defaults `noopener noreferrer` |

### Status check (HTTP)

| Field | Notes |
|---|---|
| `statusCheck` | Overrides global; `false` disables for this item |
| `statusCheckUrl` | Alternative endpoint to probe |
| `statusCheckInterval` | Per-item seconds; max 300 |
| `statusCheckHeaders` | `{ Header-Name: value }`; values starting `DASHY_` are substituted server-side |
| `statusCheckAllowInsecure` | Accept self-signed/invalid certs for this item only |
| `statusCheckAcceptCodes` | e.g. `'301'` or `'403,418'` — non-2xx codes treated as healthy |
| `statusCheckMaxRedirects` | Default 5 |

### Ping check (ICMP)

| Field | Notes |
|---|---|
| `pingCheckEnabled`, `pingCheckHost`, `pingCheckInterval`, `pingCheckCount`, `pingCheckTimeout` | Same override semantics as the global `appConfig.ping*` values; host defaults to the URL's hostname |

## `displayData` (shared by sections and items)

| Field | Applies to | Notes |
|---|---|---|
| `sortBy` | section | `default` (config order), `most-used`, `last-used`, `alphabetical`, `reverse-alphabetical`, `provider`, `provider-reverse`, `item-id`, `item-id-reverse`, `random` |
| `collapsed` | section | Start collapsed; good for long/rare sections |
| `cutToHeight` | section | Match section height to content instead of filling space |
| `rows` / `cols` | section | 1–5 footprint in the `auto` layout; ignored by `masonry` rows |
| `itemSize` | section | `small`/`medium`/`large`; overrides UI setting |
| `sectionLayout` | section | `auto` (flex) or `grid`; setting itemCountX/Y implies grid |
| `itemCountX` / `itemCountY` | section | 1–12 fixed grid dimensions |
| `color` / `customStyles` | section | Accent colour / raw CSS for the section |
| `hideForUsers` / `showForUsers` | both | Username lists (client-side auth users) |
| `hideForGuests` | both | Hide from unauthenticated guests |
| `hideForGroups` / `showForGroups` / `hideForRoles` / `showForRoles` | both | SSO group/role gates (Keycloak/OIDC with groups/roles claims); works on pages too |
| `hideFromWorkspace` | both | Hide from workspace sidebar |
| `hideFromHomepage` | item | Hidden from home/minimal views until matched by search |

## `widgets` wrapper fields

Every widget entry supports:

| Field | Notes |
|---|---|
| `type` | **Required.** Widget id, e.g. `clock`, `weather`, `public-ip`, `joke`, `customapi`, `pi-hole-stats` |
| `options` | Widget-specific; some options required per widget |
| `updateInterval` | Seconds (2–7200); continuous updates |
| `useProxy` | Route through Dashy's CORS proxy; **required for `DASHY_*` secret substitution and `allowInsecure`** |
| `allowInsecure` | Skip TLS verification on proxied requests (self-signed targets) |
| `timeout` | ms; default 50000 |
| `ignoreErrors` | Suppress the UI error message |
| `label` | Distinguishes multiple widgets of the same type in one section |

Widget catalogue and per-widget options: https://dashy.to/docs/widgets/ (check live docs — they change between releases).

## Minimal working example (sanitised)

```yaml
appConfig:
  theme: one-dark
  layout: auto
  statusCheck: true
  statusCheckInterval: 120
  defaultOpeningMethod: newtab
pageInfo:
  title: My Dashboard
  description: Home server links
pages:
  - name: Infrastructure
    path: 'infra.yml'
sections:
  - name: Media
    icon: fas fa-tv
    displayData:
      sortBy: default
      rows: 1
      cols: 1
      collapsed: false
      hideForGuests: false
    items:
      - title: Jellyfin
        description: 'Media player for our videos'
        icon: hl-jellyfin
        url: https://jellyfin.lab.example.net/
        target: newtab
        statusCheckUrl: https://jellyfin.lab.example.net/
  - name: Utilities
    icon: fas fa-screwdriver-wrench
    displayData:
      sortBy: most-used
      rows: 1
      cols: 1
      collapsed: false
      hideForGuests: false
    widgets:
      - type: clock
        options:
          timeZone: Australia/Sydney
          format: en-AU
```

## Validation aids

- JSON schema (editor auto-complete/validation): `https://raw.githubusercontent.com/Lissy93/dashy/master/src/utils/config/ConfigSchema.json`, also served by a running instance at `/schema.json`
- Repo check (if you have the Dashy source): `yarn validate-config`
- In a running instance: Config menu → export/validate/backup the config from the UI