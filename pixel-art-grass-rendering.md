# Pixel Art Grass Rendering

Notes on how a game renders interactive pixel art grass with one pre-baked mesh and
shaders. Summarized from notes on a video that were pasted into the conversation; the
video's title wasn't given. Timestamps refer to that video.

---

## 1. Pre-baked mesh generation and seeded placement

- **Single high-density mesh** [00:00]: all the grass on a map is combined into one mesh of more than 37,000 quads.
- **Automated ground detection** [00:07]: instead of placing every tuft by hand during level design, a script generates the grass ahead of time by reading the green ground areas.
- **Deterministic randomness** [00:13]: the script uses the map number as the random seed, so tuft placement is consistent and repeatable for each map.

## 2. Band sorting and visibility culling

- **One quad per tuft** [00:13]: each grass tuft is a single quad inside the combined mesh.
- **Top-to-bottom banding** [00:21]: tuft quads are sorted into horizontal bands from top to bottom, so the engine only draws the bands that are actually visible.

## 3. Vertex shader motion: wind and spring trails

- **Unified wind** [00:25]: in the vertex shader, the grass sways using the same wind logic as the trees, so the environment feels cohesive.
- **Multi-character push** [00:31]: up to eight characters at once push tufts out of their way as they move.
- **Spring oscillation trail** [00:34]: footsteps leave a short trail where the grass swings back and forth and settles like a spring, done directly in the shader.

## 4. Pixel shader snapping for crisp pixel art

- **Whole-pixel row shifts** [00:41]: after the vertex deformation, a pixel shader shifts each horizontal row of a tuft by whole art-pixel steps, never by fractional sub-pixel offsets.
- **Gradient displacement** [00:41]: the shifts grow toward the tip of each tuft, which keeps sharp pixel art edges while still showing a smooth bend.

## 5. Height compression and foot-level depth splitting

- **Forward compression** [00:49]: when a character moves through the grass, the tufts in front of them are pressed down to just under half their normal height.
- **Mesh cut at the feet** [00:56]: where a character stands in the meadow, the mesh is cut at their feet, so grass behind them never draws over their body.

---

## Quick checklist

- [ ] All grass baked ahead of time into one mesh, one quad per tuft
- [ ] Tufts placed by a script reading green ground, seeded by map number
- [ ] Quads sorted into top-to-bottom bands, drawing only visible bands
- [ ] Vertex shader: shared wind with trees, pushes from up to 8 characters, spring-like footstep trails
- [ ] Pixel shader: rows shifted by whole art pixels, more toward the tip
- [ ] Tufts in front of a moving character pressed to just under half height
- [ ] Mesh cut at the character's feet so grass behind never covers them
