# WaveSpawn Lite — Free Browser Enemy Wave Spawner, AI Director Budget & 2D Arena Pacing Simulator

**▶ Try the free live demo:** https://junwen0521.github.io/wavespawn-lite/

**🛒 Get WaveSpawn Pro:** https://wuyoung.gumroad.com/l/wavespawn-pro

[![WaveSpawn Pro Demo](demo.gif)](https://junwen0521.github.io/wavespawn-lite/)

**WaveSpawn Lite** is a free, single-file browser tool for designing **enemy waves**, previewing **where and when every enemy spawns** in a **2D arena**, and tuning **AI Director credit budgets** and **wave pacing**. Everything runs **locally in your browser** — no install, no account, no uploads — and uses the same deterministic engine as WaveSpawn Pro, so the same seed always produces the same spawns.

## What you can do in the free demo

- Build **scripted wave timelines** with multiple spawn groups per wave: enemy archetype, count, start time, spawn interval, spawn pattern and boss flag (up to **3 waves** in Lite)
- Choose from **5 spawn patterns**: `RandomPerimeter`, `Ring`, `Arc`, `Clustered` and `FixedPoints` (9 fixed points: corners, edge midpoints, center)
- Tune the **AI Director credit budget**: starting credits, credits per second, per-wave credit multiplier, burst threshold and cooldown, max concurrent enemies, and elite promotion (elite cost multiplier and chance per wave)
- Edit **enemy archetypes** (threat score, credit cost, speed and more)
- Watch the **Live 2D Arena Spawn Preview**: Play / Pause / Reset, 1x / 4x / 10x speed and a scrub slider; enemies are color-coded by archetype, bosses get a red ring and elites a ★
- Inspect the **Wave Pacing & Threat Curve**: enemies/sec and threat/sec over time with boss markers and dead-air / burst-spike highlights, plus pacing audit warnings
- Change the **deterministic seed** to regenerate spawns, and **import WaveSpawn JSON** (the first 3 waves are kept in Lite)
- Preview and copy the **Unity WaveSpawnPro JSON** export
- Start from the built-in **Horde Survival 10-Min** preset (first 3 waves)

## Lite vs. WaveSpawn Pro

| Feature | Lite (free) | WaveSpawn Pro |
| --- | --- | --- |
| Deterministic seeded PRNG (SplitMix64 + Xoshiro256\*\*) | ✅ | ✅ |
| 5 spawn patterns (RandomPerimeter, Ring, Arc, Clustered, FixedPoints) | ✅ | ✅ |
| Scripted wave timeline editor with multi-group spawns | ✅ | ✅ |
| AI Director credit budget and elite promotion | ✅ | ✅ |
| Enemy archetype editor | ✅ | ✅ |
| Live 2D arena spawn preview (Play / Pause / Reset, 1x / 4x / 10x, scrub) | ✅ | ✅ |
| Wave pacing & threat curve with pacing audit warnings | ✅ | ✅ |
| Number of waves | Up to 3 | Unlimited |
| Game presets | 1 (Horde Survival 10-Min) | All 5 (Horde Survival, Classic Tower Defense, Twin-Stick Boss Rush, AI Director Endless, Sci-Fi Corridor Defense) |
| Unity WaveSpawnPro JSON export | ✅ | ✅ |
| Timeline CSV, Wave Summary CSV, C# snippet and Godot `.tres` / JSON exports | ❌ | ✅ |
| 100% offline HTML5 Pro Studio | ❌ | ✅ |
| Unity 2022.3 LTS+ / Unity 6 C# runtime (wave scheduler, spawn patterns, AI Director, real-time `WaveRuntimeRunner`, JSON/CSV serializer) | ❌ | ✅ |
| Unity Editor *Wave Timeline Studio* window and custom Wave Sequence asset inspector | ❌ | ✅ |

**[Get WaveSpawn Pro on Gumroad](https://wuyoung.gumroad.com/l/wavespawn-pro)**

WaveSpawn Pro is also coming to the **Unity Asset Store**.

## Links

- Live demo: https://junwen0521.github.io/wavespawn-lite/
- WaveSpawn Pro on Gumroad: https://wuyoung.gumroad.com/l/wavespawn-pro
- Unity Asset Store: coming soon
- Author: Zhang Jun Wen — https://junwen0521.itch.io/

## Keywords

enemy wave spawner, wave designer, spawn patterns, AI Director, credit budget, wave pacing, difficulty curve, horde survival, tower defense, twin-stick shooter, Unity, indie game development
