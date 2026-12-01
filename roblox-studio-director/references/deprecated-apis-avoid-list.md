# Deprecated Roblox APIs — Avoid List

Never use these deprecated APIs in new code. Always use the official modern replacement from Roblox Creator Hub.

| Deprecated / Legacy API | Modern Replacement | Notes |
| :--- | :--- | :--- |
| `wait(t)` | `task.wait(t)` | `task.wait` resumes on Heartbeat without throttling |
| `spawn(fn)` | `task.spawn(fn)` / `task.defer(fn)` | `task.spawn` executes immediately without artificial delay |
| `delay(t, fn)` | `task.delay(t, fn)` | Accurate scheduling |
| `ypcall()` | `pcall()` | `pcall` supports yielding in Luau |
| `LoadLibrary()` | Native Luau / `ModuleScript` | Removed from Roblox |
| `Workspace:FindPartOnRay()` / `Ray.new()` | `Workspace:Raycast(origin, dir, raycastParams)` | Uses `RaycastParams` and returns `RaycastResult` |
| `Workspace:FindPartsInRegion3()` / `Region3.new()` | `Workspace:GetPartBoundsInBox()`, `GetPartBoundsInRadius()`, `GetPartsInPart()` | Uses `OverlapParams` |
| `BodyVelocity`, `BodyPosition`, `BodyGyro`, `BodyForce`, `BodyAngularVelocity`, `RocketPropulsion` | `LinearVelocity`, `AlignPosition`, `AlignOrientation`, `VectorForce`, `Torque` | Modern constraint-based movers using `Attachment` |
| `Humanoid:LoadAnimation(anim)` | `Animator:LoadAnimation(anim)` | Load through the `Animator` child of `Humanoid` or `AnimationController` |
| `AnimationController:LoadAnimation(anim)` | `Animator:LoadAnimation(anim)` | Same: use `Animator` |
| `Players:GetPlayers()` with `ChildAdded` for join | `Players.PlayerAdded` + iterate `Players:GetPlayers()` | Handles players already present before script runs |
| `Player:GetMouse()` (for complex input) | `UserInputService`, `ContextActionService`, or `InputActionSystem` | `GetMouse()` is legacy and lacks mobile/gamepad abstraction |
| `Instance:Remove()` | `Instance:Destroy()` | `Remove()` only sets `Parent = nil` and leaks connections |
| `Model:SetPrimaryPartCFrame()` | `Model:PivotTo(cframe)` | Does not drift floating-point offsets over repeated calls |
| `Model:GetPrimaryPartCFrame()` | `Model:GetPivot()` | Works even without `PrimaryPart` set |
| `DataStore:SetAsync()` for currency/counters | `DataStore:UpdateAsync()` | `UpdateAsync` is atomic and prevents race-condition overwrites |
| Legacy `FogStart`/`FogEnd` on `Lighting` | `Atmosphere` child of `Lighting` | Provides physically based aerial perspective |
| `GuiButton.MouseButton1Click` (as sole handler) | `GuiButton.Activated` | `Activated` works uniformly across Mouse, Touch, and Gamepad |
