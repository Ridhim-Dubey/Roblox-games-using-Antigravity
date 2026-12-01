# Quality Assurance Verification Checklist

A feature or build is **not complete** until every applicable check below has been executed and verified. Never report a check as passed without direct observation.

## 1. Script Errors & Static Quality
- [ ] Zero runtime errors or unhandled warnings in **Client** and **Server** Output windows.
- [ ] `--!strict` type check passes with zero type errors.
- [ ] No deprecated APIs used (verified against [deprecated-apis-avoid-list.md](./deprecated-apis-avoid-list.md)).

## 2. Multiplayer Behavior
- [ ] Tested with at least **2 simulated clients** in Roblox Studio Local Server.
- [ ] Late-joining players receive accurate current world/match state (no missing replication).
- [ ] Player leaving mid-round or mid-interaction cleans up all state, UI, and connections without breaking other players.
- [ ] Concurrent actions (e.g., two players picking up the same item or hitting the same target) resolve deterministically on the server.

## 3. Exploit & Security Vulnerabilities
- [ ] Every `RemoteEvent.OnServerEvent` and `RemoteFunction.OnServerInvoke` validates argument types, ranges, `NaN`/`inf`, and player permissions.
- [ ] Rate limiting is enforced on all client-callable remotes.
- [ ] Client cannot award itself currency, items, XP, or bypass cooldowns/distance checks.
- [ ] Sensitive server logic and unspawned assets live in `ServerScriptService` / `ServerStorage` (never `ReplicatedStorage`).

## 4. Data Persistence
- [ ] Data loads cleanly for brand-new players (default template deep-copied, not shared by reference).
- [ ] Data saves on `Players.PlayerRemoving`, periodic auto-save, and `game:BindToClose()`.
- [ ] `DataStoreService` failures (`pcall` error) do **not** overwrite existing player data with defaults.
- [ ] `UpdateAsync` used for atomic updates; rapid rejoin tested.

## 5. Performance & Memory
- [ ] Frame time stays within target budget on low-end/mobile emulation (no per-frame `Heartbeat`/`RenderStepped` spikes).
- [ ] No unbounded memory growth or connection leaks across multiple rounds/respawns.
- [ ] Network `Recv`/`Send` kbps stays within reasonable bounds under multiplayer load.

## 6. UI Responsiveness & Cross-Platform Input
- [ ] Tested across Desktop (16:9, ultrawide), Mobile (phone portrait/landscape, tablet), and Console safe zones.
- [ ] No clipped text, overlapping buttons, or off-screen elements (`UISizeConstraint`, `UIAspectRatioConstraint`, `ScreenGui.IgnoreGuiInset` handled).
- [ ] All interactive buttons use `GuiButton.Activated` and support Touch, Mouse, and Gamepad (`Selectable`).

## 7. Gameplay Progression & Monetization
- [ ] Onboarding/tutorial guides a new player through the first 60 seconds without dead ends.
- [ ] Progression milestones unlock and persist across sessions.
- [ ] `MarketplaceService.ProcessReceipt` returns `Enum.ProductPurchaseDecision.PurchaseGranted` **only after** server-side grant + save succeeds, and is idempotent against duplicate receipt calls.
- [ ] Game Pass ownership checks (`UserOwnsGamePassAsync`) are cached per session and wrapped in `pcall`.
