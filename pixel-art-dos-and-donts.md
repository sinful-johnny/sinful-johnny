# Pixel Art Do's and Don'ts

A quick-reference list of general pixel art do's and don'ts. These are general best
practices. They are **not** a summary of the video "My Personal Do's and Don'ts of Pixel
art! (How I make pixel art!)" (Pixel Overload), whose content couldn't be fetched.

For explanations and examples, see:
[pixel-art-guide-beginner-to-advanced.md](pixel-art-guide-beginner-to-advanced.md),
[pixel-art-animation-tips.md](pixel-art-animation-tips.md) and
[godot-pixel-art-tips.md](godot-pixel-art-tips.md).

---

## Process

| Do | Don't |
|---|---|
| Start with the silhouette in one flat color | Start with details and shading |
| Block in flat colors, then shade, then detail | Polish one corner before the whole piece works |
| Use reference (photos, footage, other art) | Draw everything from memory and guess |
| Check at 1× (actual size) often | Only judge the art zoomed in |
| Take breaks and come back with fresh eyes | Assume the first pass is final |
| Finish small pieces and move on | Get stuck endlessly tweaking one sprite |

## Canvas and scale

| Do | Don't |
|---|---|
| Pick one pixel size and use it for everything | Mix pixel sizes ("mixels") in one scene |
| Start small (16×16, 32×32) | Start on a huge canvas you can't fill well |
| Scale up only by whole numbers (2×, 3×, 4×) | Scale by fractions like 1.5×, which distort pixels |
| Use the pencil tool with no antialiasing | Use soft brushes, blur, smudge or auto-antialiasing |

## Lines

| Do | Don't |
|---|---|
| Keep line steps consistent (1-1-1, 2-2-2, 1-2-3) | Leave random jaggies (1-3-1-2) |
| Keep lines one pixel thick | Leave doubles: extra pixels at corners and bends |
| Remove stray single pixels that don't add anything | Leave noisy orphan pixels |
| Use selective outlines (colored by what's next to them) | Outline everything in pure black by default |

## Color

| Do | Don't |
|---|---|
| Use a limited palette (start with 8–32 colors) | Pick a new color for every pixel |
| Hue-shift: shadows cooler, highlights warmer | Make shades by only changing brightness |
| Keep saturation highest in the midtones | Max out saturation everywhere |
| Share colors across materials and sprites | Give every object its own unrelated palette |
| Check values in grayscale | Rely on hue alone for contrast |
| Avoid pure black and pure white in most ramps | Use #000000 for every shadow |

## Shading

| Do | Don't |
|---|---|
| Pick one light source and stick to it | Shade each object from a different direction |
| Shade according to the object's form | Pillow shade (dark edges, light center) |
| Offset color bands | Let bands line up into visible stripes (banding) |
| Use 2–3 shades per material | Add so many shades it turns into mush |
| Group pixels into clean clusters | Scatter isolated pixels as "texture" |

## Techniques

| Do | Don't |
|---|---|
| Use manual antialiasing sparingly, on inside edges | Antialias the outer edge, which creates halos |
| Use dithering on purpose, for gradients and texture | Dither everything, especially small or moving sprites |
| Suggest texture with a few well-placed pixels | Fill every surface with detail |
| Keep foreground high-contrast, background softer | Give everything the same contrast and detail |

## Animation

| Do | Don't |
|---|---|
| Draw key poses first, then in-betweens | Draw every frame in order and hope it flows |
| Vary frame timing (hold anticipation and impact) | Give every frame the same duration |
| Use anticipation, squash and stretch, follow-through | Move everything stiffly at once |
| Anchor the sprite so it doesn't jitter | Let shapes and colors shift randomly between frames |
| Use as few frames as the motion needs | Add frames just for the sake of smoothness |

## Learning and workflow

| Do | Don't |
|---|---|
| Study art you like, pixel by pixel | Copy it and claim it as your own |
| Practice small pieces regularly | Wait for one big project to practice |
| Ask for and accept feedback | Ignore critique |
| Redraw old pieces to see progress | Compare your work only to experts |
| Use layers, onion skinning and a saved palette | Work on one layer and lose your colors |
