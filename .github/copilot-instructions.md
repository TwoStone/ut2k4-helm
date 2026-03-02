# Project Guidelines

## Architecture
This is a **Helm chart** for deploying a [Unreal Tournament 2004 dedicated server](https://hub.docker.com/r/lacledeslan/gamesvr-ut2004) (`lacledeslan/gamesvr-ut2004`) to Kubernetes.

### Key Components
- **Root directory** is the Helm chart itself (`Chart.yaml`, `values.yaml`, `templates/`)
- The Docker image WORKDIR is `/app/System/` — the `ucc-bin` binary runs from there
- UT2004 uses **UDP** for game traffic (7777) and queries (7778), and **TCP** for the web admin (8075)
- `Recreate` deployment strategy — game servers must not run duplicate instances on the same ports

### Network Architecture
- **AWS NLB (LoadBalancer)** — exposes UDP game/query ports to the internet; annotated for `nlb` type
- **ClusterIP service** (`*-web`) — internal backend for the UT2004 web admin (TCP 8075)
- **Ingress** — routes HTTP traffic to the web admin ClusterIP service
- Both the web admin service and Ingress are conditional on `webAdmin.enabled`

### Template Structure
- [templates/_helpers.tpl](templates/_helpers.tpl) — naming and label helpers
- [templates/deployment.yaml](templates/deployment.yaml) — main game server pod
- [templates/service.yaml](templates/service.yaml) — NLB service (UDP) + ClusterIP service for web admin (TCP)
- [templates/ingress.yaml](templates/ingress.yaml) — Ingress for web admin interface
- [templates/pvc.yaml](templates/pvc.yaml) — optional persistent volume for server data
- [templates/NOTES.txt](templates/NOTES.txt) — post-install connection instructions

## Build and Test
```bash
# Lint the chart
helm lint .

# Render templates locally (dry run)
helm template test-release .

# Install to a cluster
helm install ut2004 . --namespace gaming --create-namespace

# Upgrade with custom values
helm upgrade ut2004 . --set server.map=CTF-FaceClassic --set server.gameType=XGame.xCTFGame
```

## Project Conventions
- All UT2004 game types use `?key=value` URL-style parameter chaining in the server command line (see `args` in deployment.yaml)
- The query port is always `gamePort + 1` (7777 → 7778)
- The image runs as non-root user `UT2004` — do not add `securityContext.runAsUser: 0`
- Values use camelCase (`gameType`, `maxPlayers`, `extraArgs`)
- Service defaults to `LoadBalancer` with AWS NLB annotations for UDP game traffic
- Web admin uses a separate ClusterIP service fronted by an Ingress

## Integration Points
- **Docker image**: `lacledeslan/gamesvr-ut2004` from Docker Hub (also on GHCR as `ghcr.io/lacledeslan/gamesvr-ut2004`)
- **UT2004 game types**: `XGame.xDeathMatch`, `XGame.xTeamGame`, `XGame.xCTFGame`, `Onslaught.ONSOnslaughtGame`, `XGame.xDoubleDom`, `XGame.xBombingRun`
- Master server uplink is disabled in this image
- Web admin (TCP 8075) is optional and exposed via Ingress when `webAdmin.enabled: true`
