# Movie Duels SP Rend2 – Naboo Theed Large-World Support and Manual Reimplementation Guide

This guide describes every change made in the fork `MD-SP-Rend2-tworld-support` (branch `theed-rend2-mdsp`) so that the Naboo
Theed map loads and renders in Movie Duels' single-player Rend2 renderer (`shared/rd-rend2` + `code/rd-rend2`). The
work is a port of the OpenJK multiplayer fork (`OpenJK-Rend2-tworld-support`, branch `theed-rend2-openjk`), whose guide
(`docs/THEED_REND2_OPENJK_MANUAL_PORTING_GUIDE.md` in that fork) explains the cooked-world renderer itself in full;
this guide repeats what a Movie Duels maintainer needs and details what is different in Movie Duels. Every change is
marked in the source with `// [THEED-MDSP-NNN] BEGIN` / `END` (or a one-line `[THEED-MDSP-NNN]` comment).

---

## A. Overview

| | |
|---|---|
| Upstream | https://github.com/MovieDuels/MovieDuels-SJE-SP-Rend2, branch `master` |
| Base commit | `540d1e39366646fece8b5d19162f6337829c9c0f` (2026-11-18, "Removed old and unused launcher code and assets.") |
| Fork branch | `theed-rend2-mdsp` |
| Fork commit | `953644e` |
| Renderer | `shared/rd-rend2` (shared sources) + `code/rd-rend2` (SP `tr_init.cpp`, Ghoul2, CMake); DLL `MovieDuels-rdsp-rend2_x86_64.dll` |
| Source of the port | OpenJK fork commit `137366c5` (itself a port of NicJK `rd-vulkan/tr_tworld.cpp`, engine `c57fef57b`) |
| Map | Naboo Theed beta 11.1 (`zz_naboo_theed_beta_11_1_map.pk3`, `zz_naboo_theed_beta_11_2_textures.pk3`) |

Naboo Theed draws almost nothing through its BSP (collision and six sky faces): the city is a cooked static world
(`maps/naboo_theed.tworld`, 3,046 meshes, 76,954 placements, 14.1 M vertices) with 2,018 `.dds` textures. Stock Rend2
(Movie Duels' included) has neither a `.dds` loader nor a cooked-world pass; both are added.

---

## B. Limitations of Movie Duels' Rend2 found with this map

| Limitation | Effect | Change |
|---|---|---|
| No `.dds` loader; BC7 only with Rend2's own BPTC compression | No texture of the map loads | 001 |
| No cooked-world path | Only the sky is drawn | 002, 003, 004 |
| `r_dynamicGlow` is on by default (OpenJK: off): the main target has a second colour buffer (glow) that every shader must write | A shader that writes only colour 0 leaves the glow buffer undefined; the glow pass blurs it into a white haze | 004 |
| Draws issued directly from a surface function do not reach the view's final image (the view's own draw items set their framebuffers) | The solid city is invisible; only the deferred blended pass (lamps, glass) shows | 006 |
| Image names of 64+ characters end the level (`R_CreateImage` ERR_DROP) | Custom models with long paths stop the game | 005 |
| Release builds start only from `MovieDuels-Launcher.exe` (`shared/sys/sys_main.cpp`, `Sys_RequireLauncher`) | A self-built release exe cannot be started directly for tests; Debug builds can | not changed |
| Video memory: Movie Duels' own assets leave much less free | 441–490 MB free after loading Theed on an 8 GB RTX 2070 (OpenJK: about 3 GB) | not changed |

---

## C. The changes, one by one

### THEED-MDSP-001 — DDS textures (`shared/rd-rend2/tr_image.cpp`, `tr_local.h`)

Same as OpenJK 001: `R_LoadDDSImage` (BC1/BC3/BC7 with mip chains, R16 / RG16 data textures; BC7 when
`GL_ARB_texture_compression_bptc` is present), tried first in `R_FindImageFile` (not for HDR, cube maps or
normal-height maps); `IMGFLAG_THEED_DDS = 0x8000`; anisotropic filtering of `.dds` images capped by
`r_ddsMaxAnisotropy` (default 2) in the loader and in `GL_TextureMode`. Movie Duels has no `IMGFLAG_HDR_LIGHTMAP`, so
the HDR check uses `IMGFLAG_HDR` only. The SP `ri.Cvar_Get` takes three arguments (no description).

