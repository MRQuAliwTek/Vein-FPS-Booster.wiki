# VEIN Frame Budget Audit

*Ramjet Studios · VEIN 0.024h8 · UE 5.6.1 Test build · analysed 2026-09-06*

The game is game-thread bound. Rendering at 534x300 with FSR Ultra Performance costs the GPU 3.4 ms; rendering at native 1600x900 costs 4.8 ms. Meanwhile the game thread needs 9 to 13 ms every frame, and it does that mostly because of what the persistent level carries, not because of shaders or shadows.

- Game thread: **10.5** ms — outdoors, stat unit, RX 7900 XT + 7700X
- GPU at 534x300: **3.4** ms — user's current settings
- GPU at 1600x900: **4.8** ms — native, FSR off
- Persistent level: **2.25** GB — always loaded, 86,007 exports

## Where a frame goes

Exclusive game-thread stats from the CSV profiler, 40 second stationary capture after loading a mature save (166,924 saved objects). Ranges span the four cold runs; the scene drifts between loads as zombies and vehicles wake up.

```
TickActors         ██████████████████████████████░░░░░░░    3.0–3.7
CharacterMovement  ███████████████░░░░░░░░░░░░░░░░░         1.5–3.2
UI (Slate/HUD)     ███████████░░                            1.1–1.3
Animation          ████████░░                               0.8–1.0
Physics (Chaos)    ██████░░░                                0.6–0.9, p99 6.0
NavigationBuild    █░░░░░░░░░                               0.1–1.0
Effects (Niagara)  ██░                                      0.25–0.3
GPU (whole frame)  ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒       3.4 at 534x300
                   |         |         |         |         |
                   0         1         2         3         4 ms
```

*Solid bar: lowest average seen across runs; faded extension: highest. The four largest game-thread buckets are game logic and cannot be moved by configuration alone.*

## Content findings for the developers

**CRITICAL** Persistent level — `ChamplainValley.uexp`

2,147 MB of exports load at map start regardless of player position. 11,119 `BodySetup` exports account for 2,110 MB: every one of the 10,709 `SplineMeshComponent`s on the 7 `LandscapeSplineActor`s (roads, guard rails, pipes) carries its own cooked triangle-mesh collision, up to 2.3 MB each.

The same level holds 1,116 vehicle actors with about 20 components each, 2,232 spot lights, 864 point lights, 2,144 audio components, 1,159 Niagara components, 674 player starts and 307 TextRenderActors, none of them World Partition streamed. Fix: no collision or simple collision on spline meshes, landscape splines and vehicles into spatially loaded partitions.

**CRITICAL** PSO cache — 31 entries shipped

The stable cache is 4 KB. Sessions compile 88 to 331 new graphics PSOs at runtime and `r.ShaderPipelineCache.SaveUserCache` is 0, so every launch compiles them again. Record real gameplay with `-logpso` and ship the result; enable the user cache in the meantime.

**WARNING** Async loading thread — `s.AsyncLoadingThreadEnabled=False`

DefaultEngine.ini says: "Turning this on will cause games to FREEZE when loading a save!!!". That is a save-system thread-safety bug. With the loading thread off, all package loading shares the game thread's 4 ms per-frame budget, which is why World Partition logged 41 `Immediate → Critical` streaming transitions in one session.

**WARNING** Autosave — every 300 s

Each autosave logs "Cloned save game in 0.66 s" (max 0.89 s) before the asynchronous serialization starts. That clone runs on the game thread: a two-thirds-second freeze, 63 times in a five-hour session.

**WARNING** Texture pool — `DefaultScalability.ini`

Fixed at 1000 MB with `r.Streaming.LimitPoolSizeToVRAM=0` at High and Epic, on any card. The content ships 22 8K and 269 4K textures while the World texture group is capped at 2048 px, so the 8K sources only cost disk space.

**PACKAGING** Pak chunks — 42 GB install

