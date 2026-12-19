# 3D Pixel Art in Godot (t3ssel8r Style)

Notes on the video **"Recreating t3ssel8r style 3D pixel art in Godot"** by Dylearn
(<https://www.youtube.com/watch?v=g1vH3HeePco>). It shows how to combine Godot and Blender
to get the stylized 3D pixel art look made popular by the developer t3ssel8r.

**Sources.** The lesson outline and timestamps come from a summary of the video that was
pasted into the conversation. The video page itself couldn't be opened from here. The
background notes, caveats and code sketches marked **(added)** come from community sources
listed at the end. They are not the video's own code. Shader code is written for Godot 4.x;
check it against your version, because screen-texture and depth details have changed
between releases.

---

## 0. The idea in one paragraph

Render a real 3D scene at a very low resolution (640×360) with an **orthographic** camera,
then upscale it with no filtering, so each screen pixel becomes a chunky "art pixel". Make
the result look hand-drawn rather than just low-res by:
1. quantizing lighting into a few flat bands,
2. drawing one-pixel outlines and edge highlights from the depth and normal buffers, and
3. using low-poly, faceted models and billboarded grass that is shaded flat per blade.

---

## 1. Core scene and camera setup in Godot

### Scene structure [00:46]

```
Main (Node3D)
├── SubViewportContainer        # stretch = true, texture_filter = Nearest
│   └── SubViewport             # size 640×360, the game renders here
│       ├── WorldEnvironment
│       ├── DirectionalLight3D  # the sun
│       ├── Level geometry / props / grass
│       └── CameraRig (Node3D)  # follows an invisible player controller
│           └── Camera3D
└── (UI at full resolution, outside the SubViewport)
```

- The game is drawn into a **SubViewport**, not the main window. This lets you choose the
  render resolution yourself and scale the result up as one image.
- **(added)** Put the SubViewport in a `SubViewportContainer` with `stretch` on and the
  container's `texture_filter` set to **Nearest**, or the upscale blurs. Keeping UI outside
  the SubViewport lets text stay crisp at full resolution.

### Camera rig [00:56]

- A `Node3D` rig follows an **invisible player controller**, so you can move around the scene
  while testing.
- Tilt the camera's **X rotation to -30°** for a classic three-quarter top-down view.
- Allow the rig to **rotate only around the Y axis**. Pitch stays fixed, so the pixel grid and
  shading stay consistent.

### Orthographic projection [01:17]

- Switch `Camera3D.projection` from **Perspective** to **Orthogonal** (Godot's name for
  orthographic).
- In orthographic projection the view volume is a box: the near and far clipping planes are
  the same size. An object takes the same number of pixels on screen no matter how far away
  it is, so pixel-sized details don't warp or shimmer as the depth changes.
- **Correction from the video's comments:** the narration gets the perspective frustum
  backwards. In **perspective** projection the *far* plane is *larger* than the near plane.
  The frustum is a truncated pyramid that widens with distance, and squashing it into the
  screen is why distant objects look smaller.
- **(added)** With an orthographic camera, `Camera3D.size` is the height of the view in world
  units. The size of one art pixel in world units is `size / 360`. Knowing that number helps
  you scale models, outline thresholds and camera snapping to the pixel grid.

---

## 2. Chunky pixel resolution [02:17]

- Set the SubViewport to **640 × 360**. It is exactly 1/3 of 1920×1080 and 1/2 of 1280×720,
  so it scales up by whole numbers.
- Do this **before** adding the shading tricks. Thresholds such as outline width and edge
  sensitivity are tuned in pixels, so the final resolution has to be fixed first.
- **(added)** Use **integer scaling** for the final upscale (letterbox if needed) so every
  art pixel is the same size on screen.
- **(added, related t3ssel8r technique not in the summary): camera snapping.** When a
  low-res ortho camera moves smoothly, static objects "swim" because their edges land on
  different pixels each frame. The common fix is to snap the camera's position to the
  world-space pixel grid (in the camera's local axes), then shift the upscaled image by the
  leftover sub-pixel offset so the motion still looks smooth. This only works cleanly with
  an orthographic camera.

---

## 3. Shaders: stepped lighting and edge highlights

### Stepped (toon) lighting [02:37]

- Clamp lighting into a few **discrete bands**, so surfaces read like a limited pixel art
  palette instead of smooth gradients.
- In Godot this goes in a custom `light()` function in the spatial shader.

**(added) Sketch:**

```glsl
shader_type spatial;

uniform int light_bands : hint_range(1, 8) = 3;
uniform float shadow_floor : hint_range(0.0, 1.0) = 0.15; // keeps shadows from going black

void light() {
    // Lambert term times light attenuation (distance falloff and shadows).
    float lit = clamp(dot(NORMAL, LIGHT), 0.0, 1.0) * ATTENUATION;

    // Quantize into bands.
    float bands = float(light_bands);
    float stepped = floor(lit * bands + 0.5) / bands;

    DIFFUSE_LIGHT += mix(shadow_floor, 1.0, stepped) * LIGHT_COLOR;
}
```

- Because shadows feed into `ATTENUATION`, they are quantized together with the lighting,
  which keeps shadow edges hard.
- For more control, use a gradient/ramp texture instead of `floor()`: sample it with `lit`
  as the UV, and you can hand-pick each band's color (for example cooler shadows).

### Two-part edge highlights

The edge pass samples each pixel's four direct neighbors (up, down, left, right). Using only
those four keeps every line exactly **one pixel** thick.

**Outer edges, from depth [03:17]**
- Compare the pixel's **depth** with its neighbors. If the difference is over a threshold,
  the pixel is on a silhouette edge, so blend in the edge color.
- **(added)** Only mark the pixel on the *nearer* side of the depth jump. Otherwise lines get
  doubled, with one pixel on each side of the edge.
- **(added)** Godot's depth texture isn't linear: convert it to view-space depth before
  comparing. If distant objects get false outlines, divide the difference by the pixel's own
  depth to make the threshold relative.

**Inner edges, from normals [03:34]**
- Silhouettes miss creases, such as the corner where two faces of a rock meet. For those,
  compare **surface normals** with the neighbors. When the **dot product** between two normals
  falls below a threshold, they point in different directions, which means a corner, so apply
  the highlight.
- **(added)** t3ssel8r-style highlights appear only on **convex** edges (corners that stick
  out). A common trick is to weight the normal difference by a fixed bias direction and also
  require that the neighbor isn't farther away in depth, which removes most concave hits.

**Lighting-aware edges [04:05]**
- Scale the edge color by the **lighting attenuation** at that pixel. Edges on the lit side
  become brighter highlights. Edges in shadow become darker lines. This way they fit the
  scene's mood instead of being one flat color everywhere.

**(added) Sketch of the edge logic:**

```glsl
shader_type spatial;
render_mode unshaded;

uniform sampler2D depth_tex : hint_depth_texture, filter_nearest, repeat_disable;
uniform sampler2D normal_tex : hint_normal_roughness_texture, filter_nearest, repeat_disable;
uniform sampler2D screen_tex : hint_screen_texture, filter_nearest, repeat_disable;

uniform float depth_threshold = 0.05;
uniform float normal_threshold = 0.6;   // compared against 1 - dot(n, n_neighbor)
uniform float outline_darken = 0.5;
uniform float highlight_brighten = 1.6;

float linear_depth(vec2 uv, mat4 inv_proj) {
    float d = texture(depth_tex, uv).r;
    // Godot 4.3+ uses reversed Z with depth in [0, 1].
    vec4 view = inv_proj * vec4(uv * 2.0 - 1.0, d, 1.0);
    return -view.z / view.w;
}

vec3 view_normal(vec2 uv) {
    return normalize(texture(normal_tex, uv).xyz * 2.0 - 1.0);
}

void fragment() {
    vec2 px = 1.0 / VIEWPORT_SIZE;
    vec2 offsets[4] = { vec2(0, -px.y), vec2(0, px.y), vec2(-px.x, 0), vec2(px.x, 0) };

    float d = linear_depth(SCREEN_UV, INV_PROJECTION_MATRIX);
    vec3 n = view_normal(SCREEN_UV);

    float depth_edge = 0.0;
    float normal_edge = 0.0;
    for (int i = 0; i < 4; i++) {
        vec2 uv = SCREEN_UV + offsets[i];
        float dn = linear_depth(uv, INV_PROJECTION_MATRIX);
        // Outer edge: a neighbor is noticeably farther away, so this pixel is the near side.
        depth_edge += step(depth_threshold, (dn - d) / d);
        // Inner edge: normals disagree and the neighbor isn't behind us.
        float diff = 1.0 - dot(n, view_normal(uv));
        normal_edge += step(normal_threshold, diff) * step(dn - d, depth_threshold);
    }

    vec3 col = texture(screen_tex, SCREEN_UV).rgb;
    if (depth_edge > 0.0) {
        col *= outline_darken;
    } else if (normal_edge > 0.0) {
        col *= highlight_brighten;
    }
    ALBEDO = col;
}
```

- Use this either as a full-screen post-process (a quad mesh in front of the camera) or as a
  `next_pass` material on objects. The ready-made **"3D Pixel art outline & highlight"**
  shader on GodotShaders works both ways and is a good starting point.
- In this sketch the "lighting-aware" step is simply that it multiplies the already lit
  screen color, so highlights on lit faces end up brighter than those in shadow. The video
  goes further and modulates by attenuation directly.
- `hint_normal_roughness_texture` only exists in the **Forward+** renderer. The normal-based
  half won't work in Mobile/Compatibility (which includes web builds).

---

## 4. Procedural stylized models in Blender

### Rocks [04:31]

Build the whole rock from a modifier stack, so a new rock is just a new seed:

| Step | Modifier | Purpose |
|------|----------|---------|
| 1 | Start from a **cube** | Simple base shape |
| 2 | **Subdivision Surface** | Rounds the cube into a blob |
| 3 | **Remesh** | Even, uniform topology for the next step |
| 4 | **Displace** with a **noise texture** | Lumpy, organic rock shape |
| 5 | **Decimate**, *Planar* mode, tuned angle | Merges near-flat areas into big flat facets, for the faceted "pixel art" look |
| 6 | **Triangulate** | Fixes how faces are split, so lighting looks the same after import |

- **(added)** The Decimate angle controls the style: a larger angle gives fewer, bigger facets.
  Big flat faces work well with stepped lighting, because each face lands in a single band
  and normal-based edges outline every facet.
- **(added)** Triangulate before export so Blender, not the importer, decides how quads are
  split. Otherwise the shading on a non-planar quad can differ between the two programs.

### Pillars and monuments [05:08]

- Reuse the same modifier stack on different base shapes.
- Swap the noise type, for example to cellular/**Voronoi**-style patterns, to suggest bricks,
  carved stone or wear.
- Export as **glTF** (`.glb`/`.gltf`) with modifiers applied, and import into Godot.

---

## 5. Grass with MultiMesh and custom shaders

### Scattering [05:44]

- Use a `MultiMeshInstance3D` to draw thousands of small **quads** across the ground in a
  single draw call.
- **(added)** Scatter them in Godot with the MultiMesh "Populate Surface" tool, or with a
  script that samples points on the ground mesh.

### Billboards and palette [05:56]

- Rotate each quad to **face the camera** (a billboard) in the vertex shader.
- Use a small grass/leaf sprite as the albedo, with alpha scissor (no blending), and match
  its colors to the **floor's palette** so the grass blends into the ground.

### Uniform per-blade lighting [06:14]

- Light each grass blade as **one flat color**, based on the lighting at its **origin**,
  instead of letting light vary across every pixel of the quad. This keeps each blade looking
  like a single drawn tuft.
- The creator **recompiled Godot** to expose vertex data in the fragment shader.
- **Note from the comments:** you can usually do this without an engine change by passing
  the instance origin from `vertex()` to `fragment()`/`light()` through a shader **`varying`**.
- **(added) Nuance:** a constant normal (for example, the ground normal) already makes the
  N·L term the same over the whole blade. Shadow attenuation is still computed per pixel,
  though, so a shadow edge can still cut across a blade. That's the part that's hard to fix
  without engine changes.

### Wind and variation [06:32]

- Add a small **random rotation** driven by noise sampled at the blade's **world position**
  (plus `TIME`). Neighboring blades then sway together like gusts of wind.
- Vary **color and size** per instance so the field doesn't look tiled.

**(added) Sketch of the grass shader:**

```glsl
shader_type spatial;
render_mode cull_disabled;

uniform sampler2D grass_tex : source_color, filter_nearest;
uniform sampler2D wind_noise : filter_linear, repeat_enable;
uniform vec3 ground_normal = vec3(0.0, 1.0, 0.0);
uniform float wind_strength = 0.15;
uniform float wind_scale = 0.05;
uniform float wind_speed = 0.03;
uniform vec3 color_a : source_color = vec3(0.35, 0.55, 0.25);
uniform vec3 color_b : source_color = vec3(0.45, 0.65, 0.30);

varying vec3 blade_origin;

float hash(vec2 p) { return fract(sin(dot(p, vec2(12.9898, 78.233))) * 43758.5453); }

void vertex() {
    blade_origin = (MODEL_MATRIX * vec4(0.0, 0.0, 0.0, 1.0)).xyz;

    // Per-blade size variation.
    float h = hash(blade_origin.xz);
    VERTEX *= mix(0.8, 1.2, h);

    // Wind: tilt the top of the quad, driven by world-space noise.
    float wind = texture(wind_noise, blade_origin.xz * wind_scale + TIME * wind_speed).r - 0.5;
    VERTEX.x += wind * wind_strength * (1.0 - UV.y); // UV.y is 0 at the top, so the tip moves most

    // Y-axis billboard: face the camera but stay upright.
    MODELVIEW_MATRIX = VIEW_MATRIX * mat4(
        vec4(normalize(cross(vec3(0.0, 1.0, 0.0), INV_VIEW_MATRIX[2].xyz)), 0.0),
        vec4(0.0, 1.0, 0.0, 0.0),
        vec4(normalize(cross(INV_VIEW_MATRIX[0].xyz, vec3(0.0, 1.0, 0.0))), 0.0),
        MODEL_MATRIX[3]);
}

void fragment() {
    vec4 tex = texture(grass_tex, UV);
    if (tex.a < 0.5) { discard; }
    ALBEDO = tex.rgb * mix(color_a, color_b, hash(blade_origin.xz));
    // Flat lighting: every pixel of the blade uses the ground normal.
    NORMAL = (VIEW_MATRIX * vec4(ground_normal, 0.0)).xyz;
}
```

- Combine it with the stepped `light()` function from section 3, so grass gets the same bands
  as the ground under it.
- Exclude grass from the edge pass, or it will be outlined everywhere. Use a separate render
  layer, or set it apart in the normal/depth comparison.

---

## Quick checklist

- [ ] Game renders in a 640×360 SubViewport, upscaled with Nearest filtering and integer scaling
- [ ] Camera rig follows an invisible player, pitched -30° on X, rotating only around Y
- [ ] Camera set to Orthogonal; pixel size known (`size / 360`)
- [ ] Optional: camera position snapped to the pixel grid, with a sub-pixel offset for smooth motion
- [ ] Custom `light()` quantizes lighting into a few bands
- [ ] Depth edges (outlines) and normal edges (convex highlights), one pixel thick, 4-neighbor kernel
- [ ] Edge color scaled by lighting so it fits lit and shadowed areas
- [ ] Forward+ renderer (needed for the normal texture)
- [ ] Blender rocks: cube → Subdivision → Remesh → Displace (noise) → Decimate (planar) → Triangulate
- [ ] Pillars reuse the stack with Voronoi-style noise; exported as glTF
- [ ] Grass: MultiMesh quads, Y-billboarded, palette matched to the floor
- [ ] Grass lit flat per blade (origin passed via a `varying`, constant normal)
- [ ] World-space wind noise plus per-blade color and size variation

---

## Further reading (added)

- [3D Pixel art outline & highlight Shader (Post-processing/object)](https://godotshaders.com/shader/3d-pixel-art-outline-highlight-post-processing-shader/): Godot 4 depth and normal outline shader for this style
- [3D Pixel art outline & highlight Shader \[Perspective Camera\]](https://godotshaders.com/shader/3d-pixel-art-outline-highlight-shader-perspective-camera/): the same idea adapted for perspective cameras
- [David Holland: 3D pixel art rendering](https://davidholland.netlify.app/articles/3d-pixel-art-rendering): a write-up of a t3ssel8r-inspired Godot renderer (4-texel kernel, convex-only highlights)
- [Godot docs: Advanced post-processing](https://docs.godotengine.org/en/4.4/tutorials/shaders/advanced_postprocessing.html): reading and linearizing the depth texture
- [Godot forum: Subpixel snapping in a 3D pixel art game](https://godotforums.org/d/36180-subpixel-snapping-in-a-3d-pixel-art-game): camera snapping approach
- [Godot forum: Trying to replicate t3ssel8r grass shader](https://forum.godotengine.org/t/trying-to-replicate-t3ssel8r-grass-shader/123816)
- [Godot forum: Edge detection on overlapping meshes](https://forum.godotengine.org/t/edge-detection-on-overlapping-meshes/135049): a known artifact to watch for
