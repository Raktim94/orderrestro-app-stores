# OrderRestro app stores

Community app-store packages for [OrderRestro](https://github.com/Raktim94/nodedr-restaurant-pos) (restaurant POS, kitchen display, tables, reservations). All packages pin version `1.50.0`.

| Store | How to get it | Status |
|---|---|---|
| **Runtipi** | Settings > App stores > add `https://github.com/Raktim94/orderrestro-app-stores` | Community store (live) |
| **Umbrel** | App Store > Community App Stores > add `https://github.com/Raktim94/orderrestro-app-stores` | Community store (live) |
| **Portainer** | Settings > App Templates > URL `https://raw.githubusercontent.com/Raktim94/orderrestro-app-stores/main/portainer/templates.json` | Live; also submitted as a source to [Lissy93/portainer-templates#191](https://github.com/Lissy93/portainer-templates/pull/191) |
| **CapRover** | Apps > One-Click Apps > Third party repositories > add `https://raktim94.github.io/one-click-apps` (source: [Raktim94/one-click-apps](https://github.com/Raktim94/one-click-apps)) | Live; not tested on a real CapRover yet. The official store needs 1k+ stars |
| **Dokploy** | Template `orderrestro` once merged | [Dokploy/templates#1523](https://github.com/Dokploy/templates/pull/1523) open |
| **Cosmos Cloud** | Template `OrderRestro` once merged | [azukaar/cosmos-servapps-official#355](https://github.com/azukaar/cosmos-servapps-official/pull/355) open; validator passes, not installed on a real Cosmos |
| **Easypanel** | Template `orderrestro` once merged | [easypanel-io/templates#1767](https://github.com/easypanel-io/templates/pull/1767) open; build passes, not created on a real Easypanel |
| **Coolify** | `coolify/orderrestro.yaml` is ready; Coolify only accepts new templates from projects with 1,000+ GitHub stars | Waiting for the star threshold |
| CasaOS / ZimaOS | Official store PR (separate) | Open on IceWhaleTech/CasaOS-AppStore |
| TrueNAS | Community train, app `orderrestro` ([truenas/apps#6857](https://github.com/truenas/apps/pull/6857)) | Merged |

## Not packaged, and why

- **Cosmos Cloud** and **Easypanel** rename services (`<name>-backend`, `<project>_backend`), so the web image's default `http://backend:4000` does not resolve. Both templates set `BACKEND_URL` instead, which the web image has accepted at runtime since 1.48.1.
- **Unraid**: Community Applications templates describe one container; OrderRestro needs three (web, backend, PostgreSQL).

## What every package leaves out

The in-app updater sidecar (stores handle updates themselves) and the USB-printer device mounts (these need a bare-metal host, so they only exist in the CasaOS/ZimaOS package).

## First run

Open `/signup`. It asks for a one-time setup token: find it in the `backend` container logs (or `state/setup-token` in the app data). Sign-up closes once an owner exists.