### THEED-MDSP-002 — Hooks

| Where | What |
|---|---|
| `shared/rd-rend2/tr_local.h` `surfaceType_t` | `SF_TWORLD` after `SF_WEATHER`; prototypes before `R_AddDrawSurf` |
| `shared/rd-rend2/tr_surface.cpp` `rb_surfaceTable` | `RB_SurfaceTWorld` |
| `shared/rd-rend2/tr_bsp.cpp` `RE_LoadWorldMap` | `R_LoadTWorld( name )` after `tr.world = world` |
| `shared/rd-rend2/tr_world.cpp` end of `R_AddWorldSurfaces` | `R_AddTWorldSurface()` unless a depth-shadow, shadow-cascade or point-shadow view |
| `shared/rd-rend2/tr_backend.cpp` `RB_RenderDrawSurfList`, after `RB_SubmitRenderPass` | `RB_TWorldDeferred()` unless `backEnd.depthFill` |
| `shared/rd-rend2/tr_light.cpp` `R_SetupEntityLighting` | `R_TWorldEntityLight( ent )` when the BSP has no light grid |
| `code/rd-rend2/tr_init.cpp` `RE_Shutdown` | `R_TWorldShutdown()` |
| `code/rd-rend2/CMakeLists.txt` | `tr_tworld.cpp` in the source list (003) |

### THEED-MDSP-003 — The cooked-world renderer (`shared/rd-rend2/tr_tworld.cpp`)

Generated from the OpenJK fork's `codemp/rd-rend2/tr_tworld.cpp` by `tools/theed/sync_from_openjk.py`, so both forks
keep one implementation. The script changes only the interface:

- `ri.Cvar_Get( name, value, flags, description )` → `TW_Cvar_Get`, a macro for the three-argument SP `ri.Cvar_Get`.
- `ri.Hunk_Alloc`, `ri.Hunk_AllocateTempMemory`, `ri.Hunk_FreeTempMemory` → the SP renderer's own `Hunk_Alloc`,
  `Hunk_AllocateTempMemory`, `Hunk_FreeTempMemory`.
- `TW_DEFER_OPAQUE_DEFAULT "1"` (006).
- Markers renamed to `THEED-MDSP-`.

Everything else is identical to OpenJK 003: one shared vertex buffer (36 bytes per vertex) and index buffer, instanced
draws with base instance, per-pass instance and uniform buffers, three programs (solid without `discard`,
alpha-tested, flat), the depth prepass for solid materials, worker-thread culling, the GL state handling that keeps
Rend2's caches valid, and restoring the vertex array GL actually had bound (Rend2 clears `tr.globalVao` on a
renderer restart). To update after a change in the OpenJK fork:

```
python tools/theed/sync_from_openjk.py <path to OpenJK-Rend2-tworld-support>
```

### THEED-MDSP-004 — Shaders (`shared/rd-rend2/glsl/tworld.glsl`, `tools/theed/vk_to_gl_tworld.py`)

Generated from NicJK's Vulkan shaders exactly as in OpenJK 004 (the converter is the same; see that guide for the
full conversion table). The part that matters most for Movie Duels: the converter wraps the original `main` as
`tw_main` and adds `layout(location = 1) out vec4 out_Glow`, written black (`vec4( 0, 0, 0, alpha )`) after the
shading. Movie Duels' Rend2 shaders write `out_Glow` for `r_dynamicGlow`, which is on by default here; without it the
glow buffer keeps undefined data under the city.

### THEED-MDSP-005 — Over-long image names (`shared/rd-rend2/tr_image.cpp`)

`R_FindImageFile` returns NULL with a warning for names of 64 characters or more instead of letting `R_CreateImage`
end the level.

### THEED-MDSP-006 — Opaque pass after the view's sorted draws (`tr_tworld.cpp`, `r_tworldDeferOpaque`)

In OpenJK the opaque pass is drawn directly from its surface function, before Rend2's sorted draw items. In Movie
Duels that output does not reach the view's final image: the city stayed invisible while the blended pass (drawn
after `RB_SubmitRenderPass`) showed. With `r_tworldDeferOpaque 1` both passes are drawn from `RB_TWorldDeferred`,
after the view's sorted draws; the depth test still orders the city against everything else. Movie Duels defaults to
1 (`TW_DEFER_OPAQUE_DEFAULT`), OpenJK to 0 (drawing first lets the city fill the depth buffer before Rend2's own
surfaces).

