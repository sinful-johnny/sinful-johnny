# Smooth Pixel-Art Camera Movement: Grid Snapping, Sub-Texel Offset and Rotation

Notes on a video lesson about camera movement in a low-resolution (pixel-art) rendering
pipeline: why the camera shimmers, how to stop it, and how to get smooth motion back.

**Sources.** The lesson outline (sections 1 to 4 and the takeaway) comes from a summary of
the video that was pasted into the conversation. The video's title and creator weren't
given. The parts marked **(added)** are explanations, formulas and code sketches added to
fill in the "how". They describe the standard snap-and-offset technique as it appears in
the sources listed at the end. Those sources were found through web search, but their pages
couldn't be opened from this session, so the code here is not taken from them. The code is
written for Godot 4.x, with notes on how it maps to Unity, where the video's camera, render
texture and quad wording seems to come from.

---

## 0. The idea in one paragraph

Render the scene at a low resolution, then upscale it to the screen. If the camera can stop
anywhere, the scene lands on the low-res pixel grid differently every frame, and edges
shimmer and crawl. **Snap** the render camera to whole low-res pixels to stop the
shimmering. Then **shift the upscaled image** by the part of the movement that snapping
threw away, so panning still looks smooth. Rotation can't be fixed this way. Treat the
crawl it causes as a style choice.

---

## 1. The core problem: a low-res scene on a high-res display

- The pipeline sits between a **low-resolution scene** and a **high-resolution display**. The
  camera decides how one maps onto the other.
- With an ordinary floating-point camera, objects don't cross pixel boundaries evenly. One
  frame an edge rounds one way, the next frame the other way. This causes **shimmering**,
  **jitter**, and **squash-and-stretch**, where a sprite or object gains or loses a pixel
  column as it moves.
- The video sorts pixel-art games into two groups:

| Approach | How it works | Trade-off |
|----------|--------------|-----------|
| **Pixel-perfect (grid-locked)** | The scene is rendered to a low-res grid. Pixels only ever move by whole cells. | Strict, crisp pixels, but movement can't be finer than one cell, so sub-pixel alignment problems are built in. **This lesson uses this one.** |
| **Sub-texel** | Pixel-art assets live in floating-point world space and move smoothly to any position. | No shimmer from grid boundaries, but pixels are no longer locked to a single grid (art pixels can drift against each other or against screen pixels). |

- **(added)** "Texel" here means one pixel of the low-res render texture: one "art pixel". A
  texel usually covers 2×2, 3×3 or more screen pixels after the upscale.

---

## 2. Step one: grid snapping (stopping the shimmer)

**Concept.** Work out how big one low-res pixel is, then round the camera position to whole
multiples of that size.

**Effect.**
- The scene moves in whole texels, so every edge shifts by exactly the same amount and the
  shimmering stops.
- But the camera now moves in visible steps. At low resolutions (big texels) panning feels
  choppy and unpleasant to play.

### (added) How big is one texel?

For an **orthographic** camera:

| Engine | Texel size in world units |
|--------|---------------------------|
| Godot 4 (`keep_aspect` = Keep Height, the default) | `texel = camera.size / viewport_height` |
| Unity | `texel = 2 * camera.orthographicSize / renderTexture.height` (`orthographicSize` is *half* the view height) |

Example: a Godot camera with `size = 12` rendering into a 360-pixel-tall viewport has
`texel = 12 / 360 = 0.0333` world units.

### (added) Snap in the camera's own axes, not in world axes

In 3D the camera is usually tilted (for example, pitched -30°). The pixel grid lines up with
the **camera's** right and up directions, not with world X/Y/Z. So:

1. Convert the camera's desired world position into camera space:
   `p = basis⁻¹ · position` (for a rotation, the inverse is the transpose).
2. Round the right (`p.x`) and up (`p.y`) parts to whole texels:
   `snapped.x = round(p.x / texel) * texel` (same for `y`).
   Leave the forward part (`p.z`) alone: with an orthographic camera, moving along the view
   direction doesn't change the image.
3. Convert back: `camera_position = basis · snapped`.

Snapping in world axes on a tilted camera doesn't line up with the screen grid, so the
shimmer comes back.

### (added) Things that still shimmer after snapping

- **Moving objects.** Snapping the camera only stabilizes things that stand still. A moving
  character can still land on in-between positions. Snap moving objects' positions to the
  texel grid as well (also in camera space), or accept some shimmer on them.
- **Perspective cameras.** The size of a texel in world units changes with depth, so one snap
  step can only be exact at one distance. This is why most grid-locked 3D pixel-art games use
  an orthographic camera.
- **Shadows.** Shadow maps have their own texel grid. If the shadow camera follows the view,
  snap it too, or shadow edges crawl even when the scene doesn't.

---

## 3. Step two: dual-camera sub-texel offset (smooth movement on a grid)

**What snapping throws away.** Each frame there is a gap between where the camera *should*
be and where the snapped render camera *is*. That gap is the rounding remainder, always less
than one texel.

