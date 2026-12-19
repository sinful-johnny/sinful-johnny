# Stylized 3D Water Shader for Pixel Art

Notes on building a layered water shader for a 3D pixel art game: a flat plane with depth
color, refraction, coarse waves, foam and planar reflections, all tuned so the water doesn't
break the pixel art look.

**Sources.** The core design choices and the five building blocks come from notes that were
pasted into the conversation; their original source (a video or article) wasn't named. The
background notes, caveats and code marked **(added)** come from the community sources listed
at the end and from standard graphics techniques. They are not the original author's code.
Code is written for **Godot 4.3+**, to match the other notes in this repo (see
[godot-3d-pixel-art-t3ssel8r-style.md](godot-3d-pixel-art-t3ssel8r-style.md) for the camera,
resolution and outline setup this builds on). The ideas carry over to Unity or Unreal.

---

## 0. The idea in one paragraph

Don't simulate water. Draw **one flat plane** and fake everything else in its shader as a
stack of cheap layers: the scene behind the water at the bottom, then a depth-based color
gradient, then shoreline foam, then scrolling detail, then procedural surface foam, then
reflections on top. Each layer is a texture or a blend weight, so the same shader can be
re-tuned from a stormy sea to a tropical lagoon. Every continuous effect (gradients,
distortion, reflections) is then forced back onto the pixel grid and palette so it matches
the rest of the art.

---

## 1. Core design choices

### Planar over volumetric
- Full 3D or volumetric fluid simulation is usually overkill. Only use it if gameplay really
  needs it (for example, water that floods, flows or splashes in a physical way).
- A simple plane is cheap, easy to place, and gives you a base to layer effects on.
- **(added)** A plane also makes the later steps simpler: depth is just "ground height below
  the plane", and a planar reflection is exact for a flat surface.

### Layering for versatility
Think of the shader as a stack, bottom to top:

| Layer | What it does | Main controls |
|-------|--------------|---------------|
| 1. Scene color | What's behind the water, optionally distorted (refraction) | Distortion strength |
| 2. Depth gradient ("watercolor") | Shallow → deep color, fakes absorption | Shallow/deep colors, max depth |
| 3. Shoreline foam | Thin line where water meets ground | Width, break noise |
| 4. Scrolling detail | Animated noise textures for movement | Textures, scale, scroll speed |
| 5. Surface foam | Procedural whitecaps from noise thresholds | Threshold, foam color |
| 6. Reflections | Planar reflection, blended by viewing angle | Strength, fresnel power |

- Swapping textures and blend weights changes the mood without changing the shader. See the
  preset table in section 4.

### Respecting the pixel aesthetic
- Continuous effects such as depth gradients, distortion and reflections produce smooth
  values. Left alone, they create soft gradients and sub-pixel detail that clash with
  hand-placed pixels.
- They have to stay compatible with **quantization, outlines, palette limits and the low
  render resolution**. Section 3 lists the concrete steps.

---

## 2. Shader building blocks

### 2.1 Depth and color absorption
- Use the **depth texture** to find how far the ground is below the water at each pixel.
- Turn that into a **depth fade** value: **0 at the surface, 1 at max depth**.
- **Lerp** between a **shallow color** and a **deep color** by the depth fade. This fakes light
  being absorbed and scattered as it travels through more water.
- **(added)** Also lerp the **opacity**: shallow water lets the ground show through, deep water
  hides it. That one change does most of the "you can see the bottom near the shore" work.
- **(added)** Measure depth **vertically in world space** (water height minus ground height)
  rather than along the view ray. Vertical depth doesn't change when the camera rotates, so
  the color bands stay stable.

### 2.2 Refraction via noise
- Don't model tiny ripples in geometry. Instead, **offset the UV used to sample the scene
  color** behind the water with an **animated noise texture**.
- **Multiply the offset by the depth fade.** Near the edge (fade ≈ 0) the distortion is almost
  zero, so the shoreline stays clean. Deeper objects get distorted more, which reads as
  "looking through more water".
- **(added) Known artifact:** an offset UV can land on an object that is *in front of* the
  water (a rock sticking out, the player), so that object gets smeared into the water. Fix it
  by checking the depth at the offset UV: if that point is closer to the camera than the water
  surface, fall back to the unshifted UV.

