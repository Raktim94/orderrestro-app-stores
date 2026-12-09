# OrderRestro app stores

Community app-store packages for [OrderRestro](https://github.com/Raktim94/nodedr-restaurant-pos) (restaurant POS, kitchen display, tables, reservations). All packages pin version `1.49.0`.

| Store | How to get it | Status |
|---|---|---|
| **Runtipi** | Settings > App stores > add `https://github.com/Raktim94/orderrestro-app-stores` | Community store (live) |
| **Umbrel** | App Store > Community App Stores > add `https://github.com/Raktim94/orderrestro-app-stores` | Community store (live) |
| **Portainer** | Settings > App Templates > URL `https://raw.githubusercontent.com/Raktim94/orderrestro-app-stores/main/portainer/templates.json` | Live; also submitted as a source to [Lissy93/portainer-templates#191](https://github.com/Lissy93/portainer-templates/pull/191) |
| **Dokploy** | Template `orderrestro` once merged | [Dokploy/templates#1523](https://github.com/Dokploy/templates/pull/1523) open |
| **Coolify** | `coolify/orderrestro.yaml` is ready; Coolify only accepts new templates from projects with 1,000+ GitHub stars | Waiting for the star threshold |
| CasaOS / ZimaOS | Official store PR (separate) | Open on IceWhaleTech/CasaOS-AppStore |
| TrueNAS | Community train, app `orderrestro` ([truenas/apps#6857](https://github.com/truenas/apps/pull/6857)) | Merged |

## Not packaged, and why

- **CapRover** and **Cosmos Cloud**: the web image has its backend address (`http://backend:4000`) baked in at build time. Both platforms rename services/containers (`srv-captain--<app>`, `<name>-backend`), so `backend` does not resolve and the stack can't be wired up without changing the image.
- **Unraid**: Community Applications templates describe one container; OrderRestro needs three (web, backend, PostgreSQL).

## What every package leaves out

The in-app updater sidecar (stores handle updates themselves) and the USB-printer device mounts (these need a bare-metal host, so they only exist in the CasaOS/ZimaOS package).

## First run

Open `/signup`. It asks for a one-time setup token: find it in the `backend` container logs (or `state/setup-token` in the app data). Sign-up closes once an owner exists.
