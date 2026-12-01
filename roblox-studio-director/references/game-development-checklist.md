# Game Development Checklist (Concept to Release)

Use this studio milestone checklist to track an experience from initial concept to public launch.

## Phase 1: Concept & Pre-Production
- [ ] Core gameplay loop defined in 1–2 sentences (action -> reward -> progression).
- [ ] Target platforms confirmed (Mobile, Desktop, Console) and input scheme designed.
- [ ] Visual direction, color palette, and audio mood board established.
- [ ] Server size (`Players.MaxPlayers`) and multiplayer interaction model decided.
- [ ] Monetization philosophy defined (fair, non-paywall-broken, clear value).

## Phase 2: Architecture & Vertical Slice
- [ ] Project folder structure initialized (`ReplicatedStorage`, `ServerScriptService`, `ServerStorage`, `StarterPlayer`).
- [ ] `--!strict` Luau standards and shared types established.
- [ ] Client-server network contract defined with server-side validation.
- [ ] Data persistence implemented with `DataStoreService:UpdateAsync()` and session-safe lifecycle.
- [ ] One complete, playable vertical slice built with custom environment, lighting, UI, and audio.

## Phase 3: Alpha (Feature Complete)
- [ ] All core gameplay systems, AI/NPCs, and progression loops implemented.
- [ ] Full UI flow implemented (HUD, menus, inventory/shop, settings, mobile touch controls, gamepad navigation).
- [ ] Economy sinks and faucets balanced; `MarketplaceService` (`ProcessReceipt`, Game Passes) wired.
- [ ] `PolicyService` compliance checked (paid random items, external links, regional rules).
- [ ] `TextService:FilterStringAsync` applied to all user-generated or chat-displayed text.

## Phase 4: Beta (Polish, Optimization & Security)
- [ ] `StreamingEnabled` configured and tested across spawn/teleport/respawn edge cases.
- [ ] Draw calls, triangle counts, texture memory, and script activity profiled via MicroProfiler and Developer Console.
- [ ] Exploit audit passed (rate limits, payload type/range checks, server authority on all state changes).
- [ ] Multi-client soak test passed (2+ players joining, interacting, trading/fighting, leaving, rejoining).
- [ ] Analytics events (`AnalyticsService`) verified for onboarding funnel, economy, and retention.

## Phase 5: Release & LiveOps Readiness
- [ ] Storefront assets (icon, thumbnails, title, description, genre, age guidelines questionnaire) completed.
- [ ] Private test place verified with production DataStore/Marketplace IDs.
- [ ] Rollback / feature-flag plan ready for live tuning.
- [ ] LiveOps calendar prepared (first update, seasonal event, bug-triage cadence).