### 2.3 Coarse vertex displacement
- Skip fine geometry distortion. **Subdivide the plane coarsely** and move vertices in the
  vertex shader for slow, broad motion.
- **Multiply two perpendicular sine waves**: one running along X, and the same wave rotated
  90° around the Y axis, so it runs along Z. The product makes a grid of bumps that rise and
  fall, an "ebb and flow" motion, for very little cost.
- **(added)** The fine detail comes from the noise layers (2.2, 2.4), not from vertices, so a
  plane with only a few subdivisions per world unit is enough. Keep the wave amplitude around
  one or two art pixels; big waves make the hard pixel edges of foam and the shore line jitter.
- **(added)** If you want lighting or fresnel to react to the waves, compute the normal from
  the wave's derivatives (see the code). Otherwise the plane keeps its flat normal.

### 2.4 Shoreline and surface foam
- **Shoreline:** compare the **ground depth** with the **water surface depth**. Where the
  difference is very small, the water is touching something: mask that as foam.
  - Keep it simple: about **one pixel thick**.
  - Give it **natural breaks** so it isn't a perfect outline around every object.
- **Surface foam:** layer **animated noise thresholds** on top. Wherever the noise is above a
  cutoff, draw foam. As the noise scrolls, these whitecaps appear, drift and disappear.
- **(added)** Use `step()` (a hard cutoff), not `smoothstep()`. A hard cutoff gives clean,
  pixel-shaped foam blobs with no soft fringe.
- **(added)** To get the breaks in the shoreline, multiply the shoreline mask by a second
  thresholded noise. Adding two noise textures that scroll in different directions before the
  threshold makes surface foam shapes change instead of just sliding.

### 2.5 Planar reflections
Options and their compromises:

| Technique | Problem |
|-----------|---------|
| Screen-space reflections (SSR) | Can only reflect what's already on screen; reflections vanish at screen edges and behind objects |
| Cubemap / reflection probe | Blurry and not position-accurate; wrong for nearby objects |
| Ray-traced reflections | Accurate but expensive, and poor hardware support |
| **Planar reflection camera** | Renders the scene a second time, but is exact for a flat surface |

- Use a **secondary reflection camera** that mirrors the main camera **across the water's plane
  equation** with a **reflection matrix**.
- Render it into a **render texture**, then sample that texture in the water shader using the
  **screen position** of each water pixel.
- **Blend by viewing angle** (a fresnel term): more reflection at grazing angles, less when
  looking straight down.
- Handle **alignment**: everything below the water must be clipped out of the reflection, or
  the underwater ground shows up in it. The standard fix is an **oblique projection**, which
  replaces the reflection camera's near plane with the water plane.

**(added) The reflection matrix.** For a plane `a·x + b·y + c·z + d = 0` with a unit normal
`n = (a, b, c)`, reflecting a point `p` gives `p' = p − 2(n·p + d)·n`. As a 4×4 matrix:

```
| 1−2a²   −2ab   −2ac   −2ad |
| −2ab   1−2b²   −2bc   −2bd |
| −2ac   −2bc   1−2c²   −2cd |
|   0      0      0      1   |
```

For horizontal water at height `h` (`n = (0, 1, 0)`, `d = −h`) this reduces to
`y' = 2h − y`. Mirror the camera's position and its forward and up vectors with it.

**(added) Engine note.** A true reflection matrix flips handedness (determinant −1). Godot's
`Camera3D` needs a normal rotation, so the usual approach is to rebuild the camera from the
mirrored position, forward and up vectors with `looking_at`. The image then comes out mirrored
left to right, so the water shader samples it with `1.0 − SCREEN_UV.x`.

**(added) Viewing angle with an orthographic camera.** With an orthographic camera the view
direction is the same for every pixel, so a fresnel term on a flat plane is a single constant.
It only varies where the wave normals tilt the surface. In practice, use a fixed
`reflection_strength` plus a small fresnel boost from the waves.

---

## 3. Keeping it pixel-art friendly (added)

