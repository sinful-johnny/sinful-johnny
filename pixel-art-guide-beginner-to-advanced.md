# Pixel Art Guide: Beginner to Advanced

General pixel art tips, from fundamentals to advanced techniques. These are general best
practices. They are **not** a summary of the video "The ONLY Pixel Art Guide You Need
(Beginner to Advanced)" (Juniper Dev), whose content couldn't be fetched.

For engine setup (filtering, resolution, scaling), see [godot-pixel-art-tips.md](godot-pixel-art-tips.md).

---

## Beginner

### Start small
- Begin with 16×16 or 32×32 canvases. Small canvases force you to decide what each pixel does.
- Draw simple objects first (potions, swords, coins, fruit) before characters.
- Work zoomed in, but check the 1× (actual size) preview often. That's how players see it.

### Tools and setup
- Use a **pencil tool with a 1-pixel brush** and no antialiasing. Avoid soft brushes, blur and smudge.
- Good editors: **Aseprite**, **Pixelorama** (free), **LibreSprite** (free), **Piskel** (free, browser).
- Turn on a pixel grid and a tile/grid overlay matching your sprite size.

### Shape first, then detail
- Block in the **silhouette** in one flat color. If it's recognizable as a silhouette, it'll read in-game.
- Add flat base colors for each area (skin, clothes, hair), then shading, then details last.

### Keep a small palette
- Start with 4–8 colors per sprite and a project palette of around 16–32.
- Try existing palettes from Lospec (e.g. PICO-8, Endesga 32, Resurrect 64) before making your own.
- Fewer colors = stronger readability and a more cohesive look.

### Pick one light source
- Decide where light comes from (top-left is the common default) and shade every object the same way.

---

## Intermediate

### Clean linework
- **Jaggies**: keep line steps consistent (1-1-1, 2-2-2, or a smooth progression like 1-2-3), not random lengths.
- **Doubles / orphan pixels**: remove extra pixels on corners and stray single pixels that add noise.
- For curves, step the segment lengths gradually (3-2-1-1-2-3), not abruptly.

### Shading
- Avoid **pillow shading** (dark around the edges, light in the middle). Shade according to the light source and the object's form.
- Avoid **banding**: when color bands line up pixel-for-pixel along their edges, the stair-steps stand out. Offset them.
- Use 2–3 shades per material (shadow, base, highlight), plus maybe one extra for reflected light.

### Color ramps and hue shifting
- Build **color ramps**: a sequence of colors from dark to light for each material.
- **Hue-shift** along the ramp: darker colors move toward blue/purple, lighter colors toward yellow/orange. Ramps that only change brightness look flat and muddy.
- Lower saturation in the darkest and lightest colors; keep the most saturation in the midtones.
- Share colors between ramps (e.g. the skin shadow is also the wood midtone) to keep the palette small and cohesive.

### Outlines
- A dark outline helps sprites read against busy backgrounds.
- **Selective outlining (sel-out)**: color the outline to match the adjacent fill, lighter on the lit side, darker on the shadow side.
- Large background art often looks better with no outlines at all.

### Contrast and readability
- Separate the player and interactive objects from the background with value (brightness) contrast.
- Backgrounds: lower contrast, less saturation. Foreground and characters: higher contrast.
- Check your art in grayscale: if the values blur together, adjust them.

---

## Advanced

### Manual antialiasing (AA)
- Place intermediate-color pixels by hand on the inside corners of curves and diagonal steps to smooth them.
- Use it sparingly and only on interior edges. AA on the outer edge of a sprite creates a halo against different backgrounds.
- AA costs readability at small sizes; at 16×16 it often isn't worth it.

### Dithering
- Checkerboard or patterned mixes of two colors fake a third color or a gradient.
- Great for retro looks and big gradients like skies, but it adds noise. Avoid it on small sprites and moving objects.
- Ordered (Bayer) patterns look intentional; random dithering usually looks messy.

### Texture and materials
- Suggest texture with a few well-placed pixels instead of filling every surface.
- Metal: high contrast, sharp highlights, reflected color. Cloth: soft, broad shading. Stone: chunky clusters with clear edges.
- Think in **clusters**: groups of same-colored pixels with clean shapes. Avoid lots of isolated single pixels.

### Animation
- Start with key poses, then add in-betweens. Fewer, well-chosen frames beat many weak ones.
- Use **anticipation**, **squash and stretch**, **follow-through** (hair, capes, tails) and **smear frames** for fast motion.
- Vary frame timing: hold impact and anticipation frames longer.
- **Sub-pixel animation**: shift colors between pixels to suggest motion smaller than one pixel (breathing, blinking, subtle sway).
- Turn on onion skinning, and keep the character anchored to the same point (usually the feet) to avoid jitter.

### Tiles and environments
- Draw tiles on a grid and test them **tiled** constantly, to catch visible repeating patterns and seams.
- Make variants of common tiles (grass, floor, wall) to break up repetition.
- Use parallax layers with progressively lower contrast and saturation for depth.

### Style consistency
- Keep the same pixel scale, outline rules, light direction and palette across every asset.
- Make a style sheet: palette, sample character, sample tile and outline rules to refer back to.

---

## Practice habits

- Study pixel art you admire. Zoom in and figure out why each pixel is there.
- Do small daily challenges (one 32×32 item per day) instead of waiting for a big project.
- Redraw your old pieces every few months to see progress.
- Get feedback from communities like r/PixelArt or the Lospec and Pixel Joint forums.

---

## Quick checklist

- [ ] Silhouette reads at 1× size
- [ ] Limited palette with hue-shifted ramps
- [ ] One consistent light source, no pillow shading
- [ ] No jaggies, doubles or orphan pixels
- [ ] Clear value contrast between foreground and background
- [ ] AA and dithering used sparingly and on purpose
- [ ] Consistent pixel scale and style across all assets
