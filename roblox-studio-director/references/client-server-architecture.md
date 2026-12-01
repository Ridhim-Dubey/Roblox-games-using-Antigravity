# Client-Server Architecture

Standard Roblox DataModel boundaries, networking patterns, and replication rules.

## 1. Authoritative Boundary Model

Roblox uses a **server-authoritative** model (`FilteringEnabled` is permanently enforced).

| Responsibility | Owner | Rationale |
| :--- | :--- | :--- |
| Currency, Inventory, Progression | **Server** | Prevents client memory/remote tampering |
| Combat Hit Validation, Damage, Cooldowns | **Server** | Client may predict VFX/SFX; server decides outcome |
| DataStore & MemoryStore Reads/Writes | **Server** | Services are server-only |
| Marketplace Receipt Processing | **Server** | `ProcessReceipt` runs only on server |
| Camera, Input, Local VFX, UI Rendering | **Client** | Zero-latency responsiveness at 60+ FPS |
| Local Sound & Particle Prediction | **Client** | Immediate feedback; server replicates to other clients |

## 2. Service Placement Map

- `ReplicatedStorage`:
  - `Shared/` — Pure Luau modules, types, constants, enums, config tables, utility libraries.
  - `Remotes/` — `RemoteEvent`, `UnreliableRemoteEvent`, `RemoteFunction` containers (or created/managed by a central `Net` module).
  - `Assets/` — Prefabs, VFX templates, UI templates, shared models cloned at runtime.
- `ServerScriptService`:
  - `Server/` — Bootstrapper + server-only services (`DataService`, `CombatService`, `EconomyService`, `RoundService`).
- `ServerStorage`:
  - Server-only maps, sensitive configs, enemy templates not yet spawned, admin tools.
- `StarterPlayer.StarterPlayerScripts`:
  - `Client/` — Bootstrapper + client controllers (`InputController`, `UIController`, `VFXController`, `CameraController`).
- `StarterPlayer.StarterCharacterScripts`:
  - Lightweight character-lifecycle scripts (prefer controller-driven `CharacterAdded` listeners in `StarterPlayerScripts` over duplicating scripts into every character).
- `StarterGui`:
  - `ScreenGui` templates (or mounted dynamically via client UI controller).

## 3. Networking Rules

1. **Prefer `RemoteEvent` over `RemoteFunction`**:
   - Never invoke `RemoteFunction:InvokeClient()` from the server without strict timeout/error handling — a malicious or disconnected client can yield the server thread indefinitely.
   - Use `RemoteEvent` for one-way fire-and-forget messages and request/response patterns with state updates.
2. **Use `UnreliableRemoteEvent` for Ephemeral High-Frequency Data**:
   - Ideal for non-critical cosmetic replication (aim direction, footstep FX, vehicle wheel angles) where dropping a packet is better than queuing stale data.
3. **Validate Every Incoming Server Payload**:
   - Check `typeof(arg)` for every argument.
   - Check `arg == arg` (reject `NaN`), `math.abs(arg) < math.huge` (reject `inf`), and valid domain ranges.
   - Enforce per-player rate limiting (token bucket or cooldown timestamp) on every `OnServerEvent` handler.
   - Verify gameplay preconditions (is player alive, in range, owns item, off cooldown).
4. **Minimize Replication Traffic**:
   - Batch state updates or replicate diffs instead of sending full tables every frame.
   - Use `Instance:SetAttribute()` / `CollectionService` tags for lightweight replicated state instead of creating dozens of `ValueBase` objects (`IntValue`, `StringValue`).
   - Run tweens and cosmetic animations on clients, triggered by lightweight server events.