- **Band the depth gradient.** Quantize the depth fade with `floor(fade * bands) / bands` so
  the water steps through 3–5 flat tones instead of a smooth ramp. For softer transitions,
  add an ordered (Bayer) dither before the `floor`.
- **Shift refraction by whole pixels.** Round the UV offset to the pixel grid:
  `round(offset * VIEWPORT_SIZE) / VIEWPORT_SIZE`. The scene behind then moves in clean
  one-pixel steps.
- **Sample everything with nearest filtering.** Screen texture, depth texture and reflection
  texture should all use `filter_nearest`. Render the reflection viewport at the **same low
  resolution** as the game (for example 640×360), or lower for a deliberately chunky reflection.
- **Size foam in art pixels.** With an orthographic camera one art pixel is `camera.size / 360`
  world units at 640×360. Use that value for the shoreline width and wave amplitude.
- **Snap noise to the grid.** Sample the noise at world positions snapped to the art-pixel
  grid. With a snapped camera, foam then stays stable instead of shimmering when the camera
  moves.
- **Limit the palette.** Pick shallow, deep and foam colors from the game palette. If the
  blends produce off-palette colors, snap the final color to the nearest palette entry with a
  small lookup texture.
- **Decide how outlines treat water.** Transparent materials don't write to Godot's depth and
  normal textures, so an outline post-process sees the ground *under* the water. Underwater
  rocks get outlined through the surface. That can look nice in shallow water. If you don't
  want it, fade the outline by the water's depth fade, or draw outlines before the water.
- **Keep the water out of its own reflection.** Put the water mesh on its own render layer and
  remove that layer from the reflection camera's `cull_mask`.

---

## 4. Presets: same shader, different water (added)

| Parameter | Stormy sea | Tropical lagoon | Murky swamp |
|-----------|-----------|-----------------|-------------|
| Shallow color | Slate grey-blue | Bright turquoise | Olive green |
| Deep color | Near-black navy | Saturated blue | Dark brown-green |
| Max depth | Short (gets dark fast) | Long (clear water) | Very short |
| Shallow opacity | High | Low (see the sand) | High |
| Refraction strength | Medium | Low | Very low |
| Wave amplitude / speed | High / fast | Low / slow | Almost none |
| Surface foam cutoff | Low (lots of whitecaps) | High (rare foam) | Off |
| Reflection strength | Low | Medium | High (still, dark water mirrors well) |

---

## 5. Implementation sketch for Godot 4 (added)

### Scene setup

```
SubViewport (640×360, the game)          # from the t3ssel8r notes
├── Camera3D (main, orthographic)
├── Water (MeshInstance3D, PlaneMesh)    # render layer 2 only
│   └── ReflectionRig (Node3D, script below)
│       └── ReflectionViewport (SubViewport, 640×360)
│           └── ReflectionCamera (Camera3D, cull_mask excludes layer 2)
└── Level geometry …
```

- Give the `PlaneMesh` a low `subdivide_width` / `subdivide_depth` (coarse waves only).
- A `SubViewport` without `own_world_3d` renders the same `World3D` as its parent, so the
  reflection camera sees the same scene.
- The shader below assumes the water plane is **not rotated or scaled**.

### Water shader

