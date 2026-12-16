# The 6 Water Layers (Pixel Art)

Notes on building pixel art water in six stacked layers. Summarized from notes on a video
that were pasted into the conversation; the video's title wasn't given. Timestamps refer to
that video.

---

## The layers

Build the water from the bottom up, one layer at a time.

### 1. Depth [00:08]
- Start with **darker water tones away from the shore** to suggest deeper water.

### 2. Sky light [00:09]
- Make the water **lighter closer to the viewer**, so it mirrors the sky.

### 3. Tree reflections [00:11]
- **Flip** the trees into the water.
- **Squash** them vertically.
- **Shift rows by whole pixels** to keep crisp pixel alignment.

### 4. Shore [00:12]
- Add a **shallow edge**.
- Add **damp ground** along the border.
- Add small **lapping dashes**.

### 5. Back bank [00:15]
- **Mirror the far bank darkly** in the water.
- Let the **waterline creep**.

### 6. Drops and leaves [00:17]
- Layer on details:
  - ripples
  - light glints
  - falling leaves
  - bobbing lily pads

---

## Production notes

- The **water itself is generated with code** [00:03].
- The **ground, banks and trees** were made in **SpriteCook** from a single style reference [00:03].
- The video says the code for each layer is shared on the **SpriteCook blog**.

---

## Quick checklist

- [ ] Darker tones for deep water, away from the shore
- [ ] Lighter tones near the viewer, reflecting the sky
- [ ] Trees flipped, squashed and shifted by whole pixels
- [ ] Shallow edge, damp ground and lapping dashes at the shore
- [ ] Far bank mirrored darkly, with a creeping waterline
- [ ] Ripples, glints, leaves and lily pads on top
