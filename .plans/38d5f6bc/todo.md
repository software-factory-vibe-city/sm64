# Todo: Produce sm64-mb64-notes-and-annotations.md

- [x] Write Section 1: File Layout (top-level dirs, src/mb64/ purpose per file, src/libcart/ structure, Makefile/build notes)
- [x] Write Section 2: .mb64 On-Disk Format (header struct with fields/sizes, tile array, object array, FATFS f_read/f_write serialization, big-endian note, version upgrade)
- [x] Write Section 3: In-Memory Level Representation (mb64_tile, mb64_obj, mb64_grid_obj, mb64_terrain_poly, mb64_terrain, mb64_tilemat_def, mb64_theme, mb64_material, mb64_topmaterial, mb64_object_info, mb64_custom_theme, mb64_comptraj, mb64_template, mb64_sram_config)
- [x] Write Section 4: MB64-Specific Systems — Tile Themes (theme table, 10 materials per theme, custom theme, mat/topmat indirection); Face Culling (get_faceshape, get_side_class, should_cull, BlockSideClassifications enum, faceshape enum, growth types); Custom Objects (mb64_object_type_list mapping, display funcs); Collision Generation (collision.c functions, surface creation from terrain polys)
- [x] Write Section 5: Renderer Divergence (F3DEX2/F3DZEX microcode, N64 display lists, RDP textures, Gfx/Vtx types, render mode table)
- [x] Write Section 6: Converter Implications (face culling replication, theme material translation, object type mapping to coopdx, terrain type enumeration)
- [x] Verify document resolves all TODOs from MB64_format.md and MB64_memory_representation.md
- [x] Final review: check file exists, grep for key terms, verify accuracy