16,589 file entries (13.9 GB) are duplicated across chunks: pakchunk5 equals pakchunk105, chunks 13 and 104 share 4,230 files, chunks 200, 201 and 202 share 3,532. Vulkan SM5/SM6 and D3D SM5 shader archives ship although only D3D12 SM6 runs. `bUseIoStore=False` keeps the legacy pak loader.

**BUILD** Test configuration — no LTO, no PGO

Checks, stats and file logging stay on. One session wrote 13,939 `LogVeinSaveGame: Error` lines and 3,240 "Failed to get setting vein.ItemActorSpawner.Respawns" warnings, each a game-thread file write. A Shipping build with LTO usually returns 5 to 15 percent of game-thread time by itself.

**PHYSICS** Chaos iterations — 12 / 4 / 2

Engine defaults are 8 / 1 / 1. A runtime override showed no change while stationary, so the mod leaves it alone; worth re-measuring with vehicles active, where physics spiked to 6 ms.

## What the config-only mod changes

Everything below is a documented console variable or config property, delivered as the platform merge layers `Vein/Config/Windows/WindowsEngine.ini` and `WindowsScalability.ini` inside a pak, so nothing in DefaultEngine.ini is replaced. Verified with `DumpCVars`: every key reports `LastSetBy: SystemSettingsIni`.

| Key | Stock → mod | Measured |
|---|---:|---|
| `Slate.EnableGlobalInvalidation` | 0 → 1 | UI 1.240 → 0.908 ms, consistent in three interleaved A/B pairs; inventory, equipment and pause menu checked |
| `vein.Animation.UpdateRateOptimizations` | 0 → 1 | Engine URO for distant and off-screen skeletal meshes; Animation 0.98/0.87 → 0.82/0.68 ms in cold pairs |
| `gc.AllowIncrementalReachability`, `gc.AllowIncrementalGather`, 2 ms limit | 0 → 1 | GC frame 33.8 and 48.0 ms → eight frames, max 16.7 ms. The same lines sit commented out in DefaultEngine.ini |
| `r.ShaderPipelineCache.SaveUserCache`, `SaveAfterPSOsLogged` | 0 → 1 | User cache written to Saved and precompiled at the next launch |
| `wp.Runtime.UpdateStreaming.EnableAsyncUpdate` | 0 → 1 | Streaming-state update off the game thread; no regressions seen |
| `RecastNavMesh.bDoFullyAsyncNavDataGathering` | False → True | NavigationBuild 0.137 → 0.044 ms |
| Texture pool per quality level (pak only) | 500/500/1000/1000 → 600/1200/2000/3000 MB | VRAM-limited at every level; less mip churn, sharper textures on 8 GB and up |

Rejected after measurement: `a.Budget.Enabled=1` added 0.15 ms of Animation in every A/B pair, `r.HZBOcclusion=1` gave no GPU gain and the project disables it deliberately, Chaos iteration overrides measured nothing, AI sight and path intervals change gameplay.

## Cold-run results

| Pair | Frame ms | Game thread ms | FPS |
|---|---:|---:|---:|
| Baseline 1 | 11.55 | 11.41 | 86.6 |
| Mod 1 | 10.41 | 10.28 | 96.1 |
| Baseline 2 | 9.36 | 9.26 | 106.8 |
| Mod 2 | 8.71 | 8.60 | 114.9 |

| Baseline GC frame | Incremental GC |
|---|---|
| 48.0 ms and 33.8 ms | 8 frames, max 16.7 ms |

*Frame time on the frames where the profiler logged a GC event. Same save, same spawn point.*

> Run-to-run noise is about ±1.5 ms of frame time because zombie, vehicle and despawn activity differs after every load. Read the totals as indicative; the per-system deltas (UI, navmesh, GC) repeated in every run.

## Delivery and install

