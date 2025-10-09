
## Common behavior confirmed across materials

- **Texture keys (synonyms):**  
  - Albedo/Base: `diffusemap`, `albedomap`, `basecolormap`, `albedo`, `basecolor`, `colormap`, `color`, `diffuse`, plus numbered variants (`...1..4`) for multi-layer materials.  
  - Normal: `normalmap`, `bumpmap`, `normal`, plus numbered variants (`...1..4`).  
- **Streams (numeric params):**  
  - `tileuv` `(sx, sy)` and `offsetuv` `(ox, oy)` applied on the Mapping node.  
  - `normallevel` → Normal Map strength.  
  - `reflectlevel` → Principled Specular (0..1).  
  - `emissivelevel`, `glowlevel`, `difflevel` as noted above.  
- **UV set selection:** first available UV set (e.g., `UV0`) is used for all textures in that material.  
- **Hashed file lookup:** when entries carry `value_hash`, we resolve DDS/PNG/TGA/JPG/TIF/EXR by hash as a fallback to name-based lookup.  
- **Vertex colors:** read from a color attribute (we try `Col`, `colorSet1`, `Color`, etc.). Used as mask in `labsSubMix`/`labsSuperMix`, and available for “VertColor” families.

# Types

### Model

**Confirmed behavior (from parsed assets):**
- Appears as a non-rendering placeholder/material entry.
- No textures and no parameter streams attached.
- In files where `Model` is present (e.g., `spikemoment_icon.bmdl`), the visible rendering is driven by other materials (e.g., `labsUnlit`) while `Model` remains unused for shading.

**Importer guidance:**
- When encountering `Model`, create either:
  - An empty material slot, or
  - A minimal Principled BSDF with default values (opaque), **no textures**.
- Do not assume normals/vertex colors/alpha from `Model`; none were found associated in inspected assets.
- UV selection is irrelevant for `Model` itself (no textures), but keep your standard UV0 choice for consistency.
- Treat `Model` as a metadata/organizational entry rather than a shader that should influence final look.

**Example observed:**
- In `spikemoment_icon.bmdl`:
  - Materials: `Model`, `labsUnlit`, `labsUnlit`.
  - `Model` has zero textures/streams.
  - The two `labsUnlit` materials use `diffuseMap = "white"` with `UV0=map1` and handle the actual on-screen result.


---

### labsChrome

**Confirmed behavior (from parsed assets):**
- Extends `labsGeneric` with an additional **environment/reflection texture**: `envMap`.
- Always uses **albedo (diffuseMap)** and **normal (normalMap)** with **UV0** (first UV set).
- Materials consistently include tangent/bitangent streams (`Tangent0`, `BiNormal0`), confirming **tangent-space normal mapping**.
- No vertex-color usage observed in the inspected `labsChrome` samples.
- Typical `envMap` values found: names like `..._cubemap_D`, `default_reflection`, `All_cubemap_generic_D`, `Citadel_reflection`.

**Texture keys:**
- Base/Albedo: same synonyms as `labsGeneric` (`diffuseMap`, `albedoMap`, `baseColorMap`, `albedo`, `baseColor`, `colorMap`, `color`, `diffuse`).
- Normal: `normalMap`, `bumpMap`, `normal`.
- **Environment:** `envMap` (cube/reflection map) — this is the distinguishing input for `labsChrome`.

**Streams (mapping & attributes):**
- `Position=position`
- `UV0=uv:map1` (the first UV set)
- `Normal=normal`
- `Tangent0=tangent:map1`
- `BiNormal0=binormal:map1`

**Importer guidance (safe & conservative):**
- Treat `labsChrome` as a `labsGeneric` variant **plus reflections**:
  - Use the albedo texture in sRGB and the normal map as Non-Color with a Normal Map node.
  - If `envMap` is present, wire it as a reflection source (implementation details can vary by DCC; keep it optional and non-blocking if the format isn’t natively supported).
- Default UV choice: `UV0` for albedo/normal (as in `labsGeneric`).
- Since no numeric reflection/roughness streams were found in inspected samples, prefer stable defaults for specular/roughness and avoid guessing unsupported controls.


---

### labsChromeVertColor

**Confirmed behavior (from parsed assets):**
- Extends `labsChrome` with **vertex color input**.
- Uses the same texture trio as `labsChrome`:
  - **Albedo/Base**: `diffuseMap` (same synonyms as `labsGeneric`)
  - **Normal**: `normalMap` / `bumpMap` / `normal` (tangent-space)
  - **Environment/Reflection**: `envMap` (cube/reflection map)
