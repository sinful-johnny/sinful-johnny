# Sprite Generation Rules (for AI agents)

The rules an AI agent follows when it generates, edits or animates pixel art sprites
for this project, and when it sets them up in Godot 4. This file combines:

- [pixel-art-guide-beginner-to-advanced.md](pixel-art-guide-beginner-to-advanced.md): drawing fundamentals
- [pixel-art-dos-and-donts.md](pixel-art-dos-and-donts.md): quick do/don't reference
- [pixel-art-animation-tips.md](pixel-art-animation-tips.md): animation principles
- [godot-pixel-art-tips.md](godot-pixel-art-tips.md): engine setup
- the blockout-to-final animation pipeline for Aseprite + Godot

Those files explain the reasons. This file holds the rules. If they disagree, this file wins.

**Rule keywords:** **MUST** = hard rule; never break it without the user's explicit
instruction. **SHOULD** = default; break it only for a stated reason. **MAY** = optional.

**Precedence:** (1) the user's explicit request, (2) this project's existing assets and
style sheet, (3) this file, (4) the linked guides.

---

## 0. Defaults when the request doesn't specify

| Parameter | Default |
|---|---|
| Character sprite canvas | 32×32 per frame (64×64 if it has large weapon swings or effects) |
| Item / icon / tile | 16×16 |
| Game base resolution | 320×180 (or 640×360), scaled by whole numbers only |
| Palette | Project palette of 16–32 colors; ≤ 16 colors per sprite |
| Light source | Top-left |
| Outline | 1 px, selective (sel-out), darkest ramp color, not pure black |
| Anchor / pivot | Bottom-center (between the feet, on the ground line) |
| Animation timing grid | 12 fps (1 tick = 1/12 s ≈ 83 ms) |
| File format | PNG, RGBA, no color profile, no compression artifacts |
| Sheet layout | One row per animation, frames left to right, uniform cell size |

When you use a default, say so in your reply so the user can change it.

---

## 1. Canvas and scale

1. **MUST** draw every asset at one pixel density. Never scale a finished sprite up or
   down, and never mix pixel sizes in one scene ("mixels").
2. **MUST** make every frame of an animation exactly the same canvas size.
3. **MUST** size the canvas for the *largest* pose in the set (weapon tip at full
   extension, jump stretch, effects). Leave at least 1 px of empty border.
4. **MUST** upscale for previews only by whole numbers (2×, 3×, 4×) with nearest-neighbor.
   The delivered asset stays at 1×.
5. **SHOULD** keep sizes to multiples of 8 (8, 16, 24, 32, 48, 64).

## 2. Pixels and alpha (machine-checkable)

1. **MUST** keep every pixel either fully transparent (alpha 0) or fully opaque
   (alpha 255). No partial alpha, no soft edges.
2. **MUST NOT** use soft brushes, blur, smudge, bilinear resizing, auto-antialiasing
   or gradients from an image tool. Place every pixel on purpose.
3. **MUST** keep every opaque pixel's color in the declared palette. Exact RGB match,
   no near-duplicates.
4. **MUST NOT** leave orphan pixels: single isolated pixels that add noise rather than
   detail.
5. **SHOULD** build shapes from clean **clusters**: groups of same-colored pixels with
   readable shapes.

## 3. Silhouette and shape

1. **MUST** make the silhouette readable on its own. Filled in one flat color at 1×, the
   subject must still be recognizable. If it isn't, fix the shape before adding color.
2. **MUST** work in this order: silhouette → flat base colors → shading → detail.
   Never start detailing one area before the whole sprite reads.
3. **SHOULD** exaggerate proportions for readability at small sizes (bigger heads, hands
   and weapons).

## 4. Lines and outlines

1. **MUST** keep lines 1 px thick, with no **doubles** (extra pixels at corners and bends).
2. **MUST** keep line steps consistent. Straight-ish lines use even runs (1-1-1, 2-2-2,
   2-1-2-1). Curves change run length gradually (3-2-1-1-2-3). Never random runs (1-3-1-2).
3. **SHOULD** use **selective outlines**: lighter where the light hits, darker on the
   shadow side, tinted to the color next to them.