Three files on NexusMods, two variants of the same content. The pak triggers the game's standard "unofficial mods installed" notice once per launch, which is the RamjetModDetector doing its job; the plain-config variant does not.

```
VeinPerformanceMod-1.0.zip              main file: Vein/Content/Paks/zzz_VeinPerf_P.pak + README.txt
                                        extract into the VEIN install folder; the pak sits next to pakchunk0-Windows.pak
VeinPerformanceMod-1.0-IniVariant.zip   optional: Engine.ini.txt to paste into Vein\Saved\Config\Windows\Engine.ini
                                        no texture-pool part, the game deletes a user-layer Scalability.ini on exit
VeinPerformanceMod-1.0-Report.zip       HTML + PDF audit, Markdown developer report
```

Two ways. Pick one.

**A. Pak (mod-style, recommended)**

Download `VeinPerformanceMod-1.0.zip` and extract it into your VEIN install folder (Steam: right-click VEIN → Manage → Browse local files). The archive contains `Vein\Content\Paks\zzz_VeinPerf_P.pak`, so after extracting, the pak must sit next to `pakchunk0-Windows.pak`. Uninstall: delete `zzz_VeinPerf_P.pak`.

**B. Plain config (no notice)**

Download `VeinPerformanceMod-1.0-IniVariant.zip`. Open `Vein\Saved\Config\Windows\Engine.ini` in Notepad (create it if it does not exist), paste the contents of `Engine.ini.txt` at the end and save. This variant covers everything except the VRAM-aware texture pool, because the game deletes a user-layer `Scalability.ini` on exit. Uninstall: delete the keys `Slate.EnableGlobalInvalidation`, `vein.Animation.UpdateRateOptimizations`, `gc.AllowIncrementalReachability`, `gc.AllowIncrementalGather`, `gc.IncrementalReachabilityTimeLimit`, `r.ShaderPipelineCache.SaveUserCache`, `r.ShaderPipelineCache.SaveAfterPSOsLogged`, `wp.Runtime.UpdateStreaming.EnableAsyncUpdate` and the `[/Script/NavigationSystem.RecastNavMesh]` section. The game rewrites `Engine.ini` on exit: comment lines are stripped, the keys stay.

**How to check it is active**

- `Vein\Saved\Logs\Vein.log` contains `Mounted Pak file '../../../Vein/Content/Paks/zzz_VeinPerf_P.pak'` (pak) and `Set CVar [[Slate.EnableGlobalInvalidation:1]]` (either variant).
- After the first session `Vein\Saved\Vein_PCD3D_SM6.upipelinecache` exists; from the second launch on those shaders are precompiled.
- In game, press Insert to open the console and type `Slate.EnableGlobalInvalidation`; it prints `1`.

Recommended player settings on any current GPU: Resolution Scale 100, Upscaling None or FSR Quality, TSR anti-aliasing, Texture Quality Epic. Shadow and view-distance settings barely move the frame time on this build.

## How the measurements were made

- Isolated launches: `-UserDir=<iso> -SaveDir=<iso>\Saved\SaveGames -NoSaveMigration -nosteamrelaunch -unattended`, a copy of the player's save, autosave disabled. Without `-NoSaveMigration` the game moves the real saves from `%LOCALAPPDATA%\Vein\Saved\SaveGames` into the new directory.
- Captures: in-game console (Insert key), `csvprofile start` / `stop` with `-csvGpuStats`; cold pairs load the same save and capture 40 s at the spawn point 15 s after the loading screen hides; interleaved A/B toggles the runtime-settable keys in one session.
- Pak and asset inspection: index parser for pak v11, Oodle decompression by loading the game executable with `DONT_RESOLVE_DLL_REFERENCES` and calling `OodleLZ_Decompress` at the RVA found in the shipped PDB, package summary parser for the persistent level export table.

---

*Prepared for Ramjet Studios from the shipped build only. Every number here can be reproduced with the tools and command lines listed above.*