- UVs: first available UV set (e.g., `UV0`).
- Tangent-space support is explicit (streams include tangent/bitangent).
- **Vertex color stream present**:
  - `Color0 = color:colorSet1`
  - Observed consistently across samples.

**Texture keys observed:**
- Base/Albedo (examples): `diffuseMap=..._D`
- Normal (examples): `normalMap=..._N`
- Environment (examples): `envMap=IslandDefault_reflection`, `envMap=All_cubemap_generic_D`, `envMap=editorDefault_reflection`

**Streams (mapping & attributes):**
- `Position = position`
- `UV0 = uv:map1`
- `Normal = normal`
- `Tangent0 = tangent:map1`
- `BiNormal0 = binormal:map1`
- `Color0 = color:colorSet1`  ← vertex color attribute present

**Importer guidance (safe & conservative):**
- Build it like `labsChrome` (albedo + normal + optional env map).
- Expose **vertex color (Color Attribute)** named e.g. `Col` / `colorSet1` in the node tree.
- Do **not** hardcode a specific tint/mask math here (the assets confirm the presence of `Color0`, not the exact formula). Make the attribute available so downstream nodes/shaders can consume it.
- Keep the same UV selection (`UV0`) and tangent-space normal setup as `labsChrome`.


---

### labsCrystal

**Confirmed behavior (from parsed assets):**
- Uses the same core inputs as chrome-like materials:
  - **Albedo/Base**: `diffuseMap`
  - **Normal**: `normalMap` / `bumpMap` / `normal` (tangent-space)
  - **Environment/Reflection**: `envMap` (cube/reflection map)
- UVs: first available layer (`UV0 = uv:map1`) for albedo/normal.
- Tangent-space attributes are present in streams (`Tangent0`, `BiNormal0`), confirming tangent-space normal mapping.
- No vertex-color usage observed in the inspected `labsCrystal` samples.

**Texture keys observed (examples from assets):**
- `diffuseMap`: e.g., `cryos_stalactite_D`, `Nocturna2_Crystal_D`
- `normalMap`: e.g., `Cryos_Snow_cliff_1_n`, `Nocturna_crystal_N` (name pattern)
- `envMap`: e.g., `Cryos_ice_cubemap_2`, `Nocturna2_crystal_cubemap_2`

**Streams (mapping & attributes) observed:**
- `Position = position`
- `UV0 = uv:map1`
- `Normal = normal`
- `Tangent0 = tangent:map1`
- `BiNormal0 = binormal:map1`

**Importer guidance (safe & conservative):**
- Implement as a `labsGeneric`-style stack with **albedo + normal** and add **envMap** as reflection input, just like `labsChrome`.
- Use **sRGB** for albedo and **Non-Color** for normal.
- Keep UV selection on **UV0** and wire a Mapping node if `tileuv`/`offsetuv` streams appear (none were required in the samples, but support should remain consistent with other materials).
- Since we didn’t find vertex-color or extra numeric reflection/roughness controls in the inspected samples, prefer stable defaults for Specular/Roughness and avoid guessing parameters that aren’t present.

**What we are *not* claiming yet:**
- No evidence of refraction/IOR or transmission controls in the parsed materials.
- No evidence (in these samples) of emissive/glow specific to `labsCrystal`.
- If future files show additional streams (e.g., gloss/roughness multipliers), we’ll document those explicitly here.


---

### labsCrystalVertColor
TBD

---

### labsCutout
TBD

---

### labsFlora
TBD

---

### labsFloraBlend
TBD

---

### labsFloraVertColor
TBD

---

### labsFloraVertColor2
TBD

---

