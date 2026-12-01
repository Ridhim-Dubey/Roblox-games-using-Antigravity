# Reusable Roblox Project Structure Template

This structure works seamlessly with **Rojo** (external editor + Git) and maps 1:1 to **Roblox Studio** DataModel services.

## Directory Layout

```text
my-roblox-game/
├── default.project.json          # Rojo DataModel mapping
├── wally.toml                    # (Optional) Wally package manager manifest
├── selene.toml                   # Luau linter configuration
├── stylua.toml                   # Luau formatter configuration
├── src/
│   ├── shared/                   # -> ReplicatedStorage.Shared
│   │   ├── Config/               # Static game balance, item definitions, enums
│   │   ├── Types/                # Exported Luau types shared across client & server
│   │   ├── Net/                  # RemoteEvent/UnreliableRemoteEvent definitions & schemas
│   │   └── Utils/                # Pure Luau helpers (Trove/Cleanup, Math, Table, Signal)
│   ├── server/                   # -> ServerScriptService.Server
│   │   ├── init.server.luau      # Server bootstrapper (loads & starts services in order)
│   │   ├── Services/             # Authoritative domain services
│   │   │   ├── DataService.luau
│   │   │   ├── EconomyService.luau
│   │   │   ├── CombatService.luau
│   │   │   └── RoundService.luau
│   │   └── Components/           # CollectionService-bound server behaviors
│   └── client/                   # -> StarterPlayer.StarterPlayerScripts.Client
│       ├── init.client.luau      # Client bootstrapper (loads & starts controllers)
│       ├── Controllers/          # Client controllers
│       │   ├── InputController.luau
│       │   ├── UIController.luau
│       │   ├── VFXController.luau
│       │   └── AudioController.luau
│       └── UI/                   # ScreenGui builders / Fusion / React / Vide components
└── assets/                       # Exported .rbxm prefabs, UI, maps (or managed in Studio .rbxl)
```

## Minimal `default.project.json`

```json
{
  "name": "RobloxStudioProject",
  "tree": {
    "$className": "DataModel",
    "ReplicatedStorage": {
      "Shared": {
        "$path": "src/shared"
      }
    },
    "ServerScriptService": {
      "Server": {
        "$path": "src/server"
      }
    },
    "StarterPlayer": {
      "StarterPlayerScripts": {
        "Client": {
          "$path": "src/client"
        }
      }
    }
  }
}
```

## Service / Controller Module Pattern

Every Service (server) and Controller (client) follows a uniform two-phase lifecycle so circular dependencies during initialization are avoided:

1. `init()` — Create remotes, register `CollectionService` listeners, set up internal state (no yielding or cross-service calls that assume others are started).
2. `start()` — Connect to `Players.PlayerAdded`, start game loops, and interact with other initialized services.
