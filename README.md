# Frelonida

A performance-focused Windows runtime for running an Xbox Series build from the user's own files. Frelonida combines the strongest measured work from VIctory, foxhound, fxceless, VIctory-NVIDIA, VI-BR-PORT, Hydra, and Victory-Nvidia-optimized, with a particular focus on discrete PC GPUs and their separate system RAM and VRAM pools.

> **This repository contains no game files, code, or assets.** Supply your own legally obtained copy of the Xbox Series build (`game_scarlett_master.exe`, version `1.0.2.1`). This project is not affiliated with or endorsed by the game's developer, publisher, Microsoft, or NVIDIA. See [docs/asset-policy.md](docs/asset-policy.md).

---

## Performance & Key Changes

Frelonida is an active merge. The figures below belong to the source projects and are reference measurements, **not yet Frelonida benchmark results**.

- **8 GB memory pressure is a primary target:** VI-BR-PORT reported its D3D12 budget at about 6.5 GB on an RTX 4060 Laptop and observed usage rising during play until textures blurred and frame rate collapsed. This is a known case Frelonida must improve over long sessions.
- **Periodic GPU memory compares are now integrated, off by default:** `VICTORY_CARD_COMPARE_EVERY` compares a declared range fully once per interval and focuses intervening compares on recently changed pieces. It requires the submission relay and preserves a pre-send compare for cold pieces so CPU uploads do not overwrite hashes before shader writes are observed.
- **Reference result from VI-BR-PORT:** on its RTX 4060 Ti test, one opening-scene compare pass fell from about 2.4 GB read per frame to about 0.5 GB. Hardware, build, and scene differ from Frelonida; the feature still needs a controlled Frelonida A/B run.
- **Base source:** Victory-Nvidia-optimized's CPU copy, upload, residency, pipeline wait, DLSS/Frame Generation, ambient-light and water work is retained as the starting point.

### What Frelonida Adds

1. **Lean card-side compares** ([`lean.rs`](crates/victory-gpu/src/host/lean.rs), `host.rs`)
   - `VICTORY_CARD_COMPARE_EVERY=<N>` performs a full compare every N submissions and compares recently changed 64 KiB pieces between full passes.
   - Before a CPU upload refreshes a piece's hash, a relay-ordered compare preserves any shader write that would otherwise be lost.
   - `VICTORY_CARD_COMPARE_HOT_SPAN` controls how long a changed piece stays in the hot set (default: `90` submissions).
   - The feature is disabled by default. Enable it only with `VICTORY_RELAY=2`, then compare image correctness and performance on the same scene.
2. **PC memory adaptation:** retains the base's runtime budgets for title heaps, card buffers, texture residency and render targets. UMA and discrete adapters must use budgets and heap choices appropriate to their actual architecture; system RAM is not treated as a drop-in replacement for local VRAM.
3. **Inherited controls and rendering:** integrated launcher, F1 settings, F3 statistics, pipeline warm-up, DLSS/Frame Generation support, lighting estimates, water-light fixes and ray-tracing options.

---

## Requirements