4. **SHOULD NOT** use pure black (#000000) outlines everywhere.
5. **MAY** leave outlines off large background art.

## 5. Color

1. **MUST** use a limited palette: ≤ 16 colors per sprite, 16–32 per project. Reuse an
   existing project palette before you add new colors.
2. **MUST** hue-shift ramps: darker colors shift toward blue or purple, lighter colors
   toward yellow or orange. Never build a ramp by changing brightness alone.
3. **SHOULD** keep saturation highest in the midtones and lower at both ends of a ramp.
4. **SHOULD** share colors between ramps (for example, the skin shadow is also the wood
   midtone).
5. **SHOULD** avoid pure black and pure white inside ramps.
6. **MUST** check values in grayscale. The player and interactive objects must stand out
   from the background by value, not only by hue.
7. **SHOULD** give foreground and characters higher contrast and saturation than
   backgrounds.

## 6. Shading

1. **MUST** shade every asset from the same single light source (default top-left).
2. **MUST NOT** pillow shade (dark edges all around, light center).
3. **SHOULD** use 2–3 shades per material (shadow, base, highlight), plus at most one
   reflected-light tone.
4. **MUST NOT** let neighboring color bands line up pixel-for-pixel into stripes
   (banding). Offset them.
5. **SHOULD** suggest materials, not render them:
   - Metal: high contrast, sharp highlights.
   - Cloth: broad, soft shading.
   - Stone: chunky clusters with clear edges.

## 7. Antialiasing and dithering

1. **MAY** antialias by hand, sparingly, on **inside** edges and diagonal steps only.
2. **MUST NOT** antialias a sprite's outer edge. It halos against other backgrounds.
3. **SHOULD NOT** antialias sprites of 16×16 or smaller.
4. **MAY** dither, on purpose, with ordered (Bayer or checkerboard) patterns for large
   gradients and textures.
5. **MUST NOT** dither small sprites or anything that animates. Dithering flickers in motion.
6. **MUST NOT** dither randomly.

---

## 8. Animation: planning

1. **MUST** decide the animation's purpose and target frame count before drawing.
   Default frame counts:

   | Animation | Frames | Loops |
   |---|---|---|
   | Idle | 2–6 | yes |
   | Walk | 4–8 | yes |
   | Run | 6–8 | yes |
   | Attack | 3–6 (anticipation, strike/smear, impact, recovery) | no |
   | Jump | rise 1–3, apex 1–2, fall 1–3, land 1–2 (separate animations) | rise/fall may loop |
   | Hurt | 1–3 | no |
   | Death | 4–10 | no; hold the last frame |

2. **MUST** draw **key poses** first (start, extreme, end), then add in-betweens only
   where the motion needs them. Fewer, stronger frames beat many weak ones.
3. **MUST** make every key pose readable as a silhouette.

## 9. Animation: timing

1. **MUST** give every frame a duration that is a whole number of **ticks** on the timing
   grid. At the default 12 fps: 1 tick ≈ 83 ms, 2 ≈ 167 ms, 3 = 250 ms. At 24 fps,
   1 tick ≈ 42 ms. Never use off-grid values like 100 ms. They drift against Godot's
   snap grid.
2. **MUST NOT** give every frame the same duration in non-loop actions.
   - Hold **anticipation** and **impact** frames longer (2–4 ticks).
   - The fast part of a motion (the swing or smear) is 1 tick.
   - Recovery is short and snappy.
3. **SHOULD** ease in and out: longer holds near the start and end of a motion, shorter
   in the middle.
4. **SHOULD** convey weight: heavy objects start slowly and stop hard; light objects
   start fast and settle softly.
5. **MUST** time attacks in **startup / active / recovery** frames (fighting-game frame
   data) and record which frames are active (see §12).

## 10. Animation: principles

1. **Anticipation, MUST** for big actions: at least 1 frame moving opposite to the action
   (crouch before a jump, pull back before a strike).
2. **Squash and stretch, SHOULD:** squash on landing or impact, stretch in fast motion,
   and keep volume roughly constant (shorter means wider). At 32 px or less, 1–2 px is enough.
3. **Follow-through and overlap, SHOULD:** loose parts (hair, capes, tails, scarves,
   ears) lag the body by 1–2 frames and settle after it stops.
4. **Arcs, MUST:** a tracked point (head, hand, weapon tip) moves along a smooth curve
   across frames, not a straight or jittery path.
5. **Smear frames, SHOULD** for motion too fast for in-betweens: one frame where the
   object stretches along its path.
6. **Secondary motion, SHOULD** in idles: a 1 px breathing bob, blinks on a longer cycle.
   Keep it subtle.
7. **Sub-pixel animation, MAY:** suggest motion smaller than 1 px by shifting colors
   (a midtone pixel becoming a highlight) instead of moving the shape.

## 11. Animation: stability and loops

1. **MUST** keep the anchor point at the same pixel position in every frame. The feet stay
   on the ground line unless the motion leaves the ground on purpose.
2. **MUST** keep sizes, colors and outline rules the same between frames. Unintended
   pixel changes cause flicker ("boiling").
3. **MUST** distinguish near and far limbs with different shades.
4. **MUST** make looping animations seamless: the last frame flows into the first with no
   hitch or duplicated pose.
5. **Walk cycles MUST** include contact, down, passing and up poses:
   - The body bobs, lowest on *down* and highest on *up*.
   - Arms swing opposite to legs.
   - The second half mirrors the first, swapping near and far limb colors.
6. **Run cycles SHOULD** add forward lean, a larger bob and at least one frame with both
   feet off the ground.
7. **SHOULD** match walk and run cycle stride to the in-game movement speed so feet don't
   slide.

---

## 12. Blockout-first pipeline

When the request is an animation, and especially one with gameplay effects (attacks,
dashes), produce a **blockout** first, then the final art over the same timing.

### 12.1 Blockout pass

1. **MUST** draw the blockout in flat, high-contrast colors with no shading, on its own
   layer named `Blockout`. Use these colors:

   | Part | Blockout color |
   |---|---|
   | Head and torso | mid grey `#8a8a8a` |
   | Near (front) arm and leg | cyan `#00e5ff` |
   | Far (back) arm and leg | dark blue `#1a3a8a` |
   | Weapon or attack area (hitbox) | yellow `#ffe600` |
   | Effects (dust, slashes, projectiles) | orange `#ff8a00` |

2. **MUST** lock frame count, durations (§9), canvas size, anchor and hitbox reach during
   the blockout. The final pass keeps them unless the user approves a change.
3. **MUST** use the final grid dimensions for the blockout sheet, so it can replace the
   final art in place.

### 12.2 Final pass

1. **MUST** paint the final art on a separate layer above `Blockout`. You MAY show the
   blockout at about 30% opacity as a guide.
2. **MUST** exclude the `Blockout` layer from the exported final sheet: hide it, use an
   Aseprite reference layer, or pass `--ignore-layer "Blockout"`.
3. **MUST NOT** change frame order, frame count or cell size in the final pass. Godot
   frame-index keys depend on them.

---

## 13. Output specification

Every generated sprite set **MUST** deliver:

1. **The sprite sheet PNG**: RGBA, 1× scale, a uniform grid, one row per animation,
   frames left to right. Name it `<name>_sheet.png`.
2. **A metadata JSON** next to it, `<name>_sheet.json`:

```json
{
  "name": "enemy_knight",
  "frame_size": [32, 32],
  "anchor": [16, 31],
  "fps_grid": 12,
  "palette": ["#1a1c2c", "#5d275d", "#b13e53", "..."],
  "light_source": "top-left",
  "animations": [
    {
      "name": "attack",
      "row": 2,
      "loop": false,
      "frames": [
        { "ticks": 3, "phase": "startup" },
        { "ticks": 1, "phase": "active",   "hitbox": [20, 10, 12, 8] },
        { "ticks": 2, "phase": "active",   "hitbox": [18, 12, 10, 6] },
        { "ticks": 2, "phase": "recovery" }
      ],
      "hurtbox": [10, 8, 12, 24]
    }
  ]
}
```

   - `ticks` is the frame duration in grid ticks. Milliseconds = `ticks * 1000 / fps_grid`.
   - `hitbox` and `hurtbox` are `[x, y, w, h]` in pixels, relative to the frame's top-left.
   - `phase` is one of `startup`, `active`, `recovery`. Use `null` for non-attack frames.
   - A per-frame `hurtbox` overrides the animation-level one.

3. **Optionally,** the source `.aseprite` file with one **tag** per animation, the
   per-frame durations set, and a `Blockout` layer.

---

## 14. Godot 4 integration

### Project settings (check once per project)

1. **MUST**:
   - Rendering → Textures → Canvas Textures → Default Texture Filter = **Nearest**.
   - Display → Window → Stretch → Scale Mode = **integer** (Godot 4.2+).
   - Import: mipmaps **off**, lossless compression. **Never** VRAM or lossy compression
     on pixel art.
2. **SHOULD**:
   - Display → Window → Stretch → Mode = **viewport** for strict pixels (`canvas_items`
     only when the user wants smooth sub-pixel motion).
   - Rendering → 2D → Snap 2D Transforms to Pixel = **on**.
   - Keep `Camera2D` zoom at whole numbers.

### File placement

3. **MUST** put sheets at `res://art/<category>/<name>/<name>_sheet.png`, with the JSON
   beside them.
4. **MUST** overwrite the same path when you iterate (blockout → final). Godot reimports
   automatically, and keys stay valid as long as the grid and frame order don't change
   (§12.2.3).

### Node setup for animations with gameplay effects

5. **MUST** use `Sprite2D` (`hframes`/`vframes` set from the sheet) driven by
   `AnimationPlayer`. Use `AnimatedSprite2D` only for purely decorative loops.
6. **MUST** set the `frame` track's update mode to **Discrete**.
7. **MUST** derive key times from the JSON: key time = cumulative `ticks` ÷ `fps_grid`.
   The timeline counts in seconds. The editor's FPS snap only changes the editing grid,
   not playback speed.
8. **MUST** set the AnimationPlayer's callback mode to **Physics** when it animates hitboxes.
9. **MUST** turn hitboxes on and off with `CollisionShape2D.disabled` keys that match the
   `active` frames, not with `Area2D.monitoring`.
10. **SHOULD** key audio cues and method calls (`spawn_projectile`, `apply_hit_stop`)
    on the same timeline.
11. **MAY** import `.aseprite` files directly with the Aseprite Wizard plugin. It turns
    tags into animations, converts frame durations and keeps tracks it didn't create.
    Check that uneven durations came through correctly.
12. **SHOULD** set the sprite's `offset` so the JSON `anchor` sits at the node origin.

### Example export command

```bash
aseprite -b --ignore-layer "Blockout" enemy_knight.aseprite --sheet enemy_knight_sheet.png --data enemy_knight_aseprite.json --format json-array --sheet-type rows --split-tags
```

Check this against the installed Aseprite version: where `--ignore-layer` must go, and
whether `--sheet-type rows` with `--split-tags` gives one row per tag.

---

## 15. Pre-delivery validation checklist

Run every check before you deliver. Report any failure and its fix. Never deliver
silently on a failure.

**Automated (scriptable on the PNG and JSON):**

- [ ] Image size = `frame_size` × columns/rows; every cell is the same size
- [ ] Every pixel has alpha 0 or 255
- [ ] Every opaque color is in `palette`; per-sprite color count ≤ 16
- [ ] No orphan pixels (a pixel with no same-colored 4-neighbor and no outline role)
- [ ] At least a 1 px transparent border in every frame (no clipping)
- [ ] The anchor's lowest opaque row is identical across grounded frames
- [ ] Every frame's `ticks` is a positive whole number; non-loop actions have varied ticks
- [ ] Every attack has ≥ 1 `startup`, ≥ 1 `active` and ≥ 1 `recovery` frame, and every
      `active` frame has a `hitbox`
- [ ] The final sheet contains no blockout colors (unless they are also palette colors)

**Visual (inspect at 1× and at 4× nearest-neighbor):**

- [ ] The silhouette reads at 1×
- [ ] No jaggies, doubles, pillow shading or banding
- [ ] Hue-shifted ramps; values separate in grayscale
- [ ] One light direction across all frames and assets
- [ ] No outer-edge antialiasing; no dithering on moving parts
- [ ] Arcs are smooth; loops are seamless; no boiling between frames
- [ ] Anticipation is present before big actions; impact frames are held

---

## 16. Never

- Never deliver upscaled, blurred, antialiased-edge or semi-transparent sprites as final assets.
- Never change the frame grid, frame count or frame order of an asset already wired into
  Godot without telling the user that its `AnimationPlayer` keys need updating.
- Never invent a new palette when a project palette exists.
- Never recreate characters, art or sprites from an existing game, even renamed. Build
  original designs, or work from the user's own designs and assets.
