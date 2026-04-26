# MB64 to coopdx Mapping Table

**Version:** 1.0  
**Date:** 2026-04-25  
**Purpose:** Contract for the MB64 → coopdx converter. Every mapping in this document must be implemented by the converter.

## Table of Contents

1. [Tile Type Mapping](#1-tile-type-mapping)
2. [Material/Theme Mapping](#2-materialtheme-mapping)
3. [Object Type Mapping](#3-object-type-mapping)
4. [Collision Surface Type Mapping](#4-collision-surface-type-mapping)
5. [Face Culling Logic](#5-face-culling-logic)
6. [Coordinate System Conversion](#6-coordinate-system-conversion)
7. [Boundary/Water Mapping](#7-boundarywater-mapping)
8. [Imbue System Mapping](#8-imbue-system-mapping)

---

## 1. Tile Type Mapping

MB64 tiles are placed on a 64×64×64 grid. Each tile has a type (5-bit field), which determines its geometry. The converter must emit SM64 collision triangles (via `COL_VERTEX` / `COL_TRI`) and display list geometry for each tile.

### Tile Type Enum Values

| Index | Constant | Name | Geometry Source | Notes |
|-------|----------|------|----------------|-------|
| 0 | `TILE_TYPE_EMPTY` | Empty | — | No tile placed. Converter outputs nothing. |
| 1 | `TILE_TYPE_BLOCK` *(deprecated)* | Block (unused) | — | Legacy alias, no geometry. |
| 2 | `TILE_TYPE_SLOPE` | Slope | `mb64_terrain_slope` | 3 quads + 2 tris |
| 3 | `TILE_TYPE_DSLOPE` | Downward Slope | `mb64_terrain_dslope` | 3 quads + 2 tris |
| 4 | `TILE_TYPE_SLAB` | Bottom Slab | `mb64_terrain_bottomslab` | 6 quads, half-height (Y=0..8) |
| 5 | `TILE_TYPE_DSLAB` | Top Slab | `mb64_terrain_topslab` | 6 quads, half-height (Y=8..16) |
| 6 | `TILE_TYPE_CORNER` | Outer Corner | `mb64_terrain_corner` | 1 quad + 4 tris |
| 7 | `TILE_TYPE_DCORNER` | Down Outer Corner | `mb64_terrain_dcorner` | 1 quad + 4 tris |
| 8 | `TILE_TYPE_ICORNER` | Inner Corner | `mb64_terrain_icorner` | 3 quads + 4 tris |
| 9 | `TILE_TYPE_DICORNER` | Down Inner Corner | `mb64_terrain_dicorner` | 3 quads + 4 tris |
| 10 | `TILE_TYPE_SCORNER` | Sloped Corner | `mb64_terrain_scorner` | 0 quads + 4 tris |
| 11 | `TILE_TYPE_DSCORNER` | Down Sloped Corner | `mb64_terrain_dscorner` | 0 quads + 4 tris |
| 12 | `TILE_TYPE_ISCORNER` | Inverted Sloped Corner | `mb64_terrain_iscorner` | 3 quads + 4 tris |
| 13 | `TILE_TYPE_DISCORNER` | Down Inverted Sloped Corner | `mb64_terrain_discorner` | 3 quads + 4 tris |
| 14 | `TILE_TYPE_UGENTLE` | Upper Gentle Slope | `mb64_terrain_ugentle` | 6 quads + 2 tris |
| 15 | `TILE_TYPE_DUGENTLE` | Down Upper Gentle Slope | `mb64_terrain_dugentle` | 6 quads + 2 tris |
| 16 | `TILE_TYPE_LGENTLE` | Lower Gentle Slope | `mb64_terrain_lgentle` | 3 quads + 2 tris |
| 17 | `TILE_TYPE_DLGENTLE` | Down Lower Gentle Slope | `mb64_terrain_dlgentle` | 3 quads + 2 tris |
| 18 | `TILE_TYPE_BLOCK` | Full Block | `mb64_terrain_fullblock` | 6 quads |
| 19 | `TILE_TYPE_SSLOPE` | Vertical Slope | `mb64_terrain_sslope` | 3 quads + 2 tris |
| 20 | `TILE_TYPE_SSLAB` | Vertical Slab | `mb64_terrain_vslab` | 6 quads, half-depth (Z=0..8) |
| 21 | `TILE_TYPE_CULL` | Cull Marker | — | Non-rendered marker for culling. No geometry output. |
| 22 | `TILE_TYPE_TROLL` | Intangible Tile | `mb64_terrain_fullblock` | Visually full block but intangible for rendering. Geometry IS emitted for collision. |
| 23 | `TILE_TYPE_FENCE` | Fence | `mb64_terrain_fence` | 2 quads (theme-dependent texture), uses `mb64_fence_texs`. Special collision in `mb64_terrain_fence_col` (SURFACE_NO_CAM_COLLISION). |
| 24 | `TILE_TYPE_POLE` | Pole | `mb64_terrain_pole` | 6 quads (4 side + top + bottom), theme-dependent texture, `MAT_VP_MESH` material. |
| 25 | `TILE_TYPE_BARS` | Iron Mesh | Multiple quad lists | Connection-dependent rendering. Uses `mb64_terrain_bars_connected_quads` for connected faces, `mb64_terrain_bars_unconnected_quad` for unconnected back, `mb64_terrain_bars_center_quads` for top/bottom. Theme-dependent texture via `mb64_bar_texs`. SURFACE_VANISH_CAP_WALLS. |
| 26 | `TILE_TYPE_WATER` | Water | `mb64_terrain_water_quadlists[]` | 3 variants: shallow (Y=0..14), full (Y=0..16), top (Y=14..16). MAT_TRANSPARENT. Used as standalone water block. |

### Coordinate System for Tile Vertices

All vertex coordinates in terrain data use **s8 values in a 0–16 local grid** relative to the tile's bounding box. The full block spans:
- X: 0–16 (left to right)
- Y: 0–16 (bottom to top)
- Z: 0–16 (front to back, positive Z = toward viewer)

The converter transforms these to world coordinates using:
```
world_x = grid_x * TILE_SIZE + (vx - 8) * 16
world_y = tile_base_y * TILE_SIZE + vy * 16
world_z = grid_z * TILE_SIZE + (vz - 8) * 16
```
where `vx/vy/vz` are the local s8 vertex coordinates and `TILE_SIZE = 256`.

### Faceshape Classification

Each polygon face has a `faceshape` field from this enum:

| Value | Constant | Description |
|-------|----------|-------------|
| 0 | `MB64_FACESHAPE_FULL` | Full face (always rendered) |
| 1 | `MB64_FACESHAPE_POLETOP` | Pole top face |
| 2 | `MB64_FACESHAPE_TRI_1` | Triangle, slope variant 1 |
| 3 | `MB64_FACESHAPE_TRI_2` | Triangle, slope variant 2 |
| 4 | `MB64_FACESHAPE_DOWNTRI_1` | Downward triangle variant 1 |
| 5 | `MB64_FACESHAPE_DOWNTRI_2` | Downward triangle variant 2 |
| 6 | `MB64_FACESHAPE_HALFSIDE_1` | Vertical slab side variant 1 |
| 7 | `MB64_FACESHAPE_HALFSIDE_2` | Vertical slab side variant 2 |
| 8 | `MB64_FACESHAPE_TOPTRI` | Top triangle |
| 9 | `MB64_FACESHAPE_TOPHALF` | Top half |
| 16 | `MB64_FACESHAPE_BOTTOMSLAB_PRI` | Bottom slab priority (start) |
| 16–18 | `MB64_FACESHAPE_UPPERGENTLE_1/2`, `BOTTOMSLAB` | Upper gentle slopes + bottom slab |
| 20–21 | `MB64_FACESHAPE_LOWERGENTLE_1/2` | Lower gentle slopes |
| 32 | `MB64_FACESHAPE_TOPSLAB_PRI` | Top slab priority (start) |
| 32–34 | `MB64_FACESHAPE_DOWNUPPERGENTLE_1/2`, `TOPSLAB` | Down upper gentle + top slab |
| 36–37 | `MB64_FACESHAPE_DOWNLOWERGENTLE_1/2` | Down lower gentle slopes |
| 64 | `MB64_FACESHAPE_EMPTY` | Empty face (not rendered) |
| 65–67 | `MB64_FACESHAPE_EMPTY_0/1/2` | Empty with UV rotation variants |

Faces with `faceshape & 0x40 != 0` or `faceshape & 0x80 != 0` are always considered empty.

### Growth Types

| Value | Constant | Purpose |
|-------|----------|---------|
| 0 | `MB64_GROWTH_NONE` | No growth geometry |
| 1 | `MB64_GROWTH_FULL` | Full block growth |
| 2 | `MB64_GROWTH_NORMAL_SIDE` | Normal side growth |
| 3 | `MB64_GROWTH_HALF_SIDE` | Vertical slab side growth |
| 4 | `MB64_GROWTH_UNDERSLOPE_CORNER` | Underslope corner growth |
| 5 | `MB64_GROWTH_DIAGONAL_SIDE` | Diagonal side growth |
| 6 | `MB64_GROWTH_VSLAB_SIDE` | Vertical slab middle face |
| 7 | `MB64_GROWTH_UNCONDITIONAL` | Always render growth |
| 16+ | `MB64_GROWTH_SLOPE_SIDE_*/GENTLE_SIDE_*` | Slope decal types |

### Detailed Geometry Per Tile Type

#### TILE_TYPE_BLOCK (Index 18) — Full Block
- **Quads:** 6 — TOP(Y+), DOWN(Y−), POS_X(X+), NEG_X(X−), POS_Z(Z+), NEG_Z(Z−)
- **Triangles:** 0
- **Vertex layout:** Full 16×16×16 cube: `{16,16,16},{16,16,0},{0,16,16},{0,16,0}` (top), `{16,0,16},{0,0,16},{16,0,0},{0,0,0}` (bottom), etc.
- **Faceshapes:** All `MB64_FACESHAPE_FULL`
- **Growth:** TOP=FULL, sides=NORMAL_SIDE, bottom=NONE
- **coopdx output:** 6 quads → 12 triangles (2 per quad) in collision data, 6 quad display lists

#### TILE_TYPE_SLOPE (Index 2)
- **Quads:** 3 — TOP diagonal, BOTTOM full, BACK full
- **Triangles:** 2 — POS_X triangle TRI_1, NEG_X triangle TRI_2
- Top face goes diagonally from `{16,0,16}` to `{16,16,0}` to `{0,0,16}` to `{0,16,0}`
- BACK face at Z=0 is solid
- **coopdx output:** 3 quads + 2 tris → 8 triangles in collision

#### TILE_TYPE_DSLOPE (Index 3) — Downward Slope
- **Quads:** 3 — TOP full, BACK full, BOTTOM diagonal
- **Triangles:** 2 — POS_X DOWNTRI_1, NEG_X DOWNTRI_2
- Inverted: top is flat, bottom slopes up

#### TILE_TYPE_SLAB (Index 4) — Bottom Slab
- **Quads:** 6 — TOP at Y=8, BOTTOM at Y=0, 4 sides from Y=0 to Y=8
- **Triangles:** 0
- Half-height slab (bottom half of block, Y range 0–8 in local coords)
- TOP face uses `MB64_FACESHAPE_EMPTY` (culling relies on adjacent comparison)

#### TILE_TYPE_DSLAB (Index 5) — Top Slab
- **Quads:** 6 — TOP at Y=16, BOTTOM at Y=8, 4 sides from Y=8 to Y=16
- Half-height slab (top half of block, Y range 8–16)

#### TILE_TYPE_CORNER (Index 6) — Outer Corner
- **Quads:** 1 — BOTTOM at Y=0 (full quad)
- **Triangles:** 4 — 2 TOP triangles (EMPTY_2 and EMPTY_0, forming diagonal top), NEG_X TRI_2, NEG_Z TRI_1
- Diagonal top face from `{0,0,16}` to `{16,0,16}` to `{0,16,0}` + `{0,16,0}` to `{16,0,16}` to `{16,0,0}`
- **coopdx output:** 1 quad + 4 tris → 6 triangles

#### TILE_TYPE_DCORNER (Index 7) — Down Outer Corner
- **Quads:** 1 — TOP at Y=16 (full quad)
- **Triangles:** 4 — 2 BOTTOM triangles (EMPTY_2 and EMPTY_0), NEG_X DOWNTRI_2, NEG_Z DOWNTRI_1

#### TILE_TYPE_ICORNER (Index 8) — Inner Corner
- **Quads:** 3 — BOTTOM, BACK, RIGHT (forming an L-shaped wall)
- **Triangles:** 4 — 2 TOP triangles (EMPTY_0 and EMPTY_2), POS_X TRI_1, POS_Z TRI_2

#### TILE_TYPE_DICORNER (Index 9) — Down Inner Corner
- **Quads:** 3 — TOP, BACK, RIGHT
- **Triangles:** 4 — POS_X DOWNTRI_1, POS_Z DOWNTRI_2, 2 BOTTOM triangles (EMPTY_0 and EMPTY_2)

#### TILE_TYPE_SCORNER (Index 10) — Sloped Corner
- **Quads:** 0
- **Triangles:** 4 — TOP (EMPTY_2), BOTTOM (TOPTRI), NEG_X TRI_2, NEG_Z TRI_1
- Pure triangle geometry, no quad faces

#### TILE_TYPE_DSCORNER (Index 11) — Down Sloped Corner
- **Quads:** 0
- **Triangles:** 4 — BOTTOM (EMPTY_2), TOP (TOPTRI), RIGHT DOWNTRI_2, BACK DOWNTRI_1

#### TILE_TYPE_ISCORNER (Index 12) — Inverted Sloped Corner
- **Quads:** 3 — BOTTOM, BACK, RIGHT (L-shaped interior)
- **Triangles:** 4 — TOP (TOPTRI), TOP SLOPE (EMPTY_2), POS_X TRI_1, POS_Z TRI_2

#### TILE_TYPE_DISCORNER (Index 13) — Down Inverted Sloped Corner
- **Quads:** 3 — TOP, BACK, RIGHT
- **Triangles:** 4 — POS_X DOWNTRI_1, POS_Z DOWNTRI_2, BOTTOM (TOPTRI), BOTTOM SLOPE (EMPTY_2)

#### TILE_TYPE_UGENTLE (Index 14) — Upper Gentle Slope
- **Quads:** 6 — TOP diagonal, BOTTOM full, BACK full, POS_Z BOTTOMSLAB decal, POS_X/BOTTOMSLAB decal, NEG_X BOTTOMSLAB decal
- **Triangles:** 2 — POS_X UPPERGENTLE_1 decal tri, NEG_X UPPERGENTLE_2 decal tri
- Rises from Y=8 at front (Z=16) to Y=16 at back (Z=0)

#### TILE_TYPE_DUGENTLE (Index 15) — Down Upper Gentle Slope
- **Quads:** 6 — TOP full, BACK full, BOTTOM diagonal, POS_Z TOPSLAB, POS_X TOPSLAB, NEG_X TOPSLAB
- **Triangles:** 2 — POS_X DOWNUPPERGENTLE_1, NEG_X DOWNUPPERGENTLE_2

#### TILE_TYPE_LGENTLE (Index 16) — Lower Gentle Slope
- **Quads:** 3 — TOP diagonal, BOTTOM full, BACK BOTTOMSLAB
- **Triangles:** 2 — POS_X LOWERGENTLE_1, NEG_X LOWERGENTLE_2
- Rises from Y=0 at front to Y=8 at back

#### TILE_TYPE_DLGENTLE (Index 17) — Down Lower Gentle Slope
- **Quads:** 3 — TOP full, BACK TOPSLAB, BOTTOM diagonal
- **Triangles:** 2 — POS_X DOWNLOWERGENTLE_1, NEG_X DOWNLOWERGENTLE_2

#### TILE_TYPE_SSLOPE (Index 19) — Vertical Slope
- **Quads:** 3 — BACK full, RIGHT full, POS_Z diagonal (EMPTY, DIAGONAL_SIDE growth)
- **Triangles:** 2 — TOP (TOPTRI), BOTTOM (TOPTRI)
- 45° diagonal wall through the block

#### TILE_TYPE_VSLAB (Index 20) — Vertical Slab
- **Quads:** 6 — TOP half (Y+, Z 0–8), BOTTOM half (Y−, Z 0–8), POS_X side (HALFSIDE_1), NEG_X side (HALFSIDE_2), POS_Z face (EMPTY, VSLAB_SIDE), NEG_Z back (FULL)
- Half-depth slab (front-to-back depth 0–8 in local Z coords)

#### TILE_TYPE_CULL (Index 21) — Cull Marker
- **No geometry** — acts as an invisible collision/culling barrier
- converter must NOT emit any vertices or triangles for cull tiles

#### TILE_TYPE_TROLL (Index 22) — Intangible Tile
- **Geometry:** Same as full block (6 quads)
- **Special:** During MB64 rendering, TROLL tiles are invisible (`mb64_build_collision_type == 0` skips the cull skip). For collision building, they ARE solid.
- **coopdx mapping:** Emit full collision surface BUT no display list geometry (intangible visuals)

#### TILE_TYPE_FENCE (Index 23) — Fence
- **Quads:** 2 — POS_Z (toward adjacent tile, faceshape EMPTY), NEG_Z (away from tile, faceshape BOTTOMSLAB)
- **Triangles:** 0
- UV coordinates: `{32,16},{32,0},{0,16},{0,0}` — wider than standard tiles
- Texture from `mb64_fence_texs[theme->fence]` — 14 variants
- **Collision:** Uses separate `mb64_terrain_fence_col` (4 quads) with SURFACE_NO_CAM_COLLISION

#### TILE_TYPE_POLE (Index 24) — Pole
- **Quads:** 6 — 4 diagonal side faces + TOP (faceshape POLETOP) + BOTTOM (faceshape POLETOP)
- Side UVs: `pole_uvs1` through `pole_uvs4` (16-unit tall pole texture)
- Texture from `POLE_TEX()` = `mb64_mat_table[theme->pole].gfx`
- **Collision:** Uses same terrain data as rendering

#### TILE_TYPE_BARS (Index 25) — Iron Mesh / Bars
- **Geometry is adjacency-dependent:**
  - Connected face (adjacent to bars/full/cull): `mb64_terrain_bars_connected_quads` — Left, Right, Top, Bottom faces at X=7/9, Z=9–16
  - Unconnected back: `mb64_terrain_bars_unconnected_quad` — single quad at Z=9
  - Center top/bottom: `mb64_terrain_bars_center_quads` — 2 quads at Z=7–9
- Uses texture from `mb64_bar_texs[theme->bars]` — 11 variants (side + top textures)
- **Collision:** SURFACE_VANISH_CAP_WALLS — pass through with Vanish Cap

#### TILE_TYPE_WATER (Index 26) — Water Block
- **3 terrain variants** selected from `mb64_terrain_water_quadlists[]`:
  - Index 0: `mb64_terrain_shallowwater_quads` — water surface at Y=14 (bottom portion, 6 quads)
  - Index 1: `mb64_terrain_fullblock_quads` — full water block (6 quads)
  - Index 2: `mb64_terrain_topwater_quads` — top water portion (Y=14–16, 6 quads)
- Texture from `WATER_TEX()` = `mb64_water_texs[theme->water]` — 4 variants
- Rendered as transparent (MAT_TRANSPARENT)

---

## 2. Material/Theme Mapping

### Indirection Chain

MB64 uses a two-level material indirection:

```
Level Header (theme_index 0–12)
    ↓
Theme Table (mb64_theme_table[theme_index])
    → 10 material slots: {mat_index, topmat_index, name}
    → fence_index, pole_mat, bars_index, water_index
    ↓
Material Slot → mat_index → mb64_mat_table[mat_index]
               → topmat_index → mb64_mat_table[topmat_index] (for top face)
    ↓
mb64_mat_table entry: {Gfx*, type (MAT_*), vertical (bool), SURFACE_*, name}
```

### Material Render Types

| Value | Constant | N64 Render Mode | Description |
|-------|----------|----------------|-------------|
| 0 | `MAT_OPAQUE` | `G_RM_ZB_OPA_SURF` | Solid opaque surface |
| 1 | `MAT_DECAL` | `G_RM_TEX_EDGE_DECAL` | Edge-decals (vplex screens) |
| 2 | `MAT_CUTOUT` | `G_RM_AA_ZB_TEX_EDGE` | Transparent with alpha testing |
| 3 | `MAT_CUTOUT_NOCULL` | `G_RM_AA_ZB_TEX_EDGE` | Cutout without culling |
| 4 | `MAT_TRANSPARENT` | `G_RM_AA_ZB_XLU_SURF` | Fully translucent |
| 5 | `MAT_SCREEN` | `G_RM_VPLEX_SCREEN` | Virtuaplex screen type |

### Material Classification: Stock SM64 vs MB64-Custom

Materials are classified by their gfx source naming convention:

| Prefix | Classification | Example |
|--------|---------------|---------|
| `mat_maker_Maker*` | MB64-Custom (maker segment) | `mat_maker_MakerGrass` |
| `mat_actors_*` or similar | Stock SM64 (actor segments) | Stock textures from group0, group1, etc. |

All `mat_maker_Maker*` textures are defined in MB64's `actors/maker/` segment. These are custom textures not present in stock SM64 and must be included as a custom texture chunk in coopdx output.

### Complete Material Table (mb64_mat_table)

#### Terrain Materials (indices 0–22)

| Index | Constant | gfx Source | Type | Vertical | Surface | Stock/Custom | Name |
|-------|----------|-----------|------|----------|---------|-------------|------|
| 0 | MB64_MAT_GRASS | mat_maker_MakerGrass | MAT_OPAQUE | false | SURFACE_GRASS | Custom | Grass |
| 1 | MB64_MAT_GRASS_OLD | mat_maker_MakerVanillaGrass | MAT_OPAQUE | false | SURFACE_GRASS | Custom | Grass (Old) |
| 2 | MB64_MAT_CARTOON_GRASS | mat_maker_MakerCartoonGrass | MAT_OPAQUE | false | SURFACE_GRASS | Custom | Smooth Grass |
| 3 | MB64_MAT_DARK_GRASS | mat_maker_MakerDarkGrass | MAT_OPAQUE | false | SURFACE_GRASS | Custom | Dark Grass |
| 4 | MB64_MAT_HMC_GRASS | mat_maker_MakerHGrass | MAT_OPAQUE | false | SURFACE_GRASS | Custom | Cave Grass |
| 5 | MB64_MAT_ORANGE_GRASS | mat_maker_MakerOrangeGrass | MAT_OPAQUE | false | SURFACE_GRASS | Custom | Orange Grass |
| 6 | MB64_MAT_RED_GRASS | mat_maker_MakerRedGrass | MAT_OPAQUE | false | SURFACE_GRASS | Custom | Red Grass |
| 7 | MB64_MAT_PURPLE_GRASS | mat_maker_MakerPurpleGrass | MAT_OPAQUE | false | SURFACE_GRASS | Custom | Purple Grass |
| 8 | MB64_MAT_SAND | mat_maker_MakerSand | MAT_OPAQUE | false | SURFACE_SAND | Custom | Sand |
| 9 | MB64_MAT_JRB_SAND | mat_maker_MakerJRBSand | MAT_OPAQUE | false | SURFACE_SAND | Custom | Ocean Sand |
| 10 | MB64_MAT_SNOW | mat_maker_MakerSnow | MAT_OPAQUE | false | SURFACE_SNOW | Custom | Snow |
| 11 | MB64_MAT_SNOW_OLD | mat_maker_MakerVanillaSnow | MAT_OPAQUE | false | SURFACE_SNOW | Custom | Snow (Old) |
| 12 | MB64_MAT_DIRT | mat_maker_MakerDirt | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Custom | Dirt |
| 13 | MB64_MAT_SANDDIRT | mat_maker_MakerSandDirt | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY | Custom | Sandy Dirt |
| 14 | MB64_MAT_LIGHTDIRT | mat_maker_MakerLightDirt | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Custom | Light Dirt |
| 15 | MB64_MAT_HMC_DIRT | mat_maker_MakerHDirt | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Custom | Cave Dirt |
| 16 | MB64_MAT_ROCKY_DIRT | mat_maker_MakerRockyDirt | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Custom | Rocky Dirt |
| 17 | MB64_MAT_DIRT_OLD | mat_maker_MakerVanillaDirt | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Custom | Dirt (Old) |
| 18 | MB64_MAT_WAVY_DIRT | mat_maker_MakerWavyDirt | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY | Custom | Wavy Dirt |
| 19 | MB64_MAT_WAVY_DIRT_BLUE | mat_maker_MakerWavyDirtBlue | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY | Custom | Wavy Dirt (Blue) |
| 20 | MB64_MAT_SNOWDIRT | mat_maker_MakerSnowDirt | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Custom | Snowy Dirt |
| 21 | MB64_MAT_PURPLE_DIRT | mat_maker_MakerPurpleDirt | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY | Custom | Purple Dirt |
| 22 | MB64_MAT_HMC_LAKEGRASS | mat_maker_MakerHLakewall | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY | Custom | Clay |

#### Stone Materials (indices 23–43)

| Index | Constant | gfx Source | Type | Vertical | Surface | Name |
|-------|----------|-----------|------|----------|---------|------|
| 23 | MB64_MAT_STONE | mat_maker_MakerStoneSide | MAT_OPAQUE | false | SURFACE_DEFAULT | White Stone |
| 24 | MB64_MAT_HMC_STONE | mat_maker_MakerHStone | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Cave Stone |
| 25 | MB64_MAT_HMC_MAZEFLOOR | mat_maker_MakerHMazefloor | MAT_OPAQUE | false | SURFACE_DEFAULT | Beige Stone |
| 26 | MB64_MAT_CCM_ROCK | mat_maker_MakerCCMWall | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Green Stone |
| 27 | MB64_MAT_TTM_FLOOR | mat_maker_MakerMountainFloor | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Mountain Stone |
| 28 | MB64_MAT_TTM_ROCK | mat_maker_MakerMountainRock | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Mountain Rock |
| 29 | MB64_MAT_COBBLESTONE | mat_maker_MakerStone | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | White Rock |
| 30 | MB64_MAT_JRB_WALL | mat_maker_MakerJRBWall | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Green Rock |
| 31 | MB64_MAT_GABBRO | mat_maker_MakerBlackStone | MAT_OPAQUE | false | SURFACE_DEFAULT | Black Rock |
| 32 | MB64_MAT_RHR_STONE | mat_maker_MakerRHRStone | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Scorched Rock |
| 33 | MB64_MAT_LAVA_ROCKS | mat_maker_MakerLavaRock | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Volcanic Rocks |
| 34 | MB64_MAT_VOLCANO_WALL | mat_maker_MakerVolcanicRock | MAT_OPAQUE | true | SURFACE_DEFAULT | Volcanic Wall |
| 35 | MB64_MAT_RHR_BASALT | mat_maker_MakerRHRBasalt | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY | Basalt |
| 36 | MB64_MAT_OBSIDIAN | mat_maker_MakerObsidian | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Obsidian |
| 37 | MB64_MAT_CASTLE_STONE | mat_maker_MakerCastleCobble | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Plum Concrete |
| 38 | MB64_MAT_JRB_UNDERWATER | mat_maker_MakerJRBUnderwater | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Ocean Floor |
| 39 | MB64_MAT_SNOW_ROCK | mat_maker_MakerSnowRock | MAT_OPAQUE | true | SURFACE_DEFAULT | Snowy Rock |
| 40 | MB64_MAT_ICY_ROCK | mat_maker_MakerIcyRock | MAT_OPAQUE | true | SURFACE_VERY_SLIPPERY | Icy Rock |
| 41 | MB64_MAT_DESERT_STONE | mat_maker_MakerDStone | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Cobblestone (1) |
| 42 | MB64_MAT_RHR_OBSIDIAN | mat_maker_MakerRHRObsidian | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Cobblestone (2) |
| 43 | MB64_MAT_JRB_STONE | mat_maker_MakerJRBStone | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Cobblestone (3) |

#### Brick Materials (indices 44–58)

| Index | Constant | Type | Surface | Name |
|-------|----------|------|---------|------|
| 44 | MB64_MAT_BRICKS | MAT_OPAQUE | SURFACE_DEFAULT | Stone Bricks |
| 45 | MB64_MAT_DESERT_BRICKS | MAT_OPAQUE | SURFACE_DEFAULT | Desert Bricks |
| 46 | MB64_MAT_RHR_BRICK | MAT_OPAQUE | SURFACE_NOT_SLIPPERY | Scorched Bricks |
| 47 | MB64_MAT_HMC_BRICK | MAT_OPAQUE | SURFACE_DEFAULT | Cave Bricks |
| 48 | MB64_MAT_LIGHTBROWN_BRICK | MAT_OPAQUE | SURFACE_DEFAULT | Fortress Bricks |
| 49 | MB64_MAT_WDW_BRICK | MAT_OPAQUE | SURFACE_DEFAULT | Brown Bricks (1) |
| 50 | MB64_MAT_TTM_BRICK | MAT_OPAQUE | SURFACE_DEFAULT | Brown Bricks (2) |
| 51 | MB64_MAT_C_BRICK | MAT_OPAQUE | SURFACE_NOT_SLIPPERY | Castle Bricks |
| 52 | MB64_MAT_BBH_BRICKS | MAT_OPAQUE | SURFACE_NOT_SLIPPERY | Red Bricks (1) |
| 53 | MB64_MAT_ROOF_BRICKS | MAT_OPAQUE | SURFACE_DEFAULT | Red Bricks (2) |
| 54 | MB64_MAT_C_OUTSIDE_BRICK | MAT_OPAQUE | SURFACE_DEFAULT | White Bricks (1) |
| 55 | MB64_MAT_SNOW_BRICKS | MAT_OPAQUE | SURFACE_DEFAULT | White Bricks (2) |
| 56 | MB64_MAT_JRB_BRICKS | MAT_OPAQUE | SURFACE_DEFAULT | Ocean Bricks |
| 57 | MB64_MAT_SNOW_TILE_SIDE | MAT_OPAQUE | SURFACE_DEFAULT | Blue Bricks |
| 58 | MB64_MAT_TILESBRICKS | MAT_OPAQUE | SURFACE_NOT_SLIPPERY | Mixed Bricks |

#### Tiling Materials (indices 59–72)

| Index | Constant | Type | Vertical | Surface | Name |
|-------|----------|------|----------|---------|------|
| 59 | MB64_MAT_TILES | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Checkered Tiling |
| 60 | MB64_MAT_C_TILES | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Castle Tiling |
| 61 | MB64_MAT_DESERT_TILES | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Desert Tiling |
| 62 | MB64_MAT_VP_BLUETILES | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Blue Tiling (1) |
| 63 | MB64_MAT_SNOW_TILES | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Blue Tiling (2) |
| 64 | MB64_MAT_JRB_TILETOP | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Ocean Tiling (1) |
| 65 | MB64_MAT_JRB_TILESIDE | MAT_OPAQUE | true | SURFACE_DEFAULT | Ocean Tiling (2) |
| 66 | MB64_MAT_HMC_TILES | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Dark Tiling |
| 67 | MB64_MAT_GRANITE_TILES | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Granite Tiling |
| 68 | MB64_MAT_RHR_TILES | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Black Tiling |
| 69 | MB64_MAT_VP_TILES | MAT_OPAQUE | true | SURFACE_DEFAULT | Grey Tiling |
| 70 | MB64_MAT_DIAMOND_PATTERN | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY | Diamond Pattern |
| 71 | MB64_MAT_C_STONETOP | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Hex Tiling |
| 72 | MB64_MAT_SNOW_BRICK_TILES | MAT_OPAQUE | false | SURFACE_DEFAULT | Diamond Tiling |

#### Cut Stone Materials (indices 73–84)

| Index | Constant | Type | Vertical | Surface | Name |
|-------|----------|------|----------|---------|------|
| 73 | MB64_MAT_DESERT_BLOCK | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY | Block |
| 74 | MB64_MAT_VP_BLOCK | MAT_OPAQUE | true | SURFACE_DEFAULT | Smooth Block |
| 75 | MB64_MAT_BBH_STONE | MAT_OPAQUE | true | SURFACE_DEFAULT | Mansion Wall |
| 76 | MB64_MAT_BBH_STONE_PATTERN | MAT_OPAQUE | true | SURFACE_DEFAULT | Chiseled Wall |
| 77 | MB64_MAT_PATTERNED_BLOCK | MAT_OPAQUE | true | SURFACE_DEFAULT | Patterned Block |
| 78 | MB64_MAT_HMC_SLAB | MAT_OPAQUE | true | SURFACE_DEFAULT | Black Slabs |
| 79 | MB64_MAT_RHR_BLOCK | MAT_OPAQUE | true | SURFACE_DEFAULT | Chiseled Block |
| 80 | MB64_MAT_GRANITE_BLOCK | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY | Granite Block |
| 81 | MB64_MAT_C_STONESIDE | MAT_OPAQUE | true | SURFACE_DEFAULT | Stone Slab |
| 82 | MB64_MAT_C_PILLAR | MAT_OPAQUE | true | SURFACE_DEFAULT | Castle Pillar |
| 83 | MB64_MAT_BBH_PILLAR | MAT_OPAQUE | true | SURFACE_DEFAULT | Mansion Pillar |
| 84 | MB64_MAT_RHR_PILLAR | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY | Scorched Pillar |

#### Wood Materials (indices 85–95)

| Index | Constant | Type | Vertical | Surface | Name |
|-------|----------|------|----------|---------|------|
| 85 | MB64_MAT_WOOD | MAT_OPAQUE | true | SURFACE_CREAKWOOD | Planks (1) |
| 86 | MB64_MAT_BBH_WOOD_WALL | MAT_OPAQUE | true | SURFACE_CREAKWOOD | Planks (2) |
| 87 | MB64_MAT_BBH_WOOD_FLOOR | MAT_OPAQUE | true | SURFACE_CREAKWOOD | Dark Planks |
| 88 | MB64_MAT_C_WOOD | MAT_OPAQUE | true | SURFACE_CREAKWOOD | Castle Planks |
| 89 | MB64_MAT_JRB_WOOD | MAT_OPAQUE | true | SURFACE_CREAKWOOD | Docks |
| 90 | MB64_MAT_JRB_SHIPSIDE | MAT_OPAQUE | true | SURFACE_CREAKWOOD | Ship Planks |
| 91 | MB64_MAT_JRB_SHIPTOP | MAT_OPAQUE | true | SURFACE_CREAKWOOD | Ship Decking |
| 92 | MB64_MAT_BBH_HAUNTED_PLANKS | MAT_OPAQUE | true | SURFACE_CREAKWOOD | Spooky Planks |
| 93 | MB64_MAT_BBH_ROOF | MAT_OPAQUE | false | SURFACE_CREAKWOOD | Mansion Roof |
| 94 | MB64_MAT_SOLID_WOOD | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Wood (Old) |
| 95 | MB64_MAT_RHR_WOOD | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY | Scorched Wood |

#### Metal Materials (indices 96–101)

| Index | Name | Surface |
|-------|------|---------|
| 96 | MB64_MAT_BBH_METAL | SURFACE_NOT_SLIPPERY |
| 97 | MB64_MAT_JRB_METALSIDE | SURFACE_DEFAULT |
| 98 | MB64_MAT_JRB_METAL | SURFACE_DEFAULT |
| 99 | MB64_MAT_C_BASEMENTWALL | SURFACE_DEFAULT |
| 100 | MB64_MAT_DESERT_TILES2 | SURFACE_DEFAULT |
| 101 | MB64_MAT_VP_RUSTYBLOCK | SURFACE_DEFAULT |

#### Other Materials (indices 102–113)

| Index | Constant | Type | Vertical | Surface | Name |
|-------|----------|------|----------|---------|------|
| 102 | MB64_MAT_C_CARPET | MAT_OPAQUE | false | SURFACE_GRASS | Carpet |
| 103 | MB64_MAT_C_WALL | MAT_OPAQUE | true | SURFACE_DEFAULT | Castle Wall |
| 104 | MB64_MAT_ROOF | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY | Roof |
| 105 | MB64_MAT_C_ROOF | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY | Castle Roof |
| 106 | MB64_MAT_SNOW_ROOF | MAT_OPAQUE | true | SURFACE_VERY_SLIPPERY | Blue Roof |
| 107 | MB64_MAT_BBH_WINDOW | MAT_OPAQUE | true | SURFACE_DEFAULT | Window |
| 108 | MB64_MAT_HMC_LIGHT | MAT_OPAQUE | true | SURFACE_DEFAULT | Lantern |
| 109 | MB64_MAT_VP_CAUTION | MAT_OPAQUE | false | SURFACE_DEFAULT | Hazard Stripes |
| 110 | MB64_MAT_RR_BLOCKS | MAT_OPAQUE | true | SURFACE_DEFAULT | Rainbow Blocks |
| 111 | MB64_MAT_STUDDED_TILE | MAT_OPAQUE | false | SURFACE_NOT_SLIPPERY | Studded Tile |
| 112 | MB64_MAT_TTC_BLOCK | MAT_OPAQUE | true | SURFACE_DEFAULT | Yellow Block |
| 113 | MB64_MAT_TTC_SIDE | MAT_OPAQUE | true | SURFACE_DEFAULT | Clock Platform |

| Index | Constant | Name |
|-------|----------|------|
| 114 | MB64_MAT_TTC_WALL | Clock Exterior |
| 115 | MB64_MAT_FLOWERS | Flowers (SURFACE_GRASS) |

#### Hazard Materials (indices 116–122)

| Index | Constant | Surface | Name |
|-------|----------|---------|------|
| 116 | MB64_MAT_LAVA | SURFACE_BURNING_BUBBLES | Lava |
| 117 | MB64_MAT_LAVA_OLD | SURFACE_BURNING_BUBBLES | Lava (Old) |
| 118 | MB64_MAT_SERVER_ACID | SURFACE_BURNING_ICE | Server Acid |
| 119 | MB64_MAT_BURNING_ICE | SURFACE_BURNING_ICE | Hazard Ice |
| 120 | MB64_MAT_QUICKSAND | SURFACE_INSTANT_QUICKSAND | Quicksand |
| 121 | MB64_MAT_DESERT_SLOWSAND | SURFACE_DEEP_QUICKSAND | Slow Quicksand |
| 122 | MB64_MAT_VP_VOID | SURFACE_INSTANT_QUICKSAND | Cosmic Void |

#### See-Through Materials (indices 123–129)

| Index | Constant | Type | Surface | Name |
|-------|----------|------|---------|------|
| 123 | MB64_MAT_RHR_MESH | MAT_CUTOUT | SURFACE_HANGABLE_MESH | Mesh |
| 124 | MB64_MAT_VP_MESH | MAT_CUTOUT | SURFACE_HANGABLE_MESH | Fine Mesh |
| 125 | MB64_MAT_HMC_MESH | MAT_CUTOUT | SURFACE_HANGABLE_MESH | Red Grille |
| 126 | MB64_MAT_BBH_MESH | MAT_CUTOUT | SURFACE_HANGABLE_MESH | Red Mesh |
| 127 | MB64_MAT_PINK_MESH | MAT_CUTOUT | SURFACE_HANGABLE_MESH | Pink Mesh |
| 128 | MB64_MAT_TTC_MESH | MAT_CUTOUT | SURFACE_HANGABLE_MESH | Clock Grille |
| 129 | MB64_MAT_ICE | MAT_TRANSPARENT | SURFACE_ICE | Ice |
| 130 | MB64_MAT_CRYSTAL | MAT_TRANSPARENT | SURFACE_CRYSTAL | Crystal |
| 131 | MB64_MAT_VP_SCREEN | MAT_DECAL | SURFACE_DEFAULT | Screen |

#### Retro Materials (indices 132–142)

| Index | Constant | Type | Vertical | Surface |
|-------|----------|------|----------|---------|
| 132 | MB64_MAT_RETRO_GROUND | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY |
| 133 | MB64_MAT_RETRO_BRICKS | MAT_OPAQUE | true | SURFACE_DEFAULT |
| 134 | MB64_MAT_RETRO_TREETOP | MAT_OPAQUE | true | SURFACE_GRASS |
| 135 | MB64_MAT_RETRO_TREEPLAT | MAT_OPAQUE | true | SURFACE_DEFAULT |
| 136 | MB64_MAT_RETRO_BLOCK | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY |
| 137 | MB64_MAT_RETRO_BLUEGROUND | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY |
| 138 | MB64_MAT_RETRO_BLUEBRICKS | MAT_OPAQUE | true | SURFACE_DEFAULT |
| 139 | MB64_MAT_RETRO_BLUEBLOCK | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY |
| 140 | MB64_MAT_RETRO_WHITEBRICK | MAT_OPAQUE | true | SURFACE_DEFAULT |
| 141 | MB64_MAT_RETRO_LAVA | MAT_OPAQUE | true | SURFACE_BURNING |
| 142 | MB64_MAT_RETRO_UNDERWATERGROUND | MAT_OPAQUE | true | SURFACE_NOT_SLIPPERY |

#### Minecraft Materials (indices 143–154)

| Index | Constant | Type | Surface |
|-------|----------|------|---------|
| 143 | MB64_MAT_MC_DIRT | MAT_OPAQUE | SURFACE_NOT_SLIPPERY |
| 144 | MB64_MAT_MC_GRASS | MAT_OPAQUE | SURFACE_GRASS |
| 145 | MB64_MAT_MC_COBBLESTONE | MAT_OPAQUE | SURFACE_NOT_SLIPPERY |
| 146 | MB64_MAT_MC_STONE | MAT_OPAQUE | SURFACE_DEFAULT |
| 147 | MB64_MAT_MC_OAK_LOG_TOP | MAT_OPAQUE | SURFACE_CREAKWOOD |
| 148 | MB64_MAT_MC_OAK_LOG_SIDE | MAT_OPAQUE | SURFACE_CREAKWOOD |
| 149 | MB64_MAT_MC_OAK_LEAVES | MAT_CUTOUT | SURFACE_GRASS |
| 150 | MB64_MAT_MC_WOOD_PLANKS | MAT_OPAQUE | SURFACE_CREAKWOOD |
| 151 | MB64_MAT_MC_SAND | MAT_OPAQUE | SURFACE_SAND |
| 152 | MB64_MAT_MC_BRICKS | MAT_OPAQUE | SURFACE_DEFAULT |
| 153 | MB64_MAT_MC_LAVA | MAT_OPAQUE | SURFACE_BURNING |
| 154 | MB64_MAT_MC_FLOWING_LAVA | MAT_OPAQUE | SURFACE_BURNING |
| 155 | MB64_MAT_MC_GLASS | MAT_CUTOUT_NOCULL | SURFACE_VANISH_CAP_WALLS |

### Theme Table Structure

The theme table has 13 entries (12 built-in + 1 custom):

| Index | Theme Name | Material Slots (mat→topmat) | Fence Index | Pole Mat | Bars Index | Water Index |
|-------|-----------|---------------------------|-------------|----------|------------|-------------|
| 0 | Generic | Dirt→Grass, Bricks→Bricks, Cobblestone→Stone, Tiling→Tiles, Roof→Roof, Wood→Wood, SandDirt→Sand, SnowDirt→Snow, Lava→Lava, Quicksand→Quicksand | MB64_FENCE_NORMAL | MB64_MAT_STONE | MB64_BAR_GENERIC | MB64_WATER_DEFAULT |
| 1 | Desert | SandDirt→Sand, DesertBricks→DesertBricks, DesertStone→DesertStone, DesertTiles→DesertTiles, DesertBlock→DesertBlock, SlowSand→SlowSand, DesertBricks→Plating, Dirt→Grass, Lava→Lava, Quicksand→Quicksand | MB64_FENCE_DESERT | MB64_MAT_DESERT_TILES2 | MB64_BAR_DESERT | MB64_WATER_GREEN |
| 2 | Lava | RHRStone→Obsidian, RHRBrick→Obsidian, RHRBasalt→Basalt, RHRTiles→RHRTiles, RHRBlock→RHRBlock, RHRWood→RHRWood, RHRPillar→RHRTiles, RHRMesh→RHRMesh, Lava→Lava, ServerAcid→ServerAcid | MB64_FENCE_RHR | MB64_MAT_RHR_PILLAR | MB64_BAR_RHR | MB64_WATER_DEFAULT |
| 3 | Cave | HMCDirt→HMCGrass, HMCBrick→HMCMazefloor, HMCStone→HMCStone, HMCSlab→HMCTiles, HMCBrick→HMCGrass, HMCLakewall→HMCGrass, HMCLight→HMCLight, HMCMesh→HMCMesh, Lava→Lava, Quicksand→Quicksand | MB64_FENCE_HMC | MB64_MAT_HMC_LAKEGRASS | MB64_BAR_HMC | MB64_WATER_GREEN |
| 4 | Castle | CWood→CTiles, CBrick→CTiles, CStoneside→CStonetop, CWood→CCarpet, CRoof→CRoof, CWall→CWall, CPillar→CStonetop, CBasementwall→CBasementwall, Lava→Lava, COutsideBrick→COutsideBrick | MB64_FENCE_CASTLE | MB64_MAT_C_STONESIDE | MB64_BAR_VP | MB64_WATER_DEFAULT |
| 5 | Virtuaplex | VPBlock→VPBlock, VPTiles→VPTiles, Dirt→Grass, VPTiles→VPBluetiles, VPRustyblock→VPRustyblock, VPScreen→VPScreen, VPCaution→VPCaution, VPBlock→Snow, Lava→Lava, VPVoid→VPVoid | MB64_FENCE_VIRTUAPLEX | MB64_MAT_VP_CAUTION | MB64_BAR_VP | MB64_WATER_DEFAULT |
| 6 | Snow | SnowDirt→Snow, SnowBricks→SnowBrickTiles, SnowRock→SnowRock, SnowTileSide→SnowTiles, SnowRoof→SnowRoof, Wood→Wood, Crystal→Crystal, Ice→Ice, BurningIce→BurningIce, Lava→Lava | MB64_FENCE_SNOW | MB64_MAT_SNOW_TILE_SIDE | MB64_BAR_GENERIC | MB64_WATER_DEFAULT |
| 7 | BBH | BBHBricks→BBHStone, HauntedPlanks→HauntedPlanks, StonePattern→BBHWoodFloor, BBHBricks→BBHMetal, BBHRoof→BBHRoof, BBHWoodWall→BBHWoodWall, BBHStone→BBHStone, BBHPillar→BBHStone, Lava→Lava, BBHWindow→BBHWindow | MB64_FENCE_BBH | MB64_MAT_BBH_BRICKS | MB64_BAR_BBH | MB64_WATER_DEFAULT |
| 8 | JRB | JRBStone→JRBSand, JRBBricks→JRBBricks, JRBUnderwater→JRBUnderwater, JRBSideTile→JRBTiletop, JRBShipside→JRBShiptop, JRBMetal→JRBWood, JRBMetalside→JRBMetal, HMCMesh→HMCMesh, JRBWall→JRBWall, Quicksand→Quicksand | MB64_FENCE_JRB | MB64_MAT_VP_CAUTION | MB64_BAR_HMC | MB64_WATER_DEFAULT |
| 9 | Retro | RetroGround→RetroGround, RetroBricks→RetroBricks, RetroTreeplat→RetroTreetop, RetroBlock→RetroBlock, RetroBlueground→RetroBlueground, RetroBluebricks→RetroBluebricks, RetroBlueblock→RetroBlueblock, RetroWhitebrick→RetroWhitebrick, RetroLava→RetroLava, RetroUnderwater→RetroUnderwater | MB64_FENCE_RETRO | MB64_MAT_RETRO_BRICKS | MB64_BAR_RETRO | MB64_WATER_RETRO |
| 10 | Custom | User-defined (10 slots, default to Generic mapping) | User-defined | User-defined | User-defined | User-defined |
| 11 | Minecraft | MCDirt→MCGrass, MCCobblestone→MCCobblestone, MCStone→MCStone, MCOakLogSide→MCOakLogTop, MCOakLeaves→MCOakLeaves, MCWoodPlanks→MCWoodPlanks, MCSand→MCSand, MCBricks→MCBricks, MCFlowingLava→MCLava, MCGlass→MCGlass | MB64_FENCE_MC | MB64_MAT_MC_OAK_LOG_SIDE | MB64_BAR_MC | MB64_WATER_MC |

> **Theme 10 (Custom):** Uses 10 user-editable tile type buttons. Each slot has `mat` (side texture) and `topmat` (top texture) indices into `mb64_mat_table`. Default values match the Generic theme.

### Topmat Decal Table (19 entries)

Used for slope decal overlays (the top face texture differs from the side):

| Index | mat → Gfx | decaltex |
|-------|-----------|----------|
| 0 | MB64_MAT_GRASS → | mat_maker_MakerGrassSide |
| 1 | MB64_MAT_SAND → | mat_maker_MakerSandSide |
| 2 | MB64_MAT_SNOW → | mat_maker_MakerSnowSide |
| 3 | MB64_MAT_TILES → | mat_maker_MakerTileEdge |
| 4 | MB64_MAT_C_STONETOP → | mat_maker_MakerCastleHexRim |
| 5 | MB64_MAT_HMC_GRASS → | mat_maker_MakerHGrassSide |
| 6 | MB64_MAT_BBH_METAL → | mat_maker_MakerBBHMetalSide |
| 7 | MB64_MAT_BBH_STONE → | mat_maker_MakerBBHMetalSide |
| 8 | MB64_MAT_JRB_TILETOP → | mat_maker_MakerJRBTileRim |
| 9 | MB64_MAT_SNOW_TILES → | mat_maker_MakerSnowTileRim |
| 10 | MB64_MAT_FLOWERS → | mat_maker_MakerFlowerEdge |
| 11 | MB64_MAT_RETRO_TREETOP → | mat_maker_MakerRetroTreeSide |
| 12 | MB64_MAT_MC_GRASS → | mat_maker_MakerMCGrassEdge |
| 13 | MB64_MAT_LAVA_ROCKS → | mat_maker_MakerLavaRockEdge |
| 14 | MB64_MAT_DARK_GRASS → | mat_maker_MakerDarkGrassSide |
| 15 | MB64_MAT_CARTOON_GRASS → | mat_maker_MakerCartoonGrassSide |
| 16 | MB64_MAT_ORANGE_GRASS → | mat_maker_MakerOrangeGrassSide |
| 17 | MB64_MAT_RED_GRASS → | mat_maker_MakerRedGrassSide |
| 18 | MB64_MAT_PURPLE_GRASS → | mat_maker_MakerPurpleGrassSide |

### Texture Variant Tables

#### Fence Textures (14 variants)

| Index | Name | gfx Source |
|-------|------|-----------|
| 0 | MB64_FENCE_NORMAL | mat_maker_MakerFence |
| 1 | MB64_FENCE_WOOD2 | mat_maker_MakerWoodenFence |
| 2 | MB64_FENCE_DESERT | mat_maker_MakerDFence |
| 3 | MB64_FENCE_BARBED | mat_maker_MakerBarbedWire |
| 4 | MB64_FENCE_RHR | mat_maker_MakerRHRFence |
| 5 | MB64_FENCE_HMC | mat_maker_MakerHFence |
| 6 | MB64_FENCE_CASTLE | mat_maker_MakerCFence |
| 7 | MB64_FENCE_VIRTUAPLEX | mat_maker_MakerVPFence |
| 8 | MB64_FENCE_BBH | mat_maker_MakerBBHFence |
| 9 | MB64_FENCE_JRB | mat_maker_MakerJRBFence |
| 10 | MB64_FENCE_SNOW2 | mat_maker_MakerSnowFence2 |
| 11 | MB64_FENCE_SNOW | mat_maker_MakerSnowFence |
| 12 | MB64_FENCE_RETRO | mat_maker_MakerRetroFence |
| 13 | MB64_FENCE_MC | mat_maker_MakerMCFence |

#### Bar Textures (11 variants, each with side + top)

| Index | Side | Top |
|-------|------|-----|
| 0 | MB64_BAR_GENERIC: mat_maker_MakerIronBars | mat_maker_MakerIronBarsTop |
| 1 | MB64_BAR_RHR: mat_maker_MakerRHRMesh | mat_maker_MakerChainTop |
| 2 | MB64_BAR_VP: mat_maker_MakerVPMesh | mat_maker_MakerChainTop |
| 3 | MB64_BAR_HMC: mat_maker_MakerHMesh | mat_maker_MakerHMCTop |
| 4 | MB64_BAR_BBH: mat_maker_MakerBBHMesh | mat_maker_MakerHMCTop |
| 5 | MB64_BAR_LLL: mat_maker_MakerGratePink | mat_maker_MakerChainTopPink |
| 6 | MB64_BAR_TTC: mat_maker_MakerTTCGrate | mat_maker_MakerTTCGrateTop |
| 7 | MB64_BAR_DESERT: mat_maker_MakerDMesh | mat_maker_MakerDesertMeshTop |
| 8 | MB64_BAR_BOB: mat_maker_MakerBOBBars | mat_maker_MakerBOBBarsTop |
| 9 | MB64_BAR_RETRO: mat_maker_MakerRetroMesh | mat_maker_MakerRetroMeshTop |
| 10 | MB64_BAR_MC: mat_maker_MakerMCIronBars | mat_maker_MakerMCIronBarsTop |

#### Water Textures (4 variants)

| Index | Name | gfx Source |
|-------|------|-----------|
| 0 | MB64_WATER_DEFAULT | mat_maker_MakerWater |
| 1 | MB64_WATER_GREEN | mat_maker_MakerGreenWater |
| 2 | MB64_WATER_RETRO | mat_maker_MakerRetroWater |
| 3 | MB64_WATER_MC | mat_maker_MakerMCWater |

---

## 3. Object Type Mapping

All 96 MB64 object types are categorized into three categories:

- **Category A**: Direct stock SM64 equivalent — uses standard `bhv*` behavior and `MODEL_*` from SM64
- **Category B**: MB64-specific behavior needed — custom behavior scripts that do not exist in stock SM64
- **Category C**: MB64-specific model needed — requires custom MB64 models (`MODEL_MAKER_*`)

### Category A: Direct Stock SM64 Equivalents (34 objects)

| MB64 Index | Constant | Name | Behavior | Model | Flags | Y Offset | Scale | Imbuable | coopdx Mapping |
|---|---|---|---|---|---|---|---|---|---|
| 2 | OBJECT_TYPE_STAR | Normal | bhvStar | MODEL_STAR | OBJ_TYPE_STAR | 128 | 1.0 | No | Direct: Star collectible |
| 3 | OBJECT_TYPE_RED_COIN_STAR | Red Coins | bhvHiddenRedCoinStar | MODEL_TRANSPARENT_STAR | OBJ_TYPE_STAR | 128 | 1.0 | No | Direct: Red Coin Star |
| 4 | OBJECT_TYPE_GOOMBA | Normal | bhvGoomba | MODEL_GOOMBA | OBJ_TYPE_IMBUABLE | 0 | 1.5 | Yes (1 coin) | Direct: Goomba |
| 7 | OBJECT_TYPE_PIRANHA_PLANT | Normal | bhvPiranhaPlant | MODEL_MAKER_PLANT | OBJ_TYPE_IMBUABLE | 0 | 1.0 | Yes (5 coins) | Direct: Piranha Plant |
| 10 | OBJECT_TYPE_KOOPA | Koopa | bhvScaredKoopa | MODEL_KOOPA_WITH_SHELL | OBJ_TYPE_IMBUABLE | 0 | 1.5 | Yes (5 coins) | Direct: Koopa |
| 11 | OBJECT_TYPE_COIN | Yellow Coin | bhvYellowCoin | MODEL_YELLOW_COIN | BILLBOARD, IMBUABLE_TRIGGER | 0 | 1.0 | Yes (trigger) | Direct: Yellow Coin |
| 12 | OBJECT_TYPE_GREEN_COIN | Green Coin | bhvGreenCoin | MODEL_GREEN_COIN | BILLBOARD, IMBUABLE_TRIGGER | 0 | 1.0 | Yes (trigger) | Direct: Green Coin |
| 13 | OBJECT_TYPE_RED_COIN | Red Coin | bhvRedCoin | MODEL_RED_COIN | BILLBOARD | 0 | 1.0 | No | Direct: Red Coin |
| 14 | OBJECT_TYPE_BLUE_COIN | Coin | bhvHiddenBlueCoin | MODEL_BLUE_COIN | BILLBOARD, IMBUABLE_TRIGGER | 0 | 1.0 | Yes (trigger) | Direct: Blue Coin |
| 15 | OBJECT_TYPE_BLUE_COIN_SWITCH | Switch | bhvBlueCoinSwitch | MODEL_BLUE_COIN_SWITCH | IMBUABLE_TRIGGER | 0 | 3.0 | Yes (trigger) | Direct: Blue Coin Switch |
| 17 | OBJECT_TYPE_BOBOMB | Bob-omb | bhvBobomb | MODEL_BLACK_BOBOMB | OBJ_TYPE_IMBUABLE | 0 | 1.0 | Yes (1 coin) | Direct: Bob-omb |
| 18 | OBJECT_TYPE_CHUCKYA | Chuckya | bhvChuckya | MODEL_CHUCKYA | OBJ_TYPE_IMBUABLE | 0 | 2.0 | Yes (5 coins) | Direct: Chuckya |
| 19 | OBJECT_TYPE_BULLY | Bully | bhvSmallBully | MODEL_BULLY | OBJ_TYPE_IMBUABLE | 0 | 1.0 | Yes (1 coin) | Direct: Small Bully |
| 21 | OBJECT_TYPE_BULLET_BILL | Bullet Bill | bhvBulletBillCannon | MODEL_BILL_MAKER_2 | — | 128 | 1.0 | No | Direct: Bullet Bill Cannon |
| 28 | OBJECT_TYPE_PODOBOO | Podoboo | bhvPodoboo | MODEL_PODOBOO | — | 128 | 1.0 | No | Direct: Podoboo |
| 30 | OBJECT_TYPE_HAMMER_BRO | Normal | bhvHammerBro | MODEL_HAMMER_BRO | OBJ_TYPE_IMBUABLE | 0 | 1.0 | Yes (6 coins) | Direct: Hammer Bro |
| 31 | OBJECT_TYPE_FIRE_BRO | Fire Bro | bhvFireBro | MODEL_HAMMER_BRO | OBJ_TYPE_IMBUABLE | 0 | 1.0 | Yes (6 coins) | Direct: Fire Bro |
| 33 | OBJECT_TYPE_WARP_PIPE | Warp Pipe | bhvStaticObject | MODEL_MAKER_PIPE | — | 0 | 1.0 | No | Direct: Warp Pipe (custom model) |
| 36 | OBJECT_TYPE_KING_BOBOMB | King Bob-omb | bhvKingBobomb | MODEL_KINGBOMB_MAKER | OBJ_TYPE_IMBUABLE | 0 | 1.0 | Yes | Direct: King Bob-omb |
| 37 | OBJECT_TYPE_KING_WHOMP | King Whomp | bhvWhompKingBoss | MODEL_WHOMP_MAKER | OBJ_TYPE_IMBUABLE | 0 | 2.0 | No | Direct: King Whomp |
| 46 | OBJECT_TYPE_PURPLE_SWITCH | Purple Switch | bhvFloorSwitchHiddenObjects | MODEL_PURPLE_SWITCH | — | 0 | 1.28 | No | Direct: Purple Switch |
| 47 | OBJECT_TYPE_TIMED_BOX | Breakable | bhvHiddenObject | MODEL_BREAKABLE_BOX | — | 0 | 1.0 | No | Direct: Breakable Box |
| 49 | OBJECT_TYPE_TEST_MARIO | Save & Test | — | MODEL_MARIO | — | 0 | 1.0 | No | Fake/type — no coopdx equivalent |
| 55 | OBJECT_TYPE_FLY_GUY | Fly Guy | bhvFlyGuy | MODEL_FLYGUY | OBJ_TYPE_IMBUABLE | 128 | 1.5 | Yes (2 coins) | Direct: Fly Guy |
| 57 | OBJECT_TYPE_AMP | Amp | bhvCirclingAmp | MODEL_AMP | — | 128 | 1.0 | No | Direct: Circling Amp |
| 59 | OBJECT_TYPE_MR_I | Mr. I | bhvMrI | MODEL_MAKER_MRI | IMBUABLE, BILLBOARD | 0 | 1.0 | Yes (5 coins) | Direct: Mr. I |
| 64 | OBJECT_TYPE_RED_FLAME | Red | bhvFlame | MODEL_RED_FLAME | BILLBOARD | 90 | 7.0 | No | Direct: Red Flame |
| 65 | OBJECT_TYPE_BLUE_FLAME | Blue | bhvFlame | MODEL_BLUE_FLAME | BILLBOARD | 90 | 7.0 | No | Direct: Blue Flame |
| 73 | OBJECT_TYPE_SIGN | Bill Board | bhvMessagePanel | MODEL_WOODEN_SIGNPOST | HAS_DIALOG | 0 | 1.0 | No | Direct: Wooden Signpost |
| 74 | OBJECT_TYPE_BUDDY | Bob-omb Buddy | bhvBobombBuddy | MODEL_BOBOMB_BUDDY | HAS_DIALOG | 0 | 1.0 | No | Direct: Bob-omb Buddy |
| 76 | OBJECT_TYPE_ON_OFF_BLOCK | On-Off Block | bhvOnOffBlock | MODEL_MAKER_BLOCK_OFF | — | 0 | 1.0 | No | Direct: On/Off Block |
| 84 | OBJECT_TYPE_TUXIE | Tuxie | bhvMakerTuxie | MODEL_MAKER_TUXIE | HAS_DIALOG | 0 | 1.0 | No | Direct: Tuxie (custom bhv) |
| 85 | OBJECT_TYPE_UKIKI | Ukiki | bhvMakerUkiki | MODEL_MAKER_UKIKI | HAS_DIALOG | 0 | 1.0 | No | Direct: Ukiki (custom bhv) |
| 90 | OBJECT_TYPE_TIMED_BLOCK | Inverted | bhvTimedBlock | MODEL_MAKER_BLOCK_OFF | — | 0 | 1.0 | No | Direct: Timed Block |

*(Note: Some objects use stock behaviors but custom models, or custom behaviors with stock models — see Categories B and C for details.)*

### Category B: MB64-Specific Behavior (34 objects)

Objects with MB64 custom behavior scripts (`bhv*` prefixed with MB64-specific logic, or extended stock behaviors):

| Index | Constant | Name | Behavior | Model | coopdx Mapping |
|---|---|---|---|---|---|
| 5 | OBJECT_TYPE_BIG_GOOMBA | Huge | bhvBigGoomba | MODEL_GOOMBA | Extended Goomba (custom size/HP) |
| 6 | OBJECT_TYPE_TINY_GOOMBA | Tiny | bhvTinyGoomba | MODEL_GOOMBA | Extended Goomba (custom size) |
| 8 | OBJECT_TYPE_BIG_PIRANHA_PLANT | Huge | bhvFirePiranhaPlantBig | MODEL_MAKER_PLANT | Custom fire piranha plant |
| 9 | OBJECT_TYPE_TINY_PIRANHA_PLANT | Tiny | bhvFirePiranhaPlant | MODEL_MAKER_PLANT | Custom fire piranha plant |
| 16 | OBJECT_TYPE_NOTEBLOCK | Noteblock | bhvNoteblock | MODEL_NOTEBLOCK | Extended note block (MB64 physics) |
| 22 | OBJECT_TYPE_CHILL_BULLY | Chill Bully | bhvSmallBully | MODEL_CHILL_BULLY | Stock behavior with frost effect |
| 23 | OBJECT_TYPE_HEAVE_HO | Heave-Ho | bhvHeaveHo | MODEL_MAKER_HEAVEHO | Stock Heave-Ho with MB64 coin spawning |
| 24 | OBJECT_TYPE_MOTOS | Motos | bhvMotos | MODEL_MAKER_MOTOS | Custom enemy spawn behavior |
| 25 | OBJECT_TYPE_TREE | Tree | bhvTree | MODEL_MAKER_TREE_1 | Custom tree interaction |
| 26 | OBJECT_TYPE_EXCL_BOX | Item Box | bhvExclamationBox | MODEL_EXCLAMATION_BOX | MB64-configurable contents |
| 27 | OBJECT_TYPE_MARIO_SPAWN | Mario Spawn | bhvSpawn | MODEL_SPAWN | Custom spawn point behavior |
| 29 | OBJECT_TYPE_REX | Rex | bhvRex | MODEL_REX | Extended Rex enemy |
| 32 | OBJECT_TYPE_CHICKEN | Chicken | bhvChicken | MODEL_MAKER_CHICKEN | Custom chicken NPC |
| 34 | OBJECT_TYPE_PHANTASM | Cosmic Phantasm | bhvPhantasm | MODEL_MARIO | Custom phantom enemy using Mario model |
| 35 | OBJECT_TYPE_BADGE | Badge | bhvBadge | MODEL_BADGE | Custom badge collection (MB64-specific) |
| 38 | OBJECT_TYPE_BIG_BOO | Big Boo | bhvBalconyBigBoo | MODEL_MAKER_BOO | Extended Big Boo |
| 39 | OBJECT_TYPE_BIG_BULLY | Big Bully | bhvBigBully | MODEL_BULLY | Extended Big Bully |
| 40 | OBJECT_TYPE_BIG_CHILL_BULLY | Big Chill Bully | bhvBigBully | MODEL_CHILL_BULLY | Extended Chill Bully |
| 41 | OBJECT_TYPE_WIGGLER | Wiggler | bhvWigglerHead | MODEL_WIGGLER_HEAD | Extended Wiggler |
| 42 | OBJECT_TYPE_BOWSER | Bowser | bhvBowser | MODEL_MAKER_BOWSER | Custom Bowser for MB64 |
| 43 | OBJECT_TYPE_PLATFORM_TRACK | Activated | bhvPlatformOnTrack | MODEL_CHECKERBOARD_PLATFORM | TRAJECTORY flag — needs custom path |
| 44 | OBJECT_TYPE_PLATFORM_LOOPING | Looping | bhvLoopingPlatform | MODEL_LOOPINGP | TRAJECTORY — custom loop path |
| 45 | OBJECT_TYPE_BOWLING_BALL | Bowling Ball | bhvBobBowlingBallSpawner | MODEL_BOWLING_BALL | Extended bowling ball spawner |
| 48 | OBJECT_TYPE_KOOPA_THE_QUICK | Koopa the Quick | bhvKoopa | MODEL_KOOPA_WITH_SHELL | TRAJECTORY + STAR — race behavior |
| 50 | OBJECT_TYPE_RECOVERY_HEART | Recovery Heart | bhvRecoveryHeart | MODEL_HEART | MB64 health system extension |
| 51 | OBJECT_TYPE_THWOMP | Thwomp | bhvThwomp | MODEL_THWOMP_MAKER | Extended Thwomp |
| 53 | OBJECT_TYPE_WHOMP | Whomp | bhvSmallWhomp | MODEL_WHOMP_MAKER | Extended Whomp |
| 54 | OBJECT_TYPE_GRINDEL | Grindel | bhvGrindel | MODEL_MAKER_GRINDEL | Extended Grindel |
| 56 | OBJECT_TYPE_LAKITU | Lakitu | bhvEnemyLakitu | MODEL_LAKITU_MAKER | Extended Lakitu enemy |
| 58 | OBJECT_TYPE_BOO | Boo | bhvBoo | MODEL_MAKER_BOO | Extended Boo (MB64 coins) |
| 60 | OBJECT_TYPE_SCUTTLEBUG | Scuttlebug | bhvScuttlebug | MODEL_MAKER_SCUTTLEBUG | Extended Scuttlebug |
| 66 | OBJECT_TYPE_FIRE_SPITTER | Fire Spitter | bhvFireSpitter | MODEL_BOWLING_BALL | Extended fire spitter |
| 67 | OBJECT_TYPE_FLAMETHROWER | Flamethrower | bhvFlamethrower | MODEL_MAKER_FLAMETHROWER | Custom flamethrower emitter |
| 68 | OBJECT_TYPE_SPINDRIFT | Spindrift | bhvSpindrift | MODEL_MAKER_SPINDRIFT | Extended Spindrift |
| 69 | OBJECT_TYPE_MR_BLIZZARD | Mr. Blizzard | bhvMrBlizzard | MODEL_MAKER_BLIZZARD | Extended Mr. Blizzard |
| 70 | OBJECT_TYPE_MONEYBAG | Moneybag | bhvMoneybagHidden | MODEL_MONEYBAG | Extended Moneybag |

### Category C: MB64-Specific Model (28 objects)

Objects that require custom MB64 models not present in stock SM64:

| Index | Constant | Name | Model | coopdx Mapping |
|---|---|---|---|---|
| 7 | OBJECT_TYPE_PIRANHA_PLANT | Normal | MODEL_MAKER_PLANT | Custom plant model |
| 42 | OBJECT_TYPE_BOWSER | Bowser | MODEL_MAKER_BOWSER | Custom Bowser model |
| 22 | OBJECT_TYPE_HEAVE_HO | Heave-Ho | MODEL_MAKER_HEAVEHO | Custom Heave-Ho model |
| 23 | OBJECT_TYPE_BULLET_BILL | Bullet Bill | MODEL_BILL_MAKER_2 | Custom Bullet Bill model |
| 24 | OBJECT_TYPE_MOTOS | Motos | MODEL_MAKER_MOTOS | Custom Motos model |
| 25 | OBJECT_TYPE_TREE | Tree | MODEL_MAKER_TREE_1 | Custom tree model |
| 27 | OBJECT_TYPE_MARIO_SPAWN | Mario Spawn | MODEL_SPAWN | Custom spawn marker |
| 29 | OBJECT_TYPE_CRABLET | Crablet | MODEL_MAKER_CRABLET | Custom crablet model |
| 34 | OBJECT_TYPE_PHANTASM | Cosmic Phantasm | MODEL_MARIO | Uses Mario model as enemy |
| 35 | OBJECT_TYPE_WARP_PIPE | Warp Pipe | MODEL_MAKER_PIPE | Custom pipe model |
| 51 | OBJECT_TYPE_THWOMP | Thwomp | MODEL_THWOMP_MAKER | Custom Thwomp model |
| 53 | OBJECT_TYPE_WHOMP | Whomp | MODEL_WHOMP_MAKER | Custom Whomp model |
| 54 | OBJECT_TYPE_GRINDEL | Grindel | MODEL_MAKER_GRINDEL | Custom Grindel model |
| 56 | OBJECT_TYPE_LAKITU | Lakitu | MODEL_LAKITU_MAKER | Custom Lakitu model |
| 58 | OBJECT_TYPE_SNUFIT | Snufit | MODEL_MAKER_SNUFIT | Custom Snufit model |
| 59 | OBJECT_TYPE_BOO | Boo | MODEL_MAKER_BOO | Custom Boo model |
| 60 | OBJECT_TYPE_MR_I | Mr. I | MODEL_MAKER_MRI | Custom Mr. I model |
| 61 | OBJECT_TYPE_SCUTTLEBUG | Scuttlebug | MODEL_MAKER_SCUTTLEBUG | Custom Scuttlebug model |
| 62 | OBJECT_TYPE_BOWSER_BOMB | Bowser Bomb | MODEL_MAKER_BOWSER_BOMB | Custom Bowser Bomb model |
| 63 | OBJECT_TYPE_FIRE_SPINNER | Fire Spinner | MODEL_MAKER_FIREBAR | Custom fire spinner model |
| 67 | OBJECT_TYPE_FLAMETHROWER | Flamethrower | MODEL_MAKER_FLAMETHROWER | Custom flamethrower model |
| 68 | OBJECT_TYPE_SPINDRIFT | Spindrift | MODEL_MAKER_SPINDRIFT | Custom Spindrift model |
| 69 | OBJECT_TYPE_MR_BLIZZARD | Mr. Blizzard | MODEL_MAKER_BLIZZARD | Custom Mr. Blizzard model |
| 71 | OBJECT_TYPE_SKEETER | Skeeter | MODEL_MAKER_SKEETER | Custom Skeeter model |
| 72 | OBJECT_TYPE_POKEY | Pokey | MODEL_MAKER_POKEY_HEAD | Custom Pokey model |
| 76 | OBJECT_TYPE_ON_OFF_BLOCK | On-Off Block | MODEL_MAKER_BLOCK_OFF | Custom block model |
| 77 | OBJECT_TYPE_WOODPLAT | Wooden Platform | MODEL_MAKER_WOODPLAT | Custom wooden platform |
| 78 | OBJECT_TYPE_RFBOX | Reinforced Box | MODEL_MAKER_RFBOX | Custom reinforced box |
| 80 | OBJECT_TYPE_SHOWRUNNER | Showrunner | MODEL_MAKER_SHOWRUNNER | Custom showrunner model |
| 81 | OBJECT_TYPE_CROWBAR | Crowbar | MODEL_MAKER_CROWBAR | Custom crowbar power-up model |
| 82 | OBJECT_TYPE_MASK | Bullet Bill Mask | MODEL_MAKER_MASK | Custom mask model |
| 83 | OBJECT_TYPE_TOAD | Toad | MODEL_MAKER_TOAD | Custom Toad NPC model |
| 84 | OBJECT_TYPE_TUXIE | Tuxie | MODEL_MAKER_TUXIE | Custom Tuxie model |
| 85 | OBJECT_TYPE_UKIKI | Ukiki | MODEL_MAKER_UKIKI | Custom Ukiki model |
| 86 | OBJECT_TYPE_MOLEMAN | Moleman | MODEL_MAKER_MOLEMAN | Custom Moleman model |
| 87 | OBJECT_TYPE_COBIE | Cobie | MODEL_MAKER_COBIE | Custom Cobie model |
| 88 | OBJECT_TYPE_CONVEYOR | Conveyor | MODEL_MAKER_CONVEYOR_HALF | Custom conveyor model |
| 92 | OBJECT_TYPE_TRIGGER | Star Trigger | MODEL_MAKER_IMBUE_TRIGGER | Custom trigger model |
| 93 | OBJECT_TYPE_TRIGGER_STAR | Star Trigger | MODEL_NONE | Triggers Star |

### Object Flags Reference

| Flag Constant | Description |
|---|---|
| `OBJ_TYPE_BILLBOARD` | Object renders as billboard (always faces camera) |
| `OBJ_TYPE_IMBUABLE` | Supports imbue coins/items being placed on adjacent faces |
| `OBJ_TYPE_IMBUABLE_COINS` | Imbuable with coin spawning behavior |
| `OBJ_TYPE_IMBUABLE_TRIGGER` | Triggers imbue effect when placed |
| `OBJ_TYPE_TRAJECTORY` | Uses trajectory/path definition for movement |
| `OBJ_TYPE_STAR` | Counts toward level star collection |
| `OBJ_TYPE_HAS_DIALOG` | Supports dialog/text interaction |
| `OBJ_OCCUPY_INNER` | Occupies inner block (1-tile footprint) |
| `OBJ_OCCUPY_OUTER` | Occupies outer block |
| `OBJ_OCCUPY_FULL` | Occupies full grid cell |

---

## 4. Collision Surface Type Mapping

MB64 materials each carry a `TerrainData col` field that maps directly to SM64 surface types. Since both MB64 and coopdx use the same `surface_terrains.h` enum, the mapping is a **direct pass-through**.

Below is the complete list of all SURFACE_* values used in `mb64_mat_table[]`, with the coopdx `COL_TRI_INIT` equivalent:

| SURFACE_* Value | Hex | Used By Materials | coopdx COL_TRI_INIT |
|---|---|---|---|
| SURFACE_DEFAULT | 0x00 | Stone, Bricks, Cut Stone, Metal, hazard variants | COL_TRI_INIT(SURFACE_DEFAULT, n) |
| SURFACE_GRASS | 0x7C | Grass, Carpet, Flower top, MC Oak Leaves, Retro Treetop | COL_TRI_INIT(SURFACE_GRASS, n) |
| SURFACE_SAND | 0x7E | Sand, Desert Sand, MC Sand | COL_TRI_INIT(SURFACE_SAND, n) |
| SURFACE_SNOW | 0x7D | Snow | COL_TRI_INIT(SURFACE_SNOW, n) |
| SURFACE_NOT_SLIPPERY | 0x15 | Dirt, stone variants, tiling, wood (most), metal flooring | COL_TRI_INIT(SURFACE_NOT_SLIPPERY, n) |
| SURFACE_VERY_SLIPPERY | 0x13 | Icy Rock, Snow Roof | COL_TRI_INIT(SURFACE_VERY_SLIPPERY, n) |
| SURFACE_ICE | 0x2E | Ice | COL_TRI_INIT(SURFACE_ICE, n) |
| SURFACE_HANGABLE_MESH | 0x05 | All mesh/grille materials (RHR Mesh, VP Mesh, HMC Mesh, etc.) | COL_TRI_INIT(SURFACE_HANGABLE_MESH, n) |
| SURFACE_CREAKWOOD | 0x7F | All wood materials, MC Oak Log top/side, MC Wood Planks | COL_TRI_INIT(SURFACE_CREAKWOOD, n) |
| SURFACE_BURNING | 0x01 | Retro Lava, MC Lava, MC Flowing Lava | COL_TRI_INIT(SURFACE_BURNING, n) |
| SURFACE_BURNING_ICE | 0x02 | Server Acid, Hazard Ice | COL_TRI_INIT(SURFACE_BURNING_ICE, n) |
| SURFACE_BURNING_BUBBLES | 0x03 | Lava, Lava (Old) | COL_TRI_INIT(SURFACE_BURNING_BUBBLES, n) |
| SURFACE_CRYSTAL | 0x80 | Crystal | COL_TRI_INIT(SURFACE_CRYSTAL, n) |
| SURFACE_INSTANT_QUICKSAND | 0x23 | Quicksand, Cosmic Void | COL_TRI_INIT(SURFACE_INSTANT_QUICKSAND, n) |
| SURFACE_DEEP_QUICKSAND | 0x22 | Slow Quicksand | COL_TRI_INIT(SURFACE_DEEP_QUICKSAND, n) |
| SURFACE_DEATH_PLANE | 0x0A | Boundary outer floor (death plane) | COL_TRI_INIT(SURFACE_DEATH_PLANE, n) |
| SURFACE_NO_CAM_COLLISION | 0x76 | Fence collision | COL_TRI_INIT(SURFACE_NO_CAM_COLLISION, n) |
| SURFACE_VANISH_CAP_WALLS | 0x7B | Bars collision, MC Glass | COL_TRI_INIT(SURFACE_VANISH_CAP_WALLS, n) |

> **Note:** For boundary rendering, the outer floor always uses `SURFACE_DEATH_PLANE`. The inner floor uses the surface type from the `boundary_mat` theme slot's top material. Walls use the side material's surface type, except transparent walls which default to `SURFACE_DEFAULT`.

---

## 5. Face Culling Logic

MB64 computes face visibility at runtime using the `should_cull()` algorithm. Since coopdx uses static geometry, **the converter must pre-bake the culling decision** — emitting only triangles that MB64 would actually render.

### should_cull() Algorithm

The `should_cull(pos, direction, faceshape, rot)` function is called for each face of each tile during rendering. It returns `TRUE` if the face should be culled (hidden), `FALSE` if it should be rendered.

```
Input:
  pos[3]       — Grid coordinates of the current tile (s8 x, y, z)
  direction     — Face direction: UP(0), DOWN(1), POS_X(2), NEG_X(3), POS_Z(4), NEG_Z(5)
  faceshape     — MB64_FACESHAPE_* value from terrain data
  rot           — Tile rotation (0–3)

Output:
  TRUE = cull this face (don't render)
  FALSE = render this face
```

**Step 1: Early Exit — Empty faceshape**
```
if (faceshape & MB64_FACESHAPE_EMPTY) return FALSE;
```
Faces with `faceshape & 0x40 != 0` or `faceshape & 0x80 != 0` are "empty" and are not rendered. The converter simply skips emitting geometry for these faces.

**Step 2: Early Exit — Culling disabled**
```
if (mb64_render_culling_off) return FALSE;
```
During preview rendering in the custom theme menu, culling is disabled.

**Step 3: Rotate direction**
```
direction = rotate_direction(direction, rot);
```
The face direction is rotated by the tile's rotation value using `mb64_rotated_dirs[rot][dir]`.

**Step 4: Ceiling check**
```
if (AT_CEILING(pos[1]) && direction == MB64_DIRECTION_UP) return TRUE;
```
The `AT_CEILING(y)` macro: `(boundary & MB64_BOUNDARY_CEILING) && (y == boundary_height - 1)`. If there's a ceiling and this face points upward from the top row, cull it.

**Step 5: Out-of-range check**
```
if (!coords_in_range(adjPos)) {
    if (direction == UP) return FALSE;          // Never cull top face at boundary
    if (direction == DOWN) return has_inner_floor; // Cull bottom if inner floor exists
    return has_inner_walls && pos[1] < boundary_height;
}
```
If the adjacent position is outside the valid grid:
- UP faces: always render (to prevent open sky)
- DOWN faces: cull if boundary has `MB64_BOUNDARY_INNER_FLOOR`
- SIDE faces: cull only if boundary has `MB64_BOUNDARY_INNER_WALLS` and tile is below boundary height

**Step 6: Adjacent tile type check**
```
adjTile = get_grid_tile(adjPos)
switch (adjTile->type):
    case TILE_TYPE_CULL:
        return TRUE    // Always cull when adjacent to cull marker
    case TILE_TYPE_TROLL:
        if (mb64_build_collision_type == 0) return FALSE
        // For rendering, troll faces are not culled (invisible blocks)
        // For collision, troll faces ARE culled normally
        break
```

**Step 7: Material cutout comparison**
```
if (cutout_skip_culling_check(get_mat(pos), adjTile->mat, direction)) return FALSE;
```
The `cutout_skip_culling_check` compares material classifications:
- `CLASS_OPAQUE` (mattype < MAT_CUTOUT)
- `CLASS_HOLLOW_TRANSPARENT` (opaque side + transparent top)
- `CLASS_HOLLOW_CUTOUT` (opaque side + cutout top)
- `CLASS_CUTOUT` (mattype == MAT_CUTOUT)
- `CLASS_TRANSPARENT` (mattype > MAT_CUTOUT)

Rules:
- If same material → skip culling only if both are `CLASS_TRANSPARENT`
- If `curMatClass < otherMatClass` → don't cull (cur is "more visible")
- If `curMatClass > otherMatClass` → proceed to face shape comparison
- Special case: `HOLLOW_CUTOUT` / `HOLLOW_TRANSPARENT` with DOWN direction

**Step 8: Adjacent face shape lookup**
```
otherFaceshape = get_faceshape(adjPos, direction ^ 1);
// direction ^ 1 = opposite face (UP↔DOWN, POS_X↔NEG_X, POS_Z↔NEG_Z)
```

**Step 9: Face shape comparison**
```
if (otherFaceshape & MB64_FACESHAPE_EMPTY) return FALSE;
if (otherFaceshape == MB64_FACESHAPE_FULL) return TRUE;
if (faceshape == MB64_FACESHAPE_FULL) return FALSE;
```
- Adjacent is empty → render this face
- Adjacent is FULL → cull this face (it's behind a solid face)
- This face is FULL but adjacent is not → render this face

**Step 10: TOPTRI / TOPHALF matching**
```
if (faceshape == TOPTRI || faceshape == TOPHALF) {
    if (otherFaceshape == faceshape) return (otherrot == rot);
    else return FALSE;
}
```
If both faces have the same top triangle/half faceshape, only cull if rotations match.

**Step 11: Slab/Pole face matching**
```
if (faceshape == BOTTOMSLAB || faceshape == TOPSLAB || faceshape == POLETOP) {
    if (otherFaceshape == faceshape) return TRUE;
}
```
Matching slab/pole faces cull each other.

**Step 12: Face flip detection**
```
if (faceshape == (otherFaceshape ^ 1)) return TRUE;
```
If the adjacent face is the "flipped" version (e.g., TRI_1 ↔ TRI_2, DOWNTRI_1 ↔ DOWNTRI_2), cull this face.

**Step 13: Slab priority lists**
```
bottom_slab_prios (0x10): UPPERGENTLE_1, UPPERGENTLE_2, BOTTOMSLAB
top_slab_prios (0x20): DOWNUPPERGENTLE_1, DOWNUPPERGENTLE_2, TOPSLAB
if ((faceshape & 0x10 && otherFaceshape & 0x10) ||
    (faceshape & 0x20 && otherFaceshape & 0x20))
    return faceshape > otherFaceshape;
```
Within the same priority list (bottom slab 0x10 or top slab 0x20), higher values take priority (cull lower values).

**Step 14: Default — don't cull**
```
return FALSE;
```

### should_cull_topslab_check()

Called after `should_cull` returns FALSE for grass overhang detection:

```
if (cutout_skip_culling_check(curMat, adjMat, direction)) return FALSE;
otherFaceshape = get_faceshape(adjPos, direction);
if (otherFaceshape >= DOWNUPPERGENTLE_1 && otherFaceshape <= TOPSLAB) return TRUE;
return FALSE;
```

This catches cases where grass should overhang gently-sloped tiles below it.

### Converter Implementation Requirements

The converter must:

1. **Replicate the full culling algorithm** — For each tile in the grid, evaluate `should_cull()` for each face of that tile's geometry. Only emit triangles for faces where `should_cull()` returns `FALSE`.

2. **Replicate material indirection** — Compute material classes by resolving each tile's `mat` field through the theme's material slots to get the render type.

3. **Handle rotation** — Apply tile rotation to both vertex coordinates AND face direction lookups.

4. **Handle boundary settings** — The converter must read the level header's boundary bitfield and use it for the out-of-range and ceiling checks.

5. **Bars adjacency** — For `TILE_TYPE_BARS`, compute adjacencies first, then determine which quad lists to emit (connected vs. unconnected).

6. **Waterlogged culling** — For tiles with `waterlogged` flag, apply `block_side_is_solid()` logic from `gfx.c` to determine if side faces should be culled against adjacent water blocks.

### Direction Lookup Tables

**6-direction encoding:**
| Dir | Index | Opposite (dir ^ 1) |
|-----|-------|--------------------|
| UP | 0 | 1 |
| DOWN | 1 | 0 |
| POS_X | 2 | 3 |
| NEG_X | 3 | 2 |
| POS_Z | 4 | 5 |
| NEG_Z | 5 | 4 |

**cullOffsetLUT[6][3]:**
```
UP:    {0, 1, 0}
DOWN:  {0, -1, 0}
POS_X: {-1, 0, 0}  (note: negative X offset = positive X direction in grid)
NEG_X: {1, 0, 0}
POS_Z: {0, 0, -1}  (note: negative Z offset = positive Z direction in grid)
NEG_Z: {0, 0, 1}
```

**mb64_rotated_dirs[4][6]:**
```
rot=0: {UP, DOWN, POS_X, NEG_X, POS_Z, NEG_Z}  // identity
rot=1: {UP, DOWN, NEG_Z, POS_Z, POS_X, NEG_X}  // 90° CW
rot=2: {UP, DOWN, NEG_X, POS_X, NEG_Z, POS_Z}  // 180°
rot=3: {UP, DOWN, POS_Z, NEG_Z, NEG_X, POS_X}  // 270° CW
```

---

## 6. Coordinate System Conversion

### GRID_TO_POS Formula

MB64 uses a 64×64×64 grid of tiles. Each tile spans 256 world units. The grid is centered on the origin of the SM64 world.

```c
#define TILE_SIZE 256
#define GRID_TO_POS(gridx) ((gridx) * TILE_SIZE - (32 * TILE_SIZE) + TILE_SIZE / 2)
// Equivalently: gridx * 256 - 8064
```

This maps grid coordinates 0–63 to world coordinates:

| Grid | World Coordinate | Description |
|------|-----------------|-------------|
| 0 | -8064 | Minimum grid edge |
| 8 | -5888 | Medium-size inner border |
| 16 | -3840 | Small-size inner border |
| 31 | -128 | Near origin, left side |
| 32 | 0 | Exact world origin |
| 33 | 256 | Near origin, right side |
| 47 | 3840 | Small-size outer border |
| 55 | 5888 | Medium-size outer border |
| 63 | 8064 | Maximum grid edge |

### Grid Size Subregions

The level header's `size` field determines which grid region is valid:
- **Small:** 16–47 (32 tiles), valid range 32³
- **Medium:** 8–55 (48 tiles), valid range 48³
- **Large:** 0–63 (64 tiles), valid range 64³

Tiles outside the valid range do not render.

### Collision Vertex Transformation

Within each tile, vertex coordinates use a local s8 grid from 0 to 16. These are transformed to world coordinates by the collision generator:

```c
// From collision.c: generate_boundary_quad_collision()
newVtx[j][0] = quadList[i].vtx[j][0] * size * 4;
newVtx[j][1] = (quadList[i].vtx[j][1] * yHeight + yBottom) * TILE_SIZE;
newVtx[j][2] = quadList[i].vtx[j][2] * size * 4;
```

Where `size = TILE_SIZE / 16 = 16`. So the per-tile formula is:
```
world_x = grid_x * 256 + (local_vx - 8) * 16
world_y = base_y * 256 + local_vy * 16
world_z = grid_z * 256 + (local_vz - 8) * 16
```

The `(local_v - 8)` centering means local vertex 8 maps to the tile center, 0 maps to the far edge, 16 maps to the near edge.

### Tile Rotation

Tile rotation values (2-bit field, 0–3) affect both vertex positions and face directions:

```c
void mb64_transform_vtx_with_rot(s8 v[][3], s8 oldv[][3], u32 rot) {
    for each vertex i:
        x = oldv[i][0]; z = oldv[i][2];
        switch (rot):
            case 0: v[i][0] = x;     v[i][2] = z;     break;
            case 1: v[i][0] = z;     v[i][2] = 16-x;  break;  // 90° CW
            case 2: v[i][0] = 16-x;  v[i][2] = 16-z;  break;  // 180°
            case 3: v[i][0] = 16-z;  v[i][2] = x;     break;  // 270° CW
        v[i][1] = oldv[i][1];  // Y unchanged
}
```

### Object Position Conversion

Object positions in `.mb64` files use `u8` grid coordinates (0–255), with the same `GRID_TO_POS` formula:
```c
obj_world_x = GRID_TO_POS(obj.x);
obj_world_y = GRID_TO_POS(obj.y);
obj_world_z = GRID_TO_POS(obj.z);
```

Object rotation: `obj.rot` (0–3) maps to SM64 yaw angles:
```
yaw = obj.rot * 0x4000  // 0 → 0°, 1 → 90°, 2 → 180°, 3 → 270°
```

---

## 7. Boundary/Water Mapping

### Boundary Bitfield

The level header's `boundary` field (3 bits in the template struct, expanded to 5 bits) controls the arena enclosure:

| Bit | Constant | Description |
|-----|----------|-------------|
| 0 | `MB64_BOUNDARY_INNER_FLOOR` | Main floor at Y=-32 (world: -8192) |
| 1 | `MB64_BOUNDARY_OUTER_FLOOR` | Outer death floor at Y=-40 (world: -10240) |
| 2 | `MB64_BOUNDARY_INNER_WALLS` | Walls going up to boundary height |
| 3 | `MB64_BOUNDARY_OUTER_WALLS` | Outer walls extending downward (plateau) |
| 4 | `MB64_BOUNDARY_CEILING` | Ceiling at boundary_height-32 |

### Boundary Material Selection

Boundary materials are selected from the theme via the `boundary_mat` field (4-bit index into the 10 theme slots):
- **Top material:** `TOPMAT(boundary_mat)` — used for inner floor and wall tops
- **Side material:** `MATERIAL(boundary_mat)` — used for wall sides

### Boundary Component Mapping to coopdx

| MB64 Boundary | Y Position (grid) | Y Position (world) | coopdx Mapping |
|---|---|---|---|
| **Death Plane** (always present) | -40 | -10240 | `COL_TRI_INIT(SURFACE_DEATH_PLANE, 6)` — 6 triangles (4 quads split into 8 tris reduced by culling) |
| **Inner Floor** | -32 | -8192 | `COL_TRI_INIT(TOPMAT(boundary_mat).col, 2)` — 2 triangles for floor quad |
| **Outer Walls** | -33 to -42 (10-unit tall) | -8192+16 to -8192−256 | Walls with fade. Side material. Transparent render mode for fade zone (-42 to -33). |
| **Inner Walls** | -33 to boundary_height | -8192+16 upward | Walls up to boundary height. Side material. If no floor, fade at bottom. |
| **Ceiling** | boundary_height-32 | boundary_height × 256 - 8192 | `COL_TRI_INIT(sidematerial.col, 6)` — inverted triangles |

### Boundary Rendering Rules

1. **Outer walls** render as transparent fade from Y=-42 to Y=-33 (grid coords), using side material. Backface shows if top material is cutout and side material is ≤ cutout.
2. **Inner walls** render from floor to boundary height. If no inner floor, render a fade zone from -40 to bottomY.
3. **Death plane** always renders below everything, using boundary grid size.
4. **Edge decals**: If top material differs from side material, render a 1-unit tall decal rim at the top of inner walls using the top material's texture.

### Water Level Handling

MB64 has two water mechanisms:

**1. Global Water Level**
- Level header `water` field (6-bit, value 0–63)
- Value 0 = no water; otherwise grid Y coordinate for water surface
- Water renders as a flat transparent plane at `GRID_TO_POS(water)` Y
- Uses theme water texture (`mb64_water_texs[theme->water]`)
- Surface is 256 units below the grid water level (half tile offset)

**2. Per-Tile Waterlogged Flag**
- Tile bitfield has a `waterlogged` flag (1 bit)
- Waterlogged tiles use `mb64_terrain_topwater` or `mb64_terrain_shallowwater` geometry
- Side faces of waterlogged blocks are rendered unless adjacent blocks are "solid"
- `block_side_is_solid()` in `gfx.c` determines if water should be visible on a given face

**Water Side Culling Logic:**
```
block_side_is_solid(adjMat, mat, direction):
    if adjMat's adjacent face is CLASS_CUTOUT → not solid (culled)
    if adjMat is not CLASS_HOLLOW_CUTOUT → solid (rendered)
    // Both are hollow cutouts:
    if mat's DOWN face is not CLASS_HOLLOW_CUTOUT → solid
    else → not solid
```

### coopdx Water Mapping

**Global water level:**
- Emit a `COL_WATER_BOX` for the entire boundary area at the water level height:
```
COL_WATER_BOX(0, min_x, min_z, max_x, max_z, water_world_y)
```

**Per-tile waterlogged blocks:**
- Emit collision surfaces for `mb64_terrain_shallowwater_quads` or `mb64_terrain_topwater_quads` as appropriate
- Use `SURFACE_FLOWING_WATER` for the water surface, or custom surface type for the side walls

**Standalone water blocks (TILE_TYPE_WATER):**
- Emit the appropriate water quadlist geometry with SURFACE_WATER or SURFACE_FLOWING_WATER

---

## 8. Imbue System Mapping

### Imbue Data

The imbue system adds collectible items (coins, stars, power-ups) to tiles. Each tile can have an imbue field (8-bit enum). The imbue table maps each imbue type to its coin count, model, and display color:

| Imbue Index | Constant | Coins | Model | Color | Description |
|---|---|---|---|---|---|
| 0 | `IMBUE_NONE` | 0 | None | — | No imbue |
| 1 | `IMBUE_STAR` | 0 | `MODEL_MAKER_IMBUE_STAR` | Yellow (IMBUE_YELLOW) | Star marker |
| 2 | `IMBUE_THREE_COINS` | 3 | `MODEL_MAKER_IMBUE_COIN` | Yellow | 3 yellow coins spawn |
| 3 | `IMBUE_ONE_COIN` | 1 | `MODEL_MAKER_IMBUE_COIN` | Yellow | 1 yellow coin spawns |
| 4 | `IMBUE_GREEN_COIN` | 3 | `MODEL_MAKER_IMBUE_COIN` | Green | 3 green coins spawn |
| 5 | `IMBUE_BLUE_COIN` | 5 | `MODEL_MAKER_IMBUE_COIN` | Blue | 5 blue coins spawn |
| 6 | `IMBUE_RED_SWITCH` | 0 | `MODEL_MAKER_IMBUE` | Red | Red coin switch trigger |
| 7 | `IMBUE_BLUE_SWITCH` | 0 | `MODEL_MAKER_IMBUE` | Blue | Blue coin switch trigger |
| 8 | `IMBUE_RED_COIN` | 2 | `MODEL_MAKER_IMBUE_COIN` | Red | 2 red coins spawn |
| 9 | `IMBUE_TRIGGER` | 0 | `MODEL_MAKER_IMBUE_TRIGGER` | Orange | Star trigger collector |
| 10 | `IMBUE_CROWBAR` | 0 | `MODEL_MAKER_IMBUE` | Green | Crowbar power-up spawn |
| 11 | `IMBUE_BULLET_MASK` | 0 | `MODEL_MAKER_IMBUE` | Pink | Bullet Bill Mask power-up |
| 12 | `IMBUE_BADGE_BASE` | 0 | `MODEL_MAKER_IMBUE_BADGE` | — | Badge platform spawn |

### Color Enum

| Color | Value | Description |
|---|---|---|
| `IMBUE_YELLOW` | 1 | Yellow (standard coins, star) |
| `IMBUE_GREEN` | 2 | Green (green coins, crowbar) |
| `IMBUE_BLUE` | 3 | Blue (blue coins, blue switch) |
| `IMBUE_RED` | 4 | Red (red coins, red switch) |
| `IMBUE_ORANGE` | 5 | Orange (triggers) |
| `IMBUE_PINK` | 6 | Pink (bullet mask) |

### Imbue Model Properties

```
struct imbue_model {
    model     — Display model (MODEL_MAKER_IMBUE_*)
    billboarded — Whether to face camera (1) or not (0)
    doShrink  — Shrinks on collection (1)
    doMove    — Floats upward on collection (1)
    scale     — Initial scale
    spin      — Spin animation ID
};
```

### Conversion Logic

For tiles with imbue, the converter must:

1. **Imbue on tiles:** Imbues are spawned on the faces of a tile. The converter must determine which faces have the imbue item based on MB64's adjacency rules (imbue items face outward into empty/adjacent space).

2. **Imbue on objects:** Some objects also have an imbue field (`.mb64_obj.imbue`), which spawns coins when the object is collected/destroyed.

### coopdx Behavior Parameter Mapping

| Imbue Type | coopdx Behavior Script | coopdx Model | bparam | Notes |
|---|---|---|---|---|
| IMBUE_STAR | `bhvStar` or equivalent star collectible | `MODEL_STAR` | 0 | Place as collectible star |
| IMBUE_THREE_COINS | `bhvThreeCoinsSpawn` | N/A | 0 | Spawns 3 coins on activation |
| IMBUE_ONE_COIN | `bhvSingleCoinGetsSpawned` | `MODEL_YELLOW_COIN` | 0 | Spawns 1 coin |
| IMBUE_GREEN_COIN | `bhvGreenCoin` (×3) | `MODEL_GREEN_COIN` | 0 | Spawn 3 green coins |
| IMBUE_BLUE_COIN | `bhvHiddenBlueCoin` (×5) | `MODEL_BLUE_COIN` | 0 | Spawn 5 blue coins after switch |
| IMBUE_RED_SWITCH | `bhvRedCoinSwitch` | `MODEL_RED_COIN` | 0 | Activate red coin timer |
| IMBUE_BLUE_SWITCH | `bhvBlueCoinSwitch` | `MODEL_BLUE_COIN_SWITCH` | 0 | Activate blue coins |
| IMBUE_RED_COIN | `bhvRedCoin` (×2) | `MODEL_RED_COIN` | 0 | 2 red coins for star |
| IMBUE_TRIGGER | Custom `bhvStarTrigger` or `bhvFloorSwitchHiddenObjects` | N/A | 0 | Trigger star availability |
| IMBUE_CROWBAR | `bhvCrowbarPower` or extended behavior | `MODEL_MAKER_CROWBAR` | 0 | Power-up item |
| IMBUE_BULLET_MASK | `bhvBMask` or extended behavior | `MODEL_MAKER_MASK` | 0 | Power-up item |
| IMBUE_BADGE_BASE | `bhvBadge` or extended behavior | `MODEL_BADGE` | 0 | Badge collectible |

### Imbuable Objects

Objects with the `OBJ_TYPE_IMBUABLE` flag can have imbue coins placed on their adjacent faces. When the object is collected/destroyed, the imbue coins spawn. Objects with `OBJ_TYPE_IMBUABLE_COINS` have extended coin-spawning logic.

For these objects, the converter must place coin spawn behaviors at the adjacent face positions determined by the MB64 object's imbue configuration.

---

## Appendix A: .mb64 File Format Summary

The tile bitfield layout (4 bytes, little-endian on N64):
```
| x:6 | y:6 | z:6 | type:5 | mat:4 | rot:2 | waterlogged:1 |
```

The object layout (8 bytes):
```
| bparam:8 | x:8 | y:8 | z:8 | type:8 | rot:8 | imbue:8 | pad:8 |
```

The level save header (`mb64_level_save_header`):
- Magic string "MB64-v1.1" (10 bytes) + version byte (1 byte)
- Template struct: music envfx bg theme boundaryMat boundaryHeight boundary water spawnHeight platform platformmat
- Custom theme data
- Grid size field
- Tile count and object count

---

## Appendix B: Version Handling

MB64 version 1.1 shifted tile type enum values: types ≥ 12 were shifted by 2 to make room for new tile types. The converter must:
1. Detect the version from the file header
2. For version 1.0 files, remap tile types:
   - Old types 12–15 → new types 14–17 (UGENTLE, DUGENTLE, LGENTLE, DLGENTLE)
   - Old types 16–17 → new types 19–20 (SSLOPE, SSLAB)
   - Old types 18–21 → new types 23–26 (FENCE, POLE, BARS, WATER)