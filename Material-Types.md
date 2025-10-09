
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
Status: TBD. We’ve seen a few occurrences, but there isn’t enough signal yet to document specific behavior or texture/stream usage beyond the common rules below.

---

### labsChrome
TBD

---

### labsChromeVertColor
TBD

---

### labsCrystal
TBD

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