### labsGeneric
**What we know (confirmed)**  
- Uses a single base/albedo and optional normal map.  
- UVs: uses the lowest-indexed UV set present in the mesh (typically `UV0`).  
- Tiling/offset is read from material “streams”: `tileuv`, `offsetuv`.  
- Normal strength, specular and emission are driven by these stream keys (when present):  
  - `normallevel` → Normal Map “Strength”  
  - `reflectlevel` → Principled “Specular” (clamped 0..1)  
  - `emissivelevel` / `glowlevel` (max of the two) × `difflevel` → Principled “Emission Strength`  
  - `difflevel` modulates emission as above.  
- Texture keys we currently resolve as “Base Color”:  
  `diffusemap`, `albedomap`, `basecolormap`, `albedo`, `basecolor`, `colormap`, `color`, `diffuse`  
- Texture keys we resolve as “Normal”:  
  `normalmap`, `bumpmap`, `normal`  
- File lookup supports either explicit names (stems) or hashed names (`value_hash`), with `.dds/.png/.tga/.jpg/.jpeg/.tif/.exr` fallbacks.

**Pipeline (Blender)**  
- Principled BSDF for shading.  
- One Mapping node wired to a UV Map node; `tileuv/offsetuv` applied there.  
- Base Color comes from the albedo texture in sRGB.  
- Normal Map node (Non-Color) drives Principled “Normal”.  
- Emission Strength is set from streams (as noted).  
- Blend/shadow method left **Opaque** unless the source type proves otherwise (pending for Cutout/Blend families).

---

### labsGenericVertColors
**What we know (confirmed)**  
Same as `labsGeneric`, plus **per-vertex color** is available as an input. In our current importer stack:
- Vertex color is exposed via a Color Attribute/Vertex Color node (tries names like `Col`, `colorSet1`, `Color`, etc.).
- This channel is primarily used as a mask/dye input in the VertColor families; exact tint math varies per title, so for now we **expose the attribute** and leave usage to the node group or downstream blending (no forced multiplication into Base Color unless the material’s texture set demands it).

---

### labsId
TBD

---

### labsPuddle
TBD

---

### labsSimple
TBD

---

### labsSpaceDome
TBD

---

### labsSphereMaskedScroll
TBD

---

### labsSphereMaskedScrollAdditive
TBD

---

### labsSubMix
**What we know (confirmed)**  
Two-layer blend controlled by **Vertex Color R**:
- Inputs: `diffuseMap1/normalMap1` and `diffuseMap2/normalMap2` (any of the synonym keys listed under `labsGeneric` + numeric suffixes).  
- Mask: Vertex Color **R** channel (Color0.R).  
- UV: first available layer (e.g., `UV0`), with `tileuv/offsetuv` applied to both layers.

**Normals**  
- Layer normals are **combined**, not linearly lerped: we use a tangent-space RNM-combine (Reoriented Normal Mapping) and then lerp between “accumulated” and “combined” by the same R mask. This avoids shading errors at blend seams.

**Result**  
- Base Color = mix(Color1, Color2, R).  
- Normal = RNM( N1, N2 ), then mix by R.  
- All color textures use sRGB; normal textures use Non-Color.

---

### labsSunbeam
TBD

---

### labsSuperMix
**What we know (confirmed)**  
Up to **four** layers blended by **Vertex Color RGB** (Color0):
- Inputs: `diffuseMap1..4`, `normalMap1..4` (same key synonyms as above with numeric suffixes).  
- Masks:  
  - R blends Layer2 over Layer1  
  - G blends Layer3 over the result  
  - B blends Layer4 over the result  
- UV and mapping: single UV set (e.g., `UV0`) shared by all layers, with `tileuv/offsetuv` applied uniformly.

**Normals**  
- Layer normals are composed iteratively using RNM (Reoriented Normal Mapping), then each RNM step is gated by the corresponding mask channel (R, then G, then B). This preserves detail and avoids energy loss.

**Vertex Color**  
- Must exist; we currently read from a color attribute named like `Col`/`colorSet1`. If missing, all masks default to 0 (only Layer1 remains).

**Alpha**  
- If later we confirm an explicit alpha texture or stream mask, it can drive Principled Alpha and/or final mix. As of now, **only Color0 RGB masking is confirmed**.

---

### labsTech
TBD

---

### labsTechVertColor
TBD

---

### labsUnlit
**What we know (current behavior)**  
- Imported through the same Principled path as `labsGeneric`.  
- Emission is driven by `emissivelevel/glowlevel` (times `difflevel`).  
- True “unlit” behavior in Blender often maps to pure Emission; we may switch to Emission-only later if we confirm this type’s intent.

---

### labsUnlitBlend
TBD

---

### labsUnlitBlendCulled
TBD

---

### labsUnlitMaskedScroll
TBD

---

### labsUnlitMaskedScrollAdditive
TBD

---

### labsUnlitMaskedScrollVertColorAdditive
TBD

---

### labsUnlitScroll
TBD

---

### labsUnlitScrollSolid
TBD

---

### labsVolumeFog
TBD

---