Measured (Debug build, view `3031 4291 140 -167`, same session): `r_tworldDeferOpaque 1` shows the full city;
`r_tworldDeferOpaque 0` shows only lamps, glass and haze.

### THEED-MDSP-008 — Skip the BSP walk for a trivial world (`shared/rd-rend2/tr_world.cpp`)

Ported by hand from THEED-OPENJK-008. Theed's `.bsp` holds six sky faces and a tree of millions of nodes built from its
collision brushes, without visibility data. When the world has at most 64 surfaces and merged surfaces and more than
65,536 nodes, `R_MarkLeaves` and `R_RecursiveWorldNode` are skipped, every surface is marked visible, and the root
node's bounds go into the view's visible bounds. In the OpenJK fork this saved about 5 ms per frame. (The OpenJK fork's
frame profiler, THEED-OPENJK-007, is not ported; its number is left unused here.)

### THEED-MDSP-009 — Batched shading by material (`tr_tworld.cpp`, cvar `r_tworldIndirectShading`, default 1)

Comes with `sync_from_openjk.py` from THEED-OPENJK-009: with the depth prepass, the opaque ranges are sorted by
material and each material's ranges are drawn as one `glMultiDrawElementsIndirect` call after one setup. In the
OpenJK fork it saved 1–2.5 ms per frame with identical images.

---

## D. Manual reimplementation in upstream Movie Duels (step by step)

1. `shared/rd-rend2/tr_local.h`: `IMGFLAG_THEED_DDS`, `SF_TWORLD`, the seven prototypes.
2. `shared/rd-rend2/tr_image.cpp`: `R_LoadDDSImage` before `R_FindImageFile`; the long-name check and the DDS call
   in `R_FindImageFile`; the anisotropy cap in `GL_TextureMode`.
3. The six hooks of 002 (`tr_surface.cpp`, `tr_bsp.cpp`, `tr_world.cpp`, `tr_backend.cpp`, `tr_light.cpp`,
   `code/rd-rend2/tr_init.cpp`).
4. Copy `tools/theed/sync_from_openjk.py` and run it against the OpenJK fork, or copy `tr_tworld.cpp` and
   `glsl/tworld.glsl` from this fork; add `tr_tworld.cpp` to `code/rd-rend2/CMakeLists.txt`.
5. Re-run CMake configure (the GLSL list is a glob) and build `MovieDuels-rdsp-rend2_x86_64`.
6. Load the map: the console must show `R_LoadTWorld: cooked-world programs ready (base instance)` and
   `R_LoadTWorld: loaded; 0 GL errors`.

Points that are easy to get wrong in Movie Duels: keep `r_tworldDeferOpaque` at 1, and keep the `out_Glow` output in
the shader; either mistake leaves the city invisible or under a white haze.

---

## E. Measured performance

Test PC: Intel Core i7-7700, NVIDIA GeForce RTX 2070 (driver 621.01), 16 GB RAM, Windows 11, 1920×1080 window,
Movie Duels' default renderer options, `fs_game MD` with Movie Duels' data.

**Release build (RelWithDebInfo), ten views, no bots (single player), 2 NPCs spawned per city view.** Release builds
of Movie Duels quit unless `MovieDuels-Launcher.exe` started them (`Sys_RequireLauncher`, it checks the
`MOVIEDUELS_LAUNCHER` environment variable the launcher sets); the test runs set that variable the same way.