```glsl
shader_type spatial;
render_mode unshaded, cull_back, depth_draw_opaque;

uniform sampler2D depth_tex : hint_depth_texture, filter_nearest, repeat_disable;
uniform sampler2D screen_tex : hint_screen_texture, filter_nearest, repeat_disable;
uniform sampler2D reflection_tex : filter_nearest, repeat_disable; // set from script
uniform sampler2D noise_tex : filter_linear, repeat_enable;        // seamless NoiseTexture2D

// Depth and color
uniform vec3 shallow_color : source_color = vec3(0.30, 0.75, 0.80);
uniform vec3 deep_color : source_color = vec3(0.05, 0.20, 0.40);
uniform float max_depth = 3.0;
uniform float shallow_opacity : hint_range(0.0, 1.0) = 0.35;
uniform int depth_bands : hint_range(0, 8) = 4; // 0 = smooth

// Refraction and scrolling detail
uniform float refraction_strength = 0.02;
uniform float noise_scale = 0.15;
uniform vec2 noise_scroll = vec2(0.02, 0.01);
uniform float art_pixel = 0.05; // world size of one art pixel (camera.size / 360)

// Waves
uniform float wave_amp = 0.06;
uniform float wave_freq = 0.6;
uniform float wave_speed = 1.2;

// Foam
uniform vec3 foam_color : source_color = vec3(0.95, 0.98, 1.0);
uniform float shore_foam_width = 0.05; // about one art pixel
uniform float shore_break = 0.4;       // higher = more gaps in the shoreline
uniform float surface_foam_cutoff = 0.72;

// Reflection
uniform float reflection_strength : hint_range(0.0, 1.0) = 0.3;
uniform float fresnel_power = 5.0;

varying vec3 world_pos;

void vertex() {
    world_pos = (MODEL_MATRIX * vec4(VERTEX, 1.0)).xyz;

    // Two perpendicular sine waves, multiplied.
    float t = TIME * wave_speed;
    float a = world_pos.x * wave_freq + t;
    float b = world_pos.z * wave_freq + t * 0.8;
    float h = wave_amp * sin(a) * sin(b);
    VERTEX.y += h;
    world_pos.y += h;

    // Normal from the wave's partial derivatives.
    float dhdx = wave_amp * wave_freq * cos(a) * sin(b);
    float dhdz = wave_amp * wave_freq * sin(a) * cos(b);
    NORMAL = normalize(vec3(-dhdx, 1.0, -dhdz));
}

// View-space position of the opaque scene at a screen UV (Godot 4.3+ reverse-Z, Forward+/Mobile).
vec3 scene_view_pos(vec2 uv, mat4 inv_proj) {
    float d = texture(depth_tex, uv).r;
    vec4 v = inv_proj * vec4(uv * 2.0 - 1.0, d, 1.0);
    return v.xyz / v.w;
}

void fragment() {
    // --- 1. Depth fade (vertical, world space) ---
    vec3 ground_view = scene_view_pos(SCREEN_UV, INV_PROJECTION_MATRIX);
    vec3 ground_world = (INV_VIEW_MATRIX * vec4(ground_view, 1.0)).xyz;
    float water_depth = max(world_pos.y - ground_world.y, 0.0);
    float fade = clamp(water_depth / max_depth, 0.0, 1.0);
    if (depth_bands > 0) {
        fade = floor(fade * float(depth_bands)) / float(depth_bands);
    }

    // Noise sampled on the art-pixel grid so it stays stable as the camera moves.
    vec2 p = floor(world_pos.xz / art_pixel) * art_pixel;
    float n1 = texture(noise_tex, p * noise_scale + TIME * noise_scroll).r;
    float n2 = texture(noise_tex, p * noise_scale * 1.7 - TIME * noise_scroll * 1.3).r;

    // --- 2. Refraction, scaled by depth and snapped to whole pixels ---
    vec2 offset = (vec2(n1, n2) - 0.5) * refraction_strength * fade;
    offset = round(offset * VIEWPORT_SIZE) / VIEWPORT_SIZE;
    vec2 refr_uv = SCREEN_UV + offset;
    // Don't pull in objects that are in front of the water (view space: -Z is forward).
    if (scene_view_pos(refr_uv, INV_PROJECTION_MATRIX).z > VERTEX.z) {
        refr_uv = SCREEN_UV;
    }
    vec3 behind = texture(screen_tex, refr_uv).rgb;

    // --- Color: watercolor gradient over the scene ---
    vec3 water = mix(shallow_color, deep_color, fade);
    vec3 col = mix(behind, water, mix(shallow_opacity, 1.0, fade));

    // --- 3. Reflection (mirrored camera, so flip X) ---
    vec2 refl_uv = vec2(1.0 - SCREEN_UV.x, SCREEN_UV.y) + offset * 0.5;
    vec3 refl = texture(reflection_tex, refl_uv).rgb;
    float fresnel = pow(1.0 - clamp(dot(NORMAL, VIEW), 0.0, 1.0), fresnel_power);
    col = mix(col, refl, clamp(reflection_strength + fresnel, 0.0, 1.0));

    // --- 4. Foam: shoreline (with breaks) and surface whitecaps ---
    float shore = step(water_depth, shore_foam_width) * step(shore_break, n2);
    float caps = step(surface_foam_cutoff, (n1 + n2) * 0.5);
    col = mix(col, foam_color, max(shore, caps));

    ALBEDO = col;
    ALPHA = 1.0; // writing ALPHA puts the water in the transparent pass, after the screen copy
}
```

