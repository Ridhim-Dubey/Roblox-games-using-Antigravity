# Luau Coding Standards

Studio-wide conventions for writing clean, maintainable, high-performance **Luau** (not generic Lua) in Roblox.

## 1. File Header & Type Checking

- Place `--!strict` at the top of every new `ModuleScript`, `Script`, and `LocalScript` unless interfacing with untyped legacy third-party code (use `--!nonstrict` only with a comment explaining why).
- Export public types using `export type TypeName = { ... }` so callers get full autocomplete and static analysis.
- Prefer explicit parameter and return types on all public module functions.

```luau
--!strict

export type PlayerProfile = {
	Coins: number,
	Level: number,
	UnlockedItems: { [string]: boolean },
}

local ProfileUtils = {}

function ProfileUtils.canAfford(profile: PlayerProfile, cost: number): boolean
	if cost < 0 then
		return false
	end
	return profile.Coins >= cost
end

return ProfileUtils
```

## 2. Naming Conventions

| Entity | Convention | Example |
| :--- | :--- | :--- |
| Services | `PascalCase` | `local Players = game:GetService("Players")` |
| Modules / Classes | `PascalCase` | `InventoryService`, `WeaponController` |
| Constants | `SCREAMING_SNAKE_CASE` | `MAX_INVENTORY_SLOTS = 50` |
| Functions / Methods | `camelCase` | `calculateDamage()`, `onPlayerAdded()` |
| Local Variables | `camelCase` | `local currentHealth = 100` |
| Private Fields / Helpers | `_camelCase` | `self._connections`, `local function _validatePayload()` |
| RemoteEvents / Functions | `PascalCase` | `RequestPurchase`, `StateChanged` |
| CollectionService Tags | `PascalCase` | `Interactable`, `DamageZone`, `RespawnPoint` |

## 3. Service & Require Ordering

Always structure the top of every script in this exact order:
1. `--!strict`
2. Services (`game:GetService(...)`)
3. Module requires (shared first, then local/sibling)
4. Type definitions (`export type` / `type`)
5. Constants
6. Module-level state
7. Private helper functions
8. Public API / Lifecycle methods
9. Signal / event bindings (or `init()` / `start()` entrypoints)

## 4. Modern `task` Library & Concurrency

- **Never** use global `wait()`, `spawn()`, or `delay()`.
- Always use `task.wait()`, `task.spawn()`, `task.defer()`, `task.delay()`, and `task.cancel()`.
- Prefer event-driven callbacks (`RunService.Heartbeat`, `PropertyChangedSignal`, `RBXScriptSignal:Once()`) over polling loops (`while task.wait() do`).

## 5. Memory & Connection Management

- Every `RBXScriptConnection`, spawned thread, and temporary `Instance` created during a session or round **must** be tracked and cleaned up (e.g., via a `Cleanup` / `Trove` / `Maid` utility or explicit `:Disconnect()` + `:Destroy()`).
- Always clean up per-player state on `Players.PlayerRemoving` and per-character state on `Humanoid.Died` / `CharacterRemoving`.
- Avoid memory leaks from closures capturing large tables or destroyed `Instance` references.

## 6. Error Handling & Defensive Coding

- Wrap external/yield-prone service calls (`DataStoreService`, `MemoryStoreService`, `MarketplaceService`, `HttpService`, `PolicyService`, `TextService`) in `pcall`.
- Validate all function boundaries that cross the client-server trust boundary (`typeof(arg) == "number"`, `arg == arg` to guard `NaN`, range checks).
- Never silence errors with empty `pcall` blocks; log structured warnings (`warn("[ServiceName]", err)`) and handle fallback states gracefully.

## 7. Luau Performance Idioms

- Cache `game:GetService(...)` at the top of the script.
- Apply `--!native` to pure math/compute modules after profiling confirms CPU bottlenecking.
- Use `table.create(size, defaultValue)` when pre-allocating known-size arrays.
- Use `buffer` for compact binary serialization in high-frequency networking or procedural data.
- Avoid `pairs`/`ipairs` in favor of generalized iteration (`for key, value in myTable do`), which is idiomatic and faster in Luau.