| Settings | splash | s0 | s1 | s2 | s3 | hall | avenue | market | court | overview | free VRAM at load |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Debug build, Movie Duels defaults | 14.4 | 13.8 | 14.3 | 18.7 | 22.0 | 19.8 | 19.9 | 19.9 | 20.3 | 27.8 | 533 MB |
| Release, Movie Duels defaults | 16.5 | 21.5 | 19.3 | 24.0 | 21.4 | 18.8 | 20.2 | 20.2 | 21.2 | 27.5 | 464 MB |
| Release, OpenJK's settings (no SSAO, SMAA, cube maps, glow, forced sun) | 21.4 | 22.2 | 19.2 | 25.3 | 22.3 | 20.1 | 21.2 | 20.9 | 23.0 | 29.0 | 480 MB |
| **Release, Movie Duels defaults, `r_picmip 1`** | 46.5 | 48.7 | 49.9 | 49.5 | 49.2 | 46.3 | 48.5 | 49.8 | 48.9 | 49.5 | 1489 MB |
| **Release, OpenJK's settings, `r_picmip 1`** | 55.9 | 60.1 | 49.5 | 65.6 | 55.8 | 44.2 | 49.0 | 54.9 | 62.6 | 72.5 | 1518 MB |

(average fps; 1 % lows in `ab_mdsp_rel_*.txt` of the test folder.)

**Why Movie Duels was slow: video memory, not the build or the port.** The Debug build was only a few percent slower
than the release build. With the cooked world's drawing skipped (`r_tworldDebugSkip 1`) a frame still took 45 ms,
with or without the BSP world, entities, weather or the 2D layer; `com_speeds` put all of it in the renderer, the GPU
was 80-87 % busy and 7.4-7.5 of 8 GB were in use. Movie Duels' own models and textures take about 2.5 GB more than
OpenJK's base game (OpenJK leaves about 3 GB free with the same map), so an 8 GB card overflows and the driver moves
memory over PCIe every frame. `r_picmip 1` halves only the non-DDS textures (the cooked world's `.dds` files are
loaded without picmip, so the map keeps full-size textures), frees about 1 GB and brings the same views to 45-72 fps.
The remaining gap to OpenJK comes from Movie Duels' extra effects (SSAO, SMAA, cube maps, glow) and the deferred
opaque pass (006).

The OpenJK fork, with the same `tr_tworld.cpp` and shaders, measures 56-131 fps average per view with 31 bots on the same
PC (see its guide).

Baseline: Movie Duels' stock Rend2 has no `.dds` or cooked-world support; on Theed it draws only the sky (as stock
OpenJK Rend2 does; not run separately in Movie Duels).

---

## F. Build instructions

```
cmake -S MD-SP-Rend2-tworld-support -B MD-SP-Rend2-tworld-support-build -G "Visual Studio 17 2022" -A x64
cmake --build MD-SP-Rend2-tworld-support-build --config RelWithDebInfo --target MovieDuels-SP.x86_64 MovieDuels-gamex86_64 MovieDuels-rdsp-rend2_x86_64
```

Test install: copy `MovieDuels-SP.x86_64.exe`, `MovieDuels-gamex86_64.dll`, `MovieDuels-rdsp-rend2_x86_64.dll`
(and `MovieDuels-rdsp_x86_64.dll`) with `MovieDuels-SDL2.dll` and the OpenAL DLLs to a test folder; the two Theed pk3s
go to `<test folder>/MD/`. Start with `+set fs_basepath <JA GameData> +set fs_homepath <test folder> +set fs_game MD
+set cl_renderer MovieDuels-rdsp-rend2 +set com_hunkmegs 1024 +devmap naboo_theed`.

---

## G. Known limitations

- On 8 GB cards Movie Duels needs `r_picmip 1` (see E); without it the card runs out of video memory and the game
  drops to about 20 fps.
- A release build leaves one GL error (0x502, invalid operation) after loading Theed; the Debug build leaves none.
  The map draws correctly; not traced yet.
- The opaque pass is drawn after Rend2's own surfaces (006), so the city does not fill the depth buffer before them.
- The cooked world does not glow and is not in Rend2's dynamic sun-shadow maps (its sun shadows are baked).
- Everything listed under G in the OpenJK guide applies here as well.

---

## H. Checklist

- [x] `.dds` textures load
- [x] Theed loads in Movie Duels SP: 3,046 meshes, 76,954 placements, side files, programs ready, 0 GL errors
- [x] City drawn (opaque pass deferred, glow buffer written)
- [x] Same cooked-world code as the OpenJK fork, regenerated by `sync_from_openjk.py`
- [ ] Release-build benchmark, 31-bot comparison
- [x] Published fork on GitHub: https://github.com/jdmter1991/MD-SP-Rend2-tworld-support (fork of MovieDuels/MovieDuels-SJE-SP-Rend2)