Notes on the shader:
- `unshaded` avoids lighting the scene color a second time. To make the water react to the
  sun, multiply `water` by your stepped light value instead.
- Writing `ALPHA` is what makes `hint_screen_texture` work: transparent materials are drawn
  after Godot copies the opaque scene to the screen texture.
- In the **Compatibility** renderer, depth is in `[-1, 1]`, so use `d * 2.0 - 1.0` in
  `scene_view_pos`. Shaders from Godot 4.2 or earlier assume the old depth direction and
  need updating for reverse-Z.

### Reflection camera script

```gdscript
extends Node3D
## Mirrors the main camera across a horizontal water plane every frame.

@export var main_camera: Camera3D
@export var water: MeshInstance3D

@onready var viewport: SubViewport = $ReflectionViewport
@onready var reflect_cam: Camera3D = $ReflectionViewport/ReflectionCamera

func _ready() -> void:
    var mat := water.get_active_material(0) as ShaderMaterial
    mat.set_shader_parameter("reflection_tex", viewport.get_texture())

func _process(_delta: float) -> void:
    var h := water.global_position.y
    var t := main_camera.global_transform
    var fwd := -t.basis.z
    var up := t.basis.y

    # Reflect across the plane y = h:  y' = 2h - y  (directions just flip y).
    var r_pos := Vector3(t.origin.x, 2.0 * h - t.origin.y, t.origin.z)
    var r_fwd := Vector3(fwd.x, -fwd.y, fwd.z)
    var r_up := Vector3(up.x, -up.y, up.z)
    reflect_cam.global_transform = Transform3D(Basis.looking_at(r_fwd, r_up), r_pos)

    # Match the main camera's projection exactly.
    reflect_cam.projection = main_camera.projection
    reflect_cam.size = main_camera.size
    reflect_cam.fov = main_camera.fov
    reflect_cam.near = main_camera.near
    reflect_cam.far = main_camera.far
```

Keep the reflection `SubViewport` the same size as the game viewport, so reflection pixels
line up one-to-one with screen pixels.

### Clipping what's under the water

The reflection camera sits below the water looking up, so it also renders the underwater
ground and the undersides of objects, which then appear in the reflection.