**Putting it back at high resolution.**
1. Render the scene with the main (scene) camera into a dedicated **render texture (RT)**. The
   render camera stays snapped to the grid.
2. Store the rounding remainder (true position minus snapped position).
3. Show the RT through a **second camera** whose only job is to draw a plain **quad/plane** that
   faces it, textured with the RT. Turn off extra render passes and post-processing on this
   camera, so they don't run twice.
4. Move the quad by the stored remainder.

**Result.** Panning feels smooth (it moves by fractions of a texel), while the scene itself
stays locked to the grid. Some slight shimmer can remain on surfaces that aren't
perpendicular to the camera.

### (added) Why this works

The low-res image only ever changes by whole texels, so it never shimmers. The remainder is
applied *after* the upscale, where there are several screen pixels per texel, so the whole
image can slide by 1 screen pixel at a time. To the eye this looks like smooth motion,
because every art pixel moves together.

### (added) Direction and size of the offset

If the true camera is to the **right** of the snapped one by `r.x`, the world should appear
shifted to the **left**. So the image moves the opposite way from the remainder:

```
offset_in_texels   = (-r.x / texel,  +r.y / texel)      # screen Y points down
offset_on_screen   = offset_in_texels * upscale_factor  # in screen pixels
```

- Render **1 extra texel on every side** of the RT (or make it 2 texels larger) and crop it in
  the final view. Otherwise sliding the image shows an empty strip at the edge.
- Use **whole-number upscaling** (2×, 3×, 4×) with nearest filtering, so every art pixel is the
  same size on screen.

### (added) Godot 4 sketch

Layout: the scene renders into a `SubViewport`. A `TextureRect` (with `texture_filter` set to
**Nearest**) shows the viewport's texture, scaled by a whole number. A parent `Control` with
`clip_contents` on crops the extra margin. In Godot the "second camera and quad" is simply
this `TextureRect`, so it isn't a separate 3D camera.

```gdscript
extends Node3D
# Put this on a node that moves smoothly (follows the player).
# The Camera3D is NOT a child of this node: this script places it each frame.

@export var camera: Camera3D        # inside the SubViewport, projection = Orthogonal
@export var viewport: SubViewport   # e.g. 642×362 (640×360 plus 1 texel on each side)
@export var display: TextureRect    # shows the viewport texture, scaled up
@export var upscale := 3            # whole number

func _process(_delta: float) -> void:
    var b := global_transform.basis.orthonormalized()  # fixed pitch, chosen yaw
    var texel := camera.size / float(viewport.size.y)

    # 1. Desired position in camera space.
    var p := b.inverse() * global_position

    # 2. Snap right/up to whole texels; leave depth alone.
    var grid_p := Vector3(round(p.x / texel) * texel, round(p.y / texel) * texel, p.z)
    var r := p - grid_p

    # 3. Place the render camera on the grid.
    camera.global_transform = Transform3D(b, b * grid_p)

    # 4. Slide the upscaled image by the remainder (in screen pixels).
    #    The -upscale start position hides the 1-texel margin.
    var offset := Vector2(-r.x, r.y) / texel * upscale
    display.position = Vector2(-upscale, -upscale) + offset
```

- Run this **after** whatever moves the follow target, in `_process`, so the camera doesn't
  lag a frame behind.
- If the follow target moves in `_physics_process`, turn on physics interpolation, or the
  camera will stutter at a different rate than the image.
- Alternatively, put the offset into a shader on the `TextureRect` and shift the UVs by
  `offset_in_texels / texture_size`. This sub-samples the texture. It keeps sharp pixels only
  if the final image is drawn at a whole-number scale.

### (added) Unity mapping

- **Scene camera:** `targetTexture` set to the RT, snapped in `LateUpdate`.
- **Display camera:** orthographic, its culling mask set to only the quad's layer, with
  post-processing turned off (in URP, untick *Post Processing* on the camera).
- **Quad:** a quad with an unlit material that uses the RT (point filtering), moved by the
  remainder converted into the display camera's units.
- Unity's built-in **Pixel Perfect Camera** (2D/URP) handles snapping and the RT upscale for
  2D. Its *Retro AA* filter mode lowers shimmer but looks a bit soft. *Point* is sharper but
  shimmers more. It doesn't do the remainder offset for a 3D camera, which is why people build
  it by hand as described above.

---

## 4. Step three: the rotation problem and ways around it

