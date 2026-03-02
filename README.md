# ut2k4-helm

Helm chart for deploying an [Unreal Tournament 2004](https://hub.docker.com/r/lacledeslan/gamesvr-ut2004) dedicated server to Kubernetes.

## Quick Start

```bash
helm install ut2004 . --namespace gaming --create-namespace
```

## Configuration

See [values.yaml](values.yaml) for all configurable options. Key settings:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `server.map` | `DM-Rankin` | Starting map |
| `server.gameType` | `XGame.xDeathMatch` | Game mode class |
| `server.maxPlayers` | `16` | Max player count |
| `server.extraArgs` | `-nohomedir -lanplay` | Extra ucc-bin flags |
| `service.type` | `NodePort` | Service type |
| `ports.game` | `7777` | UDP game port |
| `ports.query` | `7778` | UDP query port |
| `persistence.enabled` | `false` | Persist server data |

### Example: CTF server

```bash
helm install ut2004-ctf . \
  --set server.map=CTF-FaceClassic \
  --set server.gameType=XGame.xCTFGame
```

### Example: Onslaught server

```bash
helm install ut2004-ons . \
  --set server.map=ONS-Torlan \
  --set server.gameType=Onslaught.ONSOnslaughtGame
```

## Ports

UT2004 uses UDP exclusively:
- **7777** — Game traffic
- **7778** — Query (always game port + 1)
