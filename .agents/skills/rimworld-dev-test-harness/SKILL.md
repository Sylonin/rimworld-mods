---
name: rimworld-dev-test-harness
description: "Add dev-mode DEV: test buttons to a RimWorld pawn gizmo bar"
---

# RimWorld dev-mode test harness

Add one-click test buttons to any pawn when the user asks for dev-mode testing or a test checklist.

## Pattern

- New file (e.g. `DebugHarness.cs`) in the mod assembly, `[StaticConstructorOnStartup]`, Harmony instance with a distinct ID (`<packageId>.TestHarness`).
- Postfix `Pawn.GetGizmos`: signature `(Pawn __instance, ref IEnumerable<Gizmo> __result)`. Early-out unless `DebugSettings.ShowDevGizmos`, pawn has a map, and is not dead. Copy `__result` to a list, append buttons, reassign.
- Each button is a `Command_Action` with `defaultLabel`/`defaultDesc`; wrap the action in try/catch logging `Log.Error($"... '{label}' failed: {ex}")`.
- Helpers: `NamedGene`/`NamedAbility` via `DefDatabase<>.GetNamed(name, false)`; `EnsureGene` via `genes.AddGene(def, false)` after `HasActiveGene`; `EnsureAbility` via `abilities.GainAbility(def)` after `GetAbility(def) != null`.
- Fuel/items: `ThingMaker.MakeThing(def)`, set `stackCount`, `GenPlace.TryPlaceThing(thing, pawn.Position, pawn.Map, ThingPlaceMode.Near)`.
- Down a pawn: `HealthUtility.DamageUntilDowned(pawn, false)`. Queue surgery: `new Bill_Medical(recipe, null)` + `pawn.BillStack?.AddBill(bill)`.

## Must-avoid traps

- Never reference abstract `Verse.Mote` as `thingClass` or abstract `CompAbilityEffect` as `compClass`; worldgen/first-tick instantiation throws `MissingMethodException`. Use `MoteAttached`/`MoteThrown`, concrete comps, or `DefModExtension` + `GetModExtension<T>()` for per-def config.
- Persistent overlay motes need `<mote><solidTime>99999</solidTime></mote>` or the spawner recreates them every tick (visible flashing).

## Verify

- `dotnet build -c Release` (default 1.7) and `-p:GameVersion=1.6 -p:OutputPath=/tmp/x/`; `csharpier format` the new file; rebuild 1.7 so the committed DLL matches.
- Instantiation harness: load game+mod(+VEF/MVCF) assemblies, `Activator.CreateInstance` every `<comps>`/`<modExtensions>` `li` class and confirm every `*Class` ref resolves to a concrete type; negative-test with a corrupted class name.
- In-game: `just run`, dev mode on, click each button with the log open; note defs load at startup so retest needs a restart.