**Why rotation breaks.** When the camera rotates, the screen pixel grid rotates relative to
the world. Under perspective, where a world point lands on screen also depends on the viewing
angle (the cosine of the angle between the pixel's ray and the view direction). No
translation snap can keep points on a uniform grid while the grid itself turns. Fixing
rotation with high-res reprojection would mean capturing the scene from several angles,
something like a cube map, which can be up to **six extra cameras**. That's usually not
practical.

**The practical approach.** Let the camera rotate normally (a rotation matrix or the engine's
transform), and choose how to deal with the resulting **pixel crawl**:

| Option | What it does | Cost |
|--------|--------------|------|
| **Blur** | Averages neighboring pixels to hide the crawl | Crisp pixel edges get smudged |
| **Global dithering** | Spreads the variation across the whole frame, so the eye picks up the crawl less | Can look slightly washed out while turning |
| **Stylized pixelation / jitter** | Raises the pixelation during rotation, so the instability looks like a deliberate retro effect | The image gets chunkier during turns, which only suits some art styles |

### (added) More practical notes

- **Snap the angle too.** Many games rotate the camera only in fixed steps (for example 45° or
  90°) and animate each turn quickly. Crawl only shows during the short turn and is gone once
  the camera settles. Fast turns hide crawl better than slow ones.
- **Turn the trick off while rotating.** The snap and offset assume the camera's axes stay
  fixed. While the yaw changes, the grid changes too. Pick the new basis, snap to its grid
  once the rotation ends, and let the image crawl during the turn.
- **The cube-map route exists now.** The paper *Texel Splatting: Perspective-Stable 3D Pixel Art*
  (Dylan Ebert, arXiv 2603.14587, March 2026; a preprint, not peer-reviewed) does what the
  video calls impractical. It renders the scene into a **cube map** from a probe point that
  is snapped to a world grid, then draws each cube-map texel to the screen as a small
  world-space quad. The cube map is indexed by direction, so rotating the view doesn't move
  the texels. The paper lists disocclusion (geometry that the fixed probe can't see) as an
  open problem. It costs six face renders plus the splatting pass, so it suits games built
  around it rather than a camera script added on top.

---

## Key takeaway

**Grid snapping** fixes the shimmer. A **second, offset display of the render texture** brings
back smooth panning. **Rotation** stays a trade-off, so pick the compromise (blur, dithering,
deliberate pixelation, or stepped angles) that fits your game's tone.

---

## Quick checklist

- [ ] Scene renders into a low-res RT/SubViewport, upscaled by a whole number with nearest filtering
- [ ] Orthographic camera; texel size known (Godot `size / height`, Unity `2 * orthographicSize / height`)
- [ ] Render camera snapped to whole texels **in camera space** (right/up only)
- [ ] Remainder stored each frame and applied as an opposite-direction offset after the upscale
- [ ] RT has a 1-texel margin on every side, cropped in the final view
- [ ] Display camera/quad has post-processing and extra passes turned off
- [ ] Moving objects and shadow cameras snapped too, or their shimmer accepted
- [ ] Camera update runs after the follow target moves (or physics interpolation is on)
- [ ] A chosen rotation strategy: stepped angles, blur, dithering or deliberate pixelation

---

## Further reading (added)

Found through web search; the pages couldn't be opened from this session, so check them
directly.

- [yal.cc: GameMaker smooth pixel-perfect camera](https://yal.cc/gamemaker-smooth-pixel-perfect-camera/): the same snap, larger surface, and fractional offset idea in 2D
- [bevy_smooth_pixel_camera](https://docs.rs/crate/bevy_smooth_pixel_camera/latest): a Bevy plugin whose README says it is based on an aarthificial video explaining this technique
- [Godot forum: Subpixel snapping in a 3D pixel art game](https://godotforums.org/d/36180-subpixel-snapping-in-a-3d-pixel-art-game)
- [Godot forum: How to set up smooth sub-pixel camera movement for pixel art games?](https://forum.godotengine.org/t/how-to-set-up-smooth-sub-pixel-camera-movement-for-pixel-art-games/38765)
- [Godot forum: Pixellated 3D & smooth camera, prevent jitter](https://forum.godotengine.org/t/pixellated-3d-smooth-camera-prevent-jitter/116363)
- [Godot forum: Low-res pixel-perfect movement (without camera)](https://forum.godotengine.org/t/low-res-pixel-perfect-movement-without-camera/97161): passing the sub-pixel difference to a shader
- [voithos/godot-smooth-pixel-camera-demo](https://github.com/voithos/godot-smooth-pixel-camera-demo): a Godot 4 demo project
- [Unity docs: 2D Pixel Perfect](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@15.0/manual/2d-pixelperfect.html): Upscale Render Texture, pixel snapping, Retro AA vs Point
- [Unity forum: Pixel-perfect camera jitter with isometric camera rotation](https://discussions.unity.com/t/pixel-perfect-camera-jitter-with-isometric-camera-rotation-solutions/910674)
- [ProPixelizer: Eliminate pixel creep](https://propixelizer.github.io/docs/usage/eliminate-pixel-creep): a Unity asset's notes on the causes of creep
- [Texel Splatting: Perspective-Stable 3D Pixel Art (arXiv 2603.14587)](https://arxiv.org/abs/2603.14587), with a [demo on itch.io](https://keln.itch.io/texel-splatting)
- In this repo: [godot-3d-pixel-art-t3ssel8r-style.md](godot-3d-pixel-art-t3ssel8r-style.md), which sets up the 640×360 SubViewport and orthographic camera this note builds on