- **OS:** Windows 10 or Windows 11 (x64), SSD; 32 GB+ system RAM recommended
- **CPU:** x86_64 with **AVX2** support
- **GPU:** Direct3D 12 capable NVIDIA GeForce RTX GPU; an up-to-date driver. RTX 40+ is required for NVIDIA DLSS Frame Generation; the runtime also supports FSR Frame Generation where configured.
- **Build tools:** [Rust (`rustup`)](https://rustup.rs) (the repo pins `1.98.1` in [rust-toolchain.toml](rust-toolchain.toml)) and Visual Studio Build Tools (**Desktop development with C++**)
- **Game files:** your own dump of the Xbox Series build `1.0.2.1` containing `game_scarlett_master.exe`

---

## How to Build

In PowerShell, from this repository:

```powershell
# Point victory.toml (git-ignored) at your own game files outside this repository
copy victory.example.toml victory.toml

# Download NVIDIA Streamline when DLSS or NVIDIA Frame Generation is needed
.\Get-NVIDIA-DLSS.cmd

# Build with host CPU optimizations (AVX2)
$env:RUSTFLAGS = "-C target-cpu=native"
cargo build --locked --release -p victory
```

The compiled executable is created at `target\release\victory.exe`.

DLSS and NVIDIA Frame Generation require the Streamline runtime files installed by `Get-NVIDIA-DLSS.cmd`. Without them, the game still starts but uses its built-in upscaler and has no NVIDIA frame generation. RTX 40 cards support 2x frame generation; higher multipliers require RTX 50.

---

## How to Run

### Option 1: Direct Binary (`victory.exe play`) — Recommended

```powershell
.\target\release\victory.exe play "D:\Games\MyDump\game_scarlett_master.exe"
```

- **`F1`** opens settings. Arrow keys choose and change options; Enter applies them. `CARD COMPARE INTERVAL` requires a restart and the relay.
- **`F3`** shows live statistics, including rendered FPS, frame generation, draws, GPU and submission load, and memory information.
- **Logs, saves and settings** are kept outside the game folder under `%LOCALAPPDATA%\victory\`.

### Option 2: PowerShell Launcher

```powershell
powershell -ExecutionPolicy Bypass -File scripts\play-nvidia.ps1 -Exe "D:\Games\MyDump\game_scarlett_master.exe"
```

Launcher options include `-SeriesS`, `-Res 1440|1080to1440|4k`, `-Dlss off|dlaa|quality|balanced|performance`, `-FrameGen`, `-FrameGenX 2..6`, and `-More @{...}`. See the launcher's help for the complete list.

### Optional: Pre-Warm Used Pipelines

To compile previously used pipelines before gameplay and reduce in-world compile hitches:

```powershell
.\target\release\victory.exe warm --used
```

### Optional: Periodic Card-Side Compare

Set these in `%LOCALAPPDATA%\victory\victory-settings.txt`, or pass them through the launcher's `-More` option:

```ini
VICTORY_RELAY=2
VICTORY_CARD_COMPARE_EVERY=30
```

`VICTORY_CARD_COMPARE_EVERY` is off unless set. The relay keeps CPU uploads, GPU compares and shader-written data in a defined order. Use the F3 panel and run logs to compare the same route with the feature on and off.

---

## Recommended Settings (Quality vs FPS)

Settings changed in the **F1 menu** are saved in `victory-settings.txt` and override launcher defaults on the next start.

### 1. 8 GB Dedicated-GPU Starting Point (Experimental)

The 8 GB laptop measurements from VI-BR-PORT show that the usable D3D12 budget can be well below the card's advertised capacity, and that sustained memory growth can cause severe slowdowns. Frelonida does not yet have a verified 8 GB preset. Start conservatively:

- Use the **Series S** profile and a `1080p` output while measuring.
- Keep Frame Generation off until VRAM headroom is confirmed in a long session.
- Keep experimental ray tracing and tiled water lighting off for the highest rendered FPS; water lighting cost about 15 ms per frame in an RTX 5070 test.
- With NVIDIA Streamline installed, use DLSS `PERFORMANCE` and set the frame-rate cap to `NONE` in F1 for maximum throughput.
- The F1 frame-rate choice controls both the game's own limiter and Frelonida's frame clock, so a 30 FPS title cap does not remain active behind a higher selected rate.
- Leave `VICTORY_CARD_WINDOWS_MB`, `VICTORY_CARD_BUFFERS_MB`, and `VICTORY_TEXTURE_ROOM_PERCENT` unset so the runtime uses its budget-aware defaults.
- The PowerShell launcher waits for texture source data to settle before refreshing its GPU copy. This favors correct texture updates over avoiding every possible copy wait.
- Enable `VICTORY_CARD_COMPARE_EVERY=30` only with `VICTORY_RELAY=2`, and compare both visuals and frame times.

### 2. Higher-Quality Profile (12–16 GB or More)

The following settings are inherited from the source project's 16 GB test configuration; validate them against your GPU's current D3D12 budget:

| F1 Setting / Variable | Starting Value | Purpose |
|---|---|---|
| `CONSOLE` (`VICTORY_MENU_CONSOLE`) | `SERIES X` (`series-x`) | Higher-detail console profile |
| `SERIES X PICTURE` (`VICTORY_MENU_RES`) | `2560X1440` (`1440`) | 1440p output |
| `DLSS` (`VICTORY_MENU_DLSS`) | `QUALITY` (`quality`) | Image quality/performance balance |
| `FRAME GENERATION` (`VICTORY_MENU_FRAMEGEN`) | `OFF` (`0`) initially | Enable after confirming memory headroom |
| `RAY TRACING (BVH)` (`VICTORY_BVH_BUILDER`) | `OFF` | Higher performance; enable for experimental RT |
| `WATER LIGHT` (`VICTORY_WATER_LIGHT`) | `ON` | Tiled water lighting fix |

Textures sampled by the game are copied into D3D12 `DEFAULT` resources, which use the GPU's preferred memory. The emulated Xbox source memory remains in system RAM, and `UPLOAD` buffers in system RAM stage the copies. Frelonida chooses its texture budget from the adapter's reported local-memory budget: 80% while Frame Generation is active below 14 GB, 85% at or above 14 GB, 86% when Frame Generation is ready but off, and 90% without it. Set `VICTORY_TEXTURE_ROOM_PERCENT` only to override that behavior.

When at least 1,024 textures are waiting, the uploader temporarily triples its byte budget and can use up to 12 ms per frame instead of the normal 8 ms pass cap. This drains scene-load backlogs faster while keeping the extra work bounded; frame rate can dip briefly while a large backlog clears.

If manually overriding the adaptive texture budget on a 16 GB card with Frame Generation, the source project's conservative values are:

```ini
VICTORY_TEXTURE_ROOM_PERCENT=80
VICTORY_CARD_WINDOWS_MB=3072
VICTORY_CARD_BUFFERS_MB=3072
VICTORY_WINDOWS_LATE=1
```

Do not use those fixed 16 GB values on an 8 GB card. The source project recommends leaving the card-window and card-buffer sizes unset on 8–12 GB GPUs.

### 3. Testing Hardware Ray Tracing (Experimental)

- Set `RAY TRACING (BVH)` to `ON` (`VICTORY_BVH_BUILDER=1`) in F1 and restart.
- Ray tracing can substantially reduce frame rate and may show rendering artifacts; compare it separately from the raster profile.

---

## Troubleshooting & Notes

- **VRAM usage approaches the D3D12 budget:** turn off Frame Generation, lower the console profile or output resolution, and capture a long-session log. Shared system memory is not equivalent to local VRAM.
- **First launch is slow:** allow shader and pipeline caches to warm, or run `victory.exe warm --used` after visiting the target scenes.
- **`CARD COMPARE INTERVAL` has no effect:** set `VICTORY_RELAY=2`; the lean compare is disabled without the relay.
- **Reset F1 overrides:** remove `%LOCALAPPDATA%\victory\victory-settings.txt`.
- **More documentation:** see [docs/architecture.md](docs/architecture.md), [docs/comparaison-des-projets.md](docs/comparaison-des-projets.md), [docs/findings.md](docs/findings.md), [docs/dlss.md](docs/dlss.md), [docs/fork-ray-tracing.md](docs/fork-ray-tracing.md), [docs/windows-memory.md](docs/windows-memory.md), and [docs/asset-policy.md](docs/asset-policy.md).

---

## Credits

Frelonida is built on work from:

- **[Victory-Nvidia-optimized](https://github.com/CHECK6960/Victory-Nvidia-optimized)** — selected base, CPU copy/residency and pipeline-wait work
- **[VI-BR-PORT](https://github.com/edsuuu/VI-BR-PORT)** and **[VIctory-Hydra](https://github.com/ToLIManl/VIctory-Hydra)** — lean card-side compare implementation and 8 GB memory measurements
- **[fxceless/victory-fork](https://github.com/fxceless/victory-fork)** — ray-tracing page budget, water-light fixes and texture-pool work
- **[trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA)** — F1 settings, F3 statistics, DLSS and Frame Generation integration
- **[readmet3xt-lab/foxhound](https://github.com/readmet3xt-lab/foxhound)** and **[Marvisak/VIctory](https://github.com/Marvisak/VIctory)** — D3D12 runtime, loader, HLE and shader translation foundations

All inherited notices and third-party license terms remain applicable.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE); third-party binary and asset rules are documented in [docs/asset-policy.md](docs/asset-policy.md).