- **Proper fix: oblique projection** (Lengyel). Replace the reflection camera's near plane
  with the water plane by modifying the projection matrix's third row. The method works for
  orthographic cameras too (see Aras Pranckevičius's note below).
- **Godot status:** stable Godot 4 doesn't let you assign an arbitrary projection matrix to a
  `Camera3D`. Changing the matrix from `get_camera_projection()` has no effect. A pull request
  from 2025 proposes exposing `RenderingServer.camera_set_custom()` for this; check whether
  your version includes it. Some developers patch the engine instead.
- **Workaround without engine changes:** clip in your own materials. Add a global shader
  uniform for the water height, and in the ground and prop shaders discard fragments that are
  below the water *when the camera is also below the water*. Only the mirrored camera is below
  the water in a top-down game, so the main view is unaffected:

```glsl
global uniform float water_height; // Project Settings → Shader Globals

void fragment() {
    vec3 wp = (INV_VIEW_MATRIX * vec4(VERTEX, 1.0)).xyz;
    if (CAMERA_POSITION_WORLD.y < water_height && wp.y < water_height) {
        discard;
    }
    // … normal material code …
}
```

  This only covers shaders you write, assumes a single water height, and breaks if the main
  camera can go underwater. `discard` also disables some depth optimizations for those
  materials.
- **Near-plane nudge:** moving the reflection camera's near plane helps a little for small
  mirrors, but fails for angled cameras and large planes. Don't rely on it.

---

## 6. Future extension: buoyancy and physics

The original notes mention tying the water into gameplay, such as **buoyancy and physics**.

**(added) How to start:**
- Write the wave function **once on the CPU** in exactly the same form as the vertex shader
  (`wave_amp * sin(x·freq + t) * sin(z·freq + 0.8t)`), so floating objects match what the
  player sees.
- Don't rely on the shader's `TIME` and the script's time staying in sync. Drive both from one
  value: set a global shader uniform (for example `water_time`) from a script every frame, and
  use it in place of `TIME`.
- For a floating `RigidBody3D`, sample the wave height at a few points on the hull (for
  example the four corners). At each point below the surface, apply an upward force
  proportional to how deep it is (`apply_force(Vector3.UP * k * depth, point_offset)`), plus
  some linear and angular damping. Using several points makes boats tilt with the waves.
- Reuse the depth-fade idea for gameplay: the same "how deep is it here" value can decide
  wading speed, swim state, or where splashes spawn.

---

## Quick checklist

- [ ] One flat, coarsely subdivided plane; no fluid simulation
- [ ] Depth fade (0 at the surface → 1 at max depth) from the depth texture, measured vertically
- [ ] Shallow → deep color and opacity lerped by depth fade; banded for pixel art
- [ ] Refraction: animated noise UV offset × depth fade, snapped to whole pixels
- [ ] Refraction offset rejected where it lands on objects in front of the water
- [ ] Vertex waves: two perpendicular sines multiplied, amplitude about 1–2 art pixels
- [ ] Shoreline foam about 1 pixel wide where ground depth ≈ surface depth, with noise breaks
- [ ] Surface foam from hard noise thresholds (`step`, not `smoothstep`)
- [ ] Planar reflection camera mirrored across the plane, rendered at the game's resolution
- [ ] Reflection sampled at screen position (X flipped in Godot), blended by fresnel/strength
- [ ] Underwater geometry clipped from the reflection (oblique projection or shader discard)
- [ ] Water excluded from its own reflection (render layer / cull mask)
- [ ] Colors from the game palette; outlines through the water handled on purpose
- [ ] Later: shared wave function and time for buoyancy

---

## Further reading (added)

- [Alexander Ameye: Stylized water shader](https://ameye.dev/notes/stylized-water-shader/): a thorough Unity URP walkthrough of depth color, foam, refraction, reflections and waves
- [David Holland: 3D pixel art rendering](https://www.davidhol.land/articles/3d-pixel-art-rendering/): a Godot pixel art renderer whose author chose planar reflections over SSR and had to patch Godot for a custom camera projection (couldn't be opened from here; described from search results)
- [Aras Pranckevičius: Oblique near-plane clipping with orthographic camera](https://aras-p.info/texts/obliqueortho.html): the oblique projection trick for ortho cameras
- [Mistwork: Unity shaders, toon water](https://mistwork.wordpress.com/2020/12/23/unity-shaders-toon-water/): vertex displacement, fake refraction, selective planar reflection and animated foam
- [Godot Shaders: Pixel Art Water Shader](https://godotshaders.com/shader/pixel-art-water-shader/) and [Foam Edge Water Shader](https://godotshaders.com/shader/foam-edge-water-shader/): ready-made Godot starting points
- [Godot Shaders: Stylized Water with DepthFade](https://godotshaders.com/shader/stylized-water-with-depthfade/)
- [Godot blog: Introducing reverse Z](https://godotengine.org/article/introducing-reverse-z/): why depth code from before 4.3 needs updating
- [Godot forum: Water shader distorts objects in front](https://forum.godotengine.org/t/water-shader-distorts-objects-in-front-depth-issue-godot-4-6/136367): the refraction artifact from section 2.2
- [Godot forum: Custom/off-axis projection matrix](https://forum.godotengine.org/t/custom-off-axis-projection-matrix/58412): the current limits on custom camera projections
- [Godot forum: Frustum-culling objects in front of a plane for one camera](https://forum.godotengine.org/t/how-to-frustrum-call-objects-in-front-of-a-plane-for-a-single-camera3d/103353): clipping workarounds for reflection cameras
- [Godot Asset Library: PlanarReflector-CPP](https://godotengine.org/asset-library/asset/4102): a GDExtension planar reflection system for Godot 4.4+ (oblique clipping support not checked)
