# Pixel Art Tips for Godot

General tips for making pixel art and getting it to look crisp in Godot 4.
These are general best practices. They are **not** a summary of the video
"How To Pixel Art For Godot" (Sebbyspoons), whose content couldn't be fetched.

---

## 1. Making the art

### Pick a resolution and stick to it
- Choose one base tile/sprite size (8×8, 16×16 or 32×32) and draw everything at that **pixel density**.
- Don't scale sprites up or down after drawing; mixed pixel sizes ("mixels") look sloppy.
- Plan the game's base resolution around it, e.g. 320×180 or 640×360 (both scale cleanly to 1920×1080).

### Use a limited palette
- Start with a small palette (8–32 colors). Lospec has good free palettes to try.
- Reuse the same palette across characters, tiles and UI so everything feels cohesive.
- Use **hue shifting** for shading: shadows lean cooler/toward blue-purple, highlights lean warmer/toward yellow, instead of just darker/lighter of the same hue.

### Clean lines and shapes
- Avoid **jaggies**: keep line segments in consistent steps (1-1-1, 2-2-2, 1-2-1-2), not random lengths.
- Remove **doubles**: lines should be one pixel thick, with no extra pixels at corners.
- Avoid **pillow shading** (shading inward from the outline). Pick a light source and shade away from it.
- Use **selective outlines**: lighter or colored outlines on lit sides read better than solid black everywhere.
- Read the silhouette first: fill the sprite in one color. If it's not recognizable, fix the shape before detailing.

### Animation
- Few frames go a long way: 2–4 frame idles, 4–8 frame walks/runs.
- Exaggerate key poses, and use squash and stretch for impact.
- Vary frame timing (hold anticipation/impact frames longer) instead of keeping every frame equal.
- Keep frames the same canvas size, and anchor the character consistently (usually the feet) so it doesn't jitter.

### Tools
- **Aseprite** (paid, or build from source), **LibreSprite** and **Pixelorama** (free, made in Godot) are all solid.
- Export sprite sheets as PNG. Aseprite exports can be brought in with the *Aseprite Wizard* addon.

---

## 2. Setting up a Godot 4 project for pixel art

### Turn off texture filtering (most important)
- **Project Settings → Rendering → Textures → Canvas Textures → Default Texture Filter = `Nearest`**.
- Without this, sprites look blurry. You can also set `texture_filter` per node, but the project-wide default is easier.

### Set the viewport and stretch mode
- **Display → Window → Size**: set **Viewport Width/Height** to your base resolution (e.g. 320×180).
- Set **Window Width/Height Override** to something bigger for testing (e.g. 1280×720).
- **Stretch → Mode**:
  - `viewport`: renders at low res, then scales up. The most authentic, pixel-perfect look. Rotations and movement snap to the pixel grid.
  - `canvas_items`: renders at full res. Allows smooth sub-pixel motion and crisp high-res UI/text, but sprites can rotate/scale off the pixel grid.
- **Stretch → Aspect**: `keep` (letterbox) or `expand` (show more of the world).
- **Stretch → Scale Mode = `integer`** (Godot 4.2+) to only scale by whole numbers (2×, 3×, …). This prevents uneven pixel sizes, at the cost of some black borders.

### Prevent jitter and shimmering
- Enable **Rendering → 2D → Snap → Snap 2D Transforms to Pixel** and, if needed, **Snap 2D Vertices to Pixel**.
- Keep `Camera2D` zoom at whole numbers (1, 2, 3), not 1.5.
- Camera smoothing can cause sprite jitter. Test with **Position Smoothing** on and off, and with Physics Interpolation (4.3+) if movement looks choppy.
- If tiles show seams or lines between them, add padding/extrusion to the tileset or use the TileSet's texture padding option, and keep filtering on Nearest.

### Importing
- Import PNGs as `Texture2D` (the default). Disable **Mipmaps** for 2D pixel art.
- Lossless compression is the default for 2D; don't use VRAM/lossy compression on pixel art, as it smears colors.

---

## 3. Using the art in Godot

- **Sprite2D** with **Hframes/Vframes** for simple sprite sheets. **AnimatedSprite2D** + **SpriteFrames** for named animations (`idle`, `run`, …).
- **AnimationPlayer** when you also need to animate hitboxes, sounds or other properties alongside frames.
- **TileMapLayer** (Godot 4.3+; `TileMap` in earlier 4.x) with a TileSet matching your tile size. Use **Terrains** for auto-tiling.
- Keep sprite origins consistent (e.g. **Offset** so the pivot is at the feet), and disable `centered` if you prefer top-left alignment.
- For **pixel fonts**, import with antialiasing off and hinting off, and use sizes that are whole multiples of the font's design size.
- Lighting: `PointLight2D` and `CanvasModulate` work with pixel art. Normal maps can add depth but are easy to overdo.
- Shaders: outlines, hit flashes (flash white on damage), palette swaps and dissolve effects are cheap and look great on pixel sprites.

---

## Quick checklist

- [ ] One consistent pixel size and a limited palette
- [ ] Default Texture Filter set to **Nearest**
- [ ] Viewport set to the low base resolution and window override set larger
- [ ] Stretch mode chosen (`viewport` for strict pixels, `canvas_items` for smooth motion)
- [ ] Integer scale mode on
- [ ] Pixel snapping enabled, camera zoom kept to whole numbers
- [ ] Mipmaps off, lossless import
