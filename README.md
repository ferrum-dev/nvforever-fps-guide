# NVForever settings: what each one costs in FPS

Over 100 benchmark runs of [NVForever](https://github.com/LootJunkieAzza/NVForever) (an open-source Fallout: New Vegas engine) on one gaming laptop, at 2560×1600: what every graphics setting costs, what it looks like, and a set that keeps **118 fps or more in the non-battle scenes** and still looks good.

[**View all screenshots full screen**](https://ferrum-dev.github.io/nvforever-fps-guide/)

![What each setting costs](images/cost-chart.png)

🟢 under 3 % · 🟡 3–7 % · 🟠 7–15 % · 🔴 over 15 % · 🔵 makes the game faster

## Contents

[Short version](#short-version) · [Recommended settings](#recommended-settings) · [Before and after](#before-and-after) · [Every setting](#every-setting) · [Ray tracing](#ray-tracing) · [Presets](#the-games-own-presets) · [Test machine](#test-machine) · [Method](#method) · [All screenshots](GALLERY.md)

## Short version

1. **On a laptop, check the power mode first.** Balanced mode capped this GPU at about 73 W, performance mode (`Fn+Q` on Lenovo Legion) at 115 W. The same settings ran 12–23 % faster in open scenes.
2. **Use DLSS Quality.** Turning upscaling off costs about a quarter of the frame rate. Balanced and Performance gain almost nothing here.
3. **Volumetric clouds are the one setting that can halve your frame rate.**
4. **Leave the DLSS model on Default.** Models L and M cost 20–27 %.
5. **Large battles are CPU-bound** on this machine: the benchmark's 25 against 25 fight runs at about 50 fps with the GPU under half busy, and no graphics setting I tried fixed that. Smaller fights were not measured.
6. **A quiet street can be engine-bound too.** Standing on a street in Goodsprings in a real save, the main thread took about 10 ms a frame and the GPU about 6 ms, so lowering settings gained little: about 97 fps with my set, about 118 with nearly everything off.

## Recommended settings

What I run. The idea: take what is visible and cheap, leave what is expensive and hard to notice.

| Setting | Value | Cost when on | Why |
|---|---|---|---|
| Upscaler | DLSS Quality | 🔵 | Faster than native and sharp |
| Frame generation | Off | — | DLSS frame generation creates no frames with HDR on ([issue 5513](https://github.com/LootJunkieAzza/NVForever/issues/5513)) |
| Tree distance, distant objects (12 cells), distant lights | Maximum / on | 🟢 | A fuller horizon |
| Aerial perspective, night sky detail | On | 🟢 | Atmosphere for free |
| Cloud shadows, terrain parallax | On | 🟢 | Free |
| Volumetric light, terrain shadows | On | 🟡 | About 5–6 % each |
| Terrain anti-tiling, height blending | On | 🟡🟠 | Less repeating ground, softer seams |
| Light shadows | Quality | 🔴 indoors | Lamps cast shadows: 163 → 136 fps in the saloon, still far above target |
| Volumetric clouds, screen-space bounce light | Off | 🔴🟠 | Too expensive for what they add |
| Full-detail scenery, physical lighting | Off | 🟠🔴 | Same |
| Shadow resolution | 2048 | 🟡 at 4096 | 4096 costs about 3 % and is hard to tell apart |
| Heat haze, explosion blur | Off | — | Personal choice: nothing that blurs the picture |

I have since also turned on **ray-traced bounce light** (indoors and outdoors, look Faithful, lamp shadows off). The frame rates in this report for my set, including the headline figure and "Before and after", were measured without it; its cost is under [Ray tracing](#ray-tracing).

The exact keys for `NVForever.ini` (section `[Settings]`, game closed):

```ini
upscaler=DLSS
upscaler-quality=Quality
dlss-model=Default
frame-generation=off
tree-distance=1.00
distant-objects=12 cells
distant-lights=1
aerial-perspective=1
night-sky-detail=1
cloud-shadows=1
terrain-shadows=1
terrain-parallax=1
terrain-anti-tiling=1
terrain-height-blend=1
volumetric-light=1
light-shadows=Quality
shadow-resolution=2048
heat-haze=0
tweak-no-explosion-blur=1
rt-bounce-light=1
rt-bounce-light-outdoors=1
```

## Before and after

Average fps (1 % low). "Before" is my previous setup: FSR 3.1 upscaling and most extras off. It is faster because it draws less; the new set spends spare frame rate on the picture.

| Scene | Before | After |
|---|---|---|
| Goodsprings, day | 144 (88) | 119 (81) |
| Mojave stream | 157 (82) | 131 (71) |
| Lake Mead, water | 145 (75) | 118 (64) |
| Hoover Dam vista | 179 (126) | 147 (101) |
| The Strip, night | 161 (124) | 141 (104) |
| Saloon interior | 173 (140) | 133 (116) |
| Casino interior | 168 (132) | 128 (98) |
| Battle in Goodsprings, 25 against 25 | 56 (28) | 50 (27) |

**Goodsprings** (left before, right after)

![Goodsprings before and after](images/goodsprings-day.jpg)

**Hoover Dam** (left before, right after)

![Hoover Dam before and after](images/hoover-vista.jpg)

**The Strip** (left before, right after)

![The Strip before and after](images/strip-night.jpg)

## Every setting

One setting changed at a time. "What you see" links to a screenshot pair (full view on top, the area that differs most below).

### Settings that apply at once

Measured by the engine's settings sweep at Goodsprings (baseline 126 fps, 3-second windows; a change that looked real was measured twice). `±0` means the sweep could not tell it from noise. `*` marks settings the game calls experimental.

| | Setting | Change | FPS | Lost | What you see |
|---|---|---|---:|---:|---|
| 🔴 | Volumetric clouds * | Off → High | -64 | 51 % | [clear](images/settings/clouds-high.jpg) |
| 🔴 | Volumetric clouds * | Off → Performance | -38 | 30 % | [clear](images/settings/clouds-high.jpg) |
| 🔴 | Upscaler | DLSS → Off | -30 | 24 % | [clear](images/settings/upoff.jpg) |
| 🔴 | Upscaling mode | Quality → Native AA | -26 | 20 % | [subtle](images/settings/native-aa.jpg) |
| 🟠 | Screen-space bounce light * | Off → On | -14 | 11 % | [hard to see in a still](images/settings/ssgi.jpg) |
| 🟠 | Full-detail scenery | Off → 9×9 | -13 | 10 % | [hard to see in a still](images/settings/detail9.jpg) |
| 🟠 | Terrain height blending | Off → On | -11 | 9 % | [hard to see in a still](images/settings/heightblend.jpg) |
| 🟠 | Full-detail scenery | Off → 7×7 | -9 | 7 % | [hard to see in a still](images/settings/detail7.jpg) |
| 🟡 | Terrain shadows * | Off → On | -7 | 6 % | [hard to see in a still](images/settings/terrshadow.jpg) |
| 🟡 | Distant terrain and objects | Off → On | -7 | 5 % | [clear](images/settings/distlod-off.jpg) |
| 🟡 | Volumetric light * | Off → On | -6 | 5 % | [hard to see in a still](images/settings/vollight.jpg) |
| 🟡 | Light glow (HDR) | Off → On | -6 | 5 % | [subtle](images/settings/glow-off.jpg) |
| 🟡 | Terrain anti-tiling | Off → On | -6 | 4 % | [clear](images/settings/antitile.jpg) |
| 🟡 | Shadow resolution | 2048 → 4096 | -4 | 3 % | [hard to see in a still](images/settings/shadow4096.jpg) |
| 🟢 | ALCS * | Off → Quality | ±0 | ±0 | — |
| 🟢 | Blend meshes into ground | Off → On | ±0 | ±0 | [hard to see in a still](images/settings/blend.jpg) |
| 🟢 | ALCS * | Off → Performance | ±0 | ±0 | — |
| 🟢 | DLSS model | Default → J | ±0 | ±0 | — |
| 🟢 | Heat haze * | Off → On | ±0 | ±0 | [hard to see in a still](images/settings/heathaze.jpg) |
| 🟢 | Shadow filtering | Smooth → Temporal | ±0 | ±0 | — |
| 🟢 | Eye adaptation | Off → On | ±0 | ±0 | — |
| 🟢 | Neon glow | Off → On | ±0 | ±0 | [hard to see in a still](images/settings/neon-off.jpg) |
| 🟢 | Cloud shadows * | Off → On | ±0 | ±0 | [clear](images/settings/cloudshadow.jpg) |
| 🟢 | Distant objects | Off → 12 cells | ±0 | ±0 | [subtle](images/settings/distobj12.jpg) |
| 🟢 | Distant objects | Off → 8 cells | ±0 | ±0 | — |
| 🟢 | Shadow distance | 100% → 80% | ±0 | ±0 | — |
| 🟢 | Grass | Off → On | ±0 | ±0 | [hard to see in a still](images/settings/grass-off.jpg) |
| 🟢 | Night sky detail * | Off → On | ±0 | ±0 | [clear](images/settings/nightsky.jpg) |
| 🟢 | Ambient occlusion | Quality → Performance | ±0 | ±0 | — |
| 🟢 | DLSS model | Default → K | ±0 | ±0 | — |
| 🟢 | Aerial perspective * | Off → On | ±0 | ±0 | [clear](images/settings/aerial.jpg) |
| 🟢 | Mirrored reflections | Off → On | ±0 | ±0 | [clear](images/settings/mirror-off.jpg) |
| 🟢 | Water reflections | Off → On | ±0 | ±0 | [hard to see in a still](images/settings/waterrefl-off.jpg) |
| 🟢 | Tree distance | 40,000 units → 125,000 units | ±0 | ±0 | [hard to see in a still](images/settings/trees-max.jpg) |
| 🟢 | Distant lights * | Off → On | ±0 | ±0 | [hard to see in a still](images/settings/distlights.jpg) |
| 🟢 | Enhanced water effects | Off → On | ±0 | ±0 | [hard to see in a still](images/settings/waterfx-off.jpg) |
| 🟢 | Item distance | 100% → 10% | ±0 | ±0 | [hard to see in a still](images/settings/itemdist-low.jpg) |
| 🟢 | Longer sun shadows | Off → On | ±0 | ±0 | [hard to see in a still](images/settings/fine-off.jpg) |
| 🟢 | Shadow filtering | Smooth → Fast | ±0 | ±0 | — |
| 🟢 | Tree distance | 40,000 units → 2,500 units | ±0 | ±0 | — |
| 🟢 | Sharp Pip-Boy screen | Off → On | ±0 | ±0 | — |
| 🟢 | Sun shafts | Off → On | ±0 | ±0 | [hard to see in a still](images/settings/shafts-off.jpg) |
| 🟢 | Tonemapping preset | Default → AgX Neutral | ±0 | ±0 | [hard to see in a still](images/settings/tm-agx.jpg) |
| 🟢 | Object distance | 100% → 10% | ±0 | ±0 | [clear](images/settings/objdist-low.jpg) |
| 🟢 | Bloom | Off → On | ±0 | ±0 | [hard to see in a still](images/settings/bloom-off.jpg) |
| 🟢 | Tonemapping preset | Default → Desert Noir | ±0 | ±0 | [clear](images/settings/tm-noir.jpg) |
| 🟢 | Desert haze * | Off → On | ±0 | ±0 | [hard to see in a still](images/settings/deserthaze.jpg) |
| 🟢 | Sharpening | Off → On | ±0 | ±0 | [subtle](images/settings/sharpen-off.jpg) |
| 🟢 | Terrain parallax | Off → On | ±0 | ±0 | [hard to see in a still](images/settings/parallax.jpg) |
| 🟢 | Grass distance | 100% → 10% | ±0 | ±0 | [hard to see in a still](images/settings/grassdist.jpg) |
| 🟢 | Colour grade | Off → On | ±0 | ±0 | [clear](images/settings/grade-off.jpg) |
| 🟢 | Sun shadows | Quality → Performance | ±0 | ±0 | — |
| 🔵 | Ambient occlusion | Quality → Off | +5 | -4 % | [subtle](images/settings/ao-off.jpg) |
| 🔵 | Shadow distance | 100% → 0% | +7 | -5 % | [hard to see in a still](images/settings/shadowdist-0.jpg) |
| 🔵 | Sun shadows | Quality → Off | +8 | -7 % | [subtle](images/settings/sun-off.jpg) |
| 🔵 | Upscaling mode | Quality → Ultra Performance | +18 | -14 % | — |
| 🔵 | Upscaler | DLSS → Bilinear | +42 | -33 % | [clear](images/settings/bilinear.jpg) |

Slider strengths (volumetric light, parallax depth and contrast) made no difference beyond the noise, apart from volumetric light at 0 %.

Where a row reads "On → …" or "Quality → Off", a negative "lost" means the change made the game faster.

### Settings that need a restart, and middle values

One benchmark run each, Goodsprings unless marked; repeat runs of the baseline differ by about ±2 fps. "Lost" is the share of the row's starting frame rate; a negative value means the change made the game faster. As in the table above, "FPS" is the change. Both are computed from unrounded frame rates, so they can differ by one from what the rounded "before → after" values give.

| | Setting | Change | FPS | Lost | Before → after |
|---|---|---|---:|---:|---|
| 🔴 | Volumetric clouds * | Off → Normal | -53 | 40 % | 133 → 79 |
| 🔴 | DLSS model | Default → L | -36 | 27 % | 133 → 97 |
| 🔴 | DLSS model | Default → M | -27 | 20 % | 133 → 105 |
| 🔴 | Light shadows (saloon) | Off → Quality | -26 | 16 % | 163 → 136 |
| 🔴 | Physical lighting * | Off → On | -21 | 15 % | 133 → 112 |
| 🟠 | Volumetric clouds * (with physical lighting) | Off → Normal | -8 | 7 % | 112 → 104 |
| 🟡 | Light shadows (saloon) | Off → Performance | -10 | 6 % | 163 → 152 |
| 🟢 | Subsurface scattering * (with physical lighting) | Off → On | -2 | 2 % | 112 → 110 |
| 🟢 | Reflections on authored materials | Sky and room → Scene | -1 | 1 % | 133 → 131 |
| 🟢 | Upscaling mode | Quality → Performance | -1 | ±0 | 133 → 132 |
| 🟢 | Reflections on authored materials | Sky and room → Off | ±0 | ±0 | 133 → 132 |
| 🟢 | Authored materials | On → Off | ±0 | ±0 | 133 → 132 |
| 🟢 | Anisotropic filtering | On → Off | ±0 | ±0 | 133 → 133 |
| 🟢 | Smooth terrain | 4×4 → 4×4 near | ±0 | ±0 | 133 → 133 |
| 🟢 | NPC diagonal movement (battle) | Off → On | ±0 | ±0 | 53 → 53 |
| 🟢 | Foot IK (battle) | On → Off | ±0 | ±0 | 53 → 53 |
| 🟢 | Shadow distance | 100% → 60% | +2 | -1 % | 133 → 134 |
| 🟢 | Occlusion culling | On → Off | +2 | -2 % | 133 → 135 |
| 🟢 | Texture size | Full → Half | +3 | -2 % | 133 → 136 |
| 🟢 | Shadow distance | 100% → 40% | +3 | -2 % | 133 → 136 |
| 🟢 | Cloud height (with physical lighting and clouds) | Default → Highest | +3 | -2 % | 104 → 107 |
| 🔵 | Shadow distance | 100% → 20% | +3 | -3 % | 133 → 136 |
| 🔵 | Smooth terrain | 4×4 → 2×2 | +4 | -3 % | 133 → 136 |
| 🔵 | Head tracking (battle) | On → Off | +2 | -3 % | 53 → 55 |
| 🔵 | Texture size | Full → Quarter | +4 | -3 % | 133 → 137 |
| 🔵 | Actor distance (battle) | 100% → 10% | +2 | -3 % | 53 → 55 |
| 🔵 | Upscaling mode | Quality → Balanced | +5 | -3 % | 133 → 137 |
| 🔵 | Smooth terrain | 4×4 → Off | +7 | -5 % | 133 → 139 |
| 🔵 | Upscaler | DLSS → FSR 3.1 | +10 | -8 % | 133 → 143 |
| 🔵 | Upscaler | DLSS → SGSR 2 | +36 | -27 % | 133 → 168 |

### Anti-aliasing without upscaling

"Lost" is compared with anti-aliasing off.

| | Mode | FPS | Lost | Average fps |
|---|---|---:|---:|---:|
| — | Off | — | — | 146 |
| 🟢 | FXAA | ±0 | ±0 | 145 |
| 🟡 | SMAA | -5 | 3 % | 141 |
| 🟡 | TAA | -8 | 5 % | 138 |
| 🟠 | 2× | -19 | 13 % | 127 |
| 🔴 | 4× | -45 | 31 % | 100 |
| 🔴 | 8× | -78 | 53 % | 68 |

## Ray tracing

The engine's benchmark never switched ray tracing on (its log says `off`), so these come from normal play: 45 seconds, median frame time, two runs each. The log confirms whether ray tracing was on. **These numbers are not comparable with the tables above**, only with each other.

The outdoor rows were measured from a save, standing on a street in Goodsprings. An earlier version of this table measured them from a new game, where a DLC message box stayed open during most of each run; those numbers were wrong and are replaced. The indoor rows were measured at the start point.

| Place | Setting | Frame time, run 1 / run 2 | ≈ FPS |
|---|---|---|---:|
| Goodsprings, outdoors | Ray tracing off | 10.2 / 10.7 ms | 95 |
| Goodsprings, outdoors | Bounce light, indoors and outdoors | 10.2 / 10.5 ms | 97 |
| Goodsprings, outdoors | Same, look Softer | 10.3 / 10.4 ms | 97 |
| Goodsprings, outdoors | Same, look Pronounced | 10.4 / 10.2 ms | 97 |
| Doc's house, indoors | Ray tracing off | 6.6 / 6.8 ms | 150 |
| Doc's house, indoors | Bounce light | 6.7 / 6.6 ms | 150 |
| Doc's house, indoors | Bounce light + lamp shadows | 7.0 / 6.8 ms | 145 |

At the outdoor spot the frame rate is held by the engine's main thread, not the GPU, so the differences between the outdoor rows are within the noise.

**Screen-space reflections** could not be measured: they need a PBR material pack, and the base game has none.

## The game's own presets

The engine's presets at Goodsprings, for reference (they do not include my upscaling choice).

| Preset | Avg FPS | 1 % low |
|---|---:|---:|
| Low | 138 | 87 |
| Steam Deck | 119 | 80 |
| Medium | 116 | 80 |
| High | 107 | 68 |
| Very High | 101 | 55 |

## Test machine

| | |
|---|---|
| Laptop | Lenovo Legion 5 15AKP10, performance mode, on AC power |
| CPU | AMD Ryzen AI 7 350 |
| GPU | NVIDIA GeForce RTX 5070 Laptop, 8 GB, driver 621.47, up to 115 W |
| RAM | 24 GB DDR5 |
| Display | 2560×1600, 165 Hz, HDR OLED |
| OS | Windows 11 |
| Engine | NVForever 0.10.2 (commit 5a3073b), Vulkan |
| Game | Fallout: New Vegas, Steam, all DLC, no mods |

## Method

- The engine's own benchmark: `--benchmark <scene> --benchmark-settings stored`, on a temporary copy of the settings, one scene per process, never two at once.
- Settings that apply at once: `--benchmark-sweep short --benchmark-sweep-baseline stored`.
- Borderless window at 2560×1600, uncapped, performance power mode, no third-party overlays.
- The baseline for single-setting runs has DLSS Quality on and most extras off; the sweep draws the engine's performance overlay.
- The benchmark draws no generated frames and outputs no HDR. In the game V-Sync and HDR change the numbers.
- Only the battle scene (25 against 25) has characters. Real play in the open is heavier than these scenes; a typical fight with a few enemies was not measured. Standing on a street in Goodsprings in a real save gave about 97 fps with my set, against 119 in the benchmark scene (which was measured without ray tracing).
- Screenshots are SDR, so the game looks different on an HDR screen. Clouds and water move between runs, which adds some difference of its own.

---

NVForever is a separate open-source project; this page is not part of it. Fallout: New Vegas and its artwork belong to Bethesda Softworks; the screenshots are here only to compare settings. No game files or text are included.
