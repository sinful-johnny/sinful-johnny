# Stylized Trees in Godot (Mtree + Leaf Cards)

Notes on Dylearn's video **"Creating stylized trees in Godot for my 3D pixel art game"**
(<https://www.youtube.com/watch?v=8pBMvbwhcwE>). It follows on from
[the t3ssel8r-style setup](godot-3d-pixel-art-t3ssel8r-style.md): the trunk is generated
procedurally in Blender with the Mtree add-on, and the canopy is built in Godot from
alpha-cut leaf cards scattered over a hidden "proxy" mesh.

**Sources.** The lesson outline comes from a summary of the video that was pasted into the
conversation; the video itself was not watched for these notes. Background, caveats and
code sketches marked **(added)** come from the sources listed at the end and are not the
video's own code. Shader code targets Godot 4.x.

---

## 0. The idea in one paragraph

Model a believable *structure* (trunk, a few big limbs, flared roots) procedurally, keep
it low-poly, and shade it with the same toon shader as the rest of the world. Then fake
the canopy: build a rough blob mesh that defines the crown's silhouette, scatter hundreds
of small textured quads over its surface with a `MultiMeshInstance3D`, animate them with a
cheap vertex sway, and let the blob itself cast the shadow. The tree reads as "real"
because the anatomy is right, and stays cheap because the leaves are just cards.

---

## 1. Core principles and tree anatomy

### Why trees matter in a game

Besides decoration, foliage does level-design work:
- **Shade** – areas of shadow that change the mood and readability of a space.
- **Obscuring vision** – canopies hide what's behind or beneath them, useful for
  secrets, stealth and pacing reveals.
- **Boundaries** – a line of trees is a natural-looking wall at the edge of a playable
  area.
- **Decoration** – they fill space and set the biome.

### Bonsai-inspired anatomy

Bonsai artists simplify a tree to its essential lines, which is exactly what a stylized
game tree needs. Even a very simple tree benefits from these four parts:

| Part | What it is | What to get right |
|---|---|---|
| **Trunk** | Main vertical support | Thick at the base, tapering upward; a little movement (not a perfect cylinder). |
| **Branches** | Limbs growing outward from the trunk | Thicker lower down, thinner higher up. They alternate or spiral around the trunk instead of coming out in matching pairs, which balances weight and spreads leaves for light. |
| **Nebari** | The visible surface roots | A flare at the base that makes the tree look anchored. Without it the trunk looks stuck into the ground like a pole. |
| **Canopy** | The leaf masses | The overall silhouette is what makes the species recognizable at a distance. |

**(added)** In bonsai the usual rule is that the lowest branches are the longest and
thickest and each branch higher up is shorter and thinner, which gives the triangular
"tree" silhouette. Crossing branches and branches that point straight at the viewer are
usually avoided because they muddy the silhouette.

### Growth habits: apical dominance

*Apical dominance* is how strongly the main top shoot suppresses the side shoots.
- **Strong apical dominance** (pines, firs, most conifers): one tall, straight leader,
  short side branches, a narrow conical crown. These trees compete upward for light.
- **Weak apical dominance** (maples, oaks, many broadleaf trees): the leader is soon
  matched by side limbs, giving a broad, rounded, spreading crown that tolerates and
  casts more shade.

Decide which habit a species has *before* touching parameters; it determines the trunk
straightness, branch angles and the shape of the canopy proxy.

---

## 2. Procedural modeling and canopy guides in Blender

**(added)** Mtree (now maintained as the **Modular Tree** extension, a fork of Maxime
Herpin's add-on, Blender 4.3+) is a node-based tree generator. In a Node Editor set to the
Mtree tree type you chain **Tree Mesher → Trunk → Branches**, then press **Generate Tree**
on the Tree Mesher node. Exact parameter names differ between versions, so treat the
names below as descriptive.

### Step 1 – Generate the trunk

1. Add a **Tree Mesher** node and a **Trunk** node, connect them and generate.
2. Shape the trunk: set the **base radius/thickness** and the **upward attraction
   (up-traction)** so it stands straighter (strong apical dominance) or wanders more
   (weak).

### Step 2 – Simplify the branches for a stylized look

- Add a **Branches** node. Focus only on the few **big limbs that drive the silhouette**.
- **Zero out the secondary split/branching** settings that would spawn twigs. Leaves will
  hide the fine detail anyway, and twigs cost triangles.
- Tune **length, density (amount), start/end range along the parent, and angle**. Aim for
  a middle ground: too little gravity looks stiff and artificial, too much looks droopy
  and weeping (unless you are making a willow).

### Step 3 – Split zones for tapering

One Branches node applies one set of values everywhere. To get the bonsai taper, chain
**several Branches nodes from the trunk**, each with its own start/end range:
- a lower node (e.g. spawning in the 0.2–0.5 range of the trunk) with longer, thicker,
  more horizontal limbs,
- an upper node (e.g. 0.5–0.9) with shorter, thinner, more upward limbs.

### Step 4 – Fake the nebari (roots)

Mtree has no root node, so abuse a branch node:
- spawn range **0.0–0.05** (the very bottom of the trunk),
- **high intensity/density** so several roots appear,
- a **slightly downward start angle** so they dive into the ground,
- **up-traction set outward/negative** so they spread along the ground instead of curving
  up.

Sink the base slightly below the terrain in-engine so the root ends disappear into the
ground.

### Step 5 – Decimate

Procedural output is dense. Add a **Decimate** modifier (Collapse mode, lower the ratio)
until the triangle count fits your budget, then apply it. **(added)** With low-res pixel
rendering you can go very low; check the silhouette from the in-game camera distance,
not up close. Apply the modifier (or enable "Apply Modifiers" on export) before exporting
to glTF.

### Step 6 – Build the leaf-spawning proxy mesh

This mesh is never seen directly; it defines **where leaves go and what shape the crown
has**.
- Add low-poly **icospheres** (subdivision 1–2) and flatten, halve, scale and taper them
  into clumps around the ends of the big limbs. A conifer becomes stacked, flattened
  cones; a maple becomes a few broad, flattened blobs.
- **Join** them into one object (`Ctrl+J`). One mesh lets Godot scatter leaves evenly over
  the whole crown in a single pass.
- **(added)** Keep the faces roughly even in size: Godot's surface populate is weighted by
  area, but very stretched triangles still give patchy results. Recalculate normals
  outward (`Shift+N`) because the leaf cards align to them.
- Export the trunk and the proxy as **separate meshes** (separate objects in one glTF is
  fine) so Godot can treat them separately.

---

## 3. Godot setup, shaders and "juice"

### Scene structure

```
Tree (Node3D)                       # saved as its own scene, e.g. tree_maple.tscn
├── Trunk (MeshInstance3D)          # toon shader
├── CanopyProxy (MeshInstance3D)    # cast_shadow = Shadows Only
└── Leaves (MultiMeshInstance3D)    # leaf-card shader, cast_shadow = Off
```

Import the `.glb`, then right-click → **New Inherited Scene** (or instance it into a new
scene) so you can add nodes and materials without touching the imported file. Apply the
world's **toon shader** to the trunk so it gets the same banded lighting and outlines as
everything else.

### Leaf cards via MultiMeshInstance3D

1. Add a `MultiMeshInstance3D`, create a new `MultiMesh` on it and give it a **QuadMesh**
   as the mesh.
2. **(added)** With the node selected, use the toolbar's **MultiMesh → Populate Surface**:
   - *Target Surface*: the `CanopyProxy`,
   - *Source Mesh*: the `MultiMeshInstance3D` itself (its quad),
   - *Mesh Up Axis*: the quad's facing axis (Z for a QuadMesh),
   - *Random Rotation / Tilt / Scale*: add some of each so the cards don't line up,
   - *Amount*: the leaf count.
   Re-run it whenever you change the proxy. The positions are baked into the MultiMesh
   resource.

### Leaf texture and alpha cutout

- Make a **white leaf silhouette**: in Krita (or any editor) remove the background,
  then fill the leaf with white and keep the alpha. White lets one texture be tinted any
  colour in the shader (spring green, autumn orange, flowers…).
- In the material, feed it into **Albedo**, enable **Alpha Scissor** (not Alpha Blend) and
  set the threshold (~0.5) to trim the quad's transparent border. Scissor writes depth and
  sorts correctly; true transparency on hundreds of overlapping cards would sort badly
  and cost more.
- Multiply by a **green tint** uniform. Turn off back-face culling so cards are visible
  from both sides.

### Quad size trade-off

- **Too big**: cards are clearly flat planes, and they slice through each other and the
  trunk visibly as the camera moves.
- **Too small**: you need many more instances to cover the crown, and gaps expose the
  shape of the proxy blob underneath.
Tune card size and amount together, from the game camera's distance.

### Vertex sway

Rotate each card back and forth in the vertex shader. Give each instance its own phase so
the canopy ripples instead of moving in lockstep, and offset the rotation **pivot** (e.g.
to the card's top edge or toward the branch) so the leaf swings like it's hanging rather
than spinning around its centre.

**(added)** A sketch of the leaf-card shader:

```glsl
shader_type spatial;
render_mode cull_disabled;

uniform sampler2D leaf_tex : source_color, filter_nearest;
uniform vec4 tint : source_color = vec4(0.35, 0.65, 0.25, 1.0);
uniform float alpha_cutoff = 0.5;
uniform float sway_angle = 0.25;      // radians
uniform float sway_speed = 1.5;
uniform vec3 pivot = vec3(0.0, 0.5, 0.0); // local-space pivot (top edge of a 1x1 quad)

mat3 rot_axis(vec3 a, float t) {
    a = normalize(a);
    float s = sin(t), c = cos(t), oc = 1.0 - c;
    return mat3(
        vec3(oc*a.x*a.x + c,     oc*a.x*a.y + a.z*s, oc*a.z*a.x - a.y*s),
        vec3(oc*a.x*a.y - a.z*s, oc*a.y*a.y + c,     oc*a.y*a.z + a.x*s),
        vec3(oc*a.z*a.x + a.y*s, oc*a.y*a.z - a.x*s, oc*a.z*a.z + c));
}

void vertex() {
    // Per-instance phase from the instance's world position.
    vec3 origin = MODEL_MATRIX[3].xyz;
    float phase = dot(origin, vec3(1.7, 3.1, 2.3));
    float angle = sin(TIME * sway_speed + phase) * sway_angle;
    mat3 r = rot_axis(vec3(1.0, 0.0, 0.0), angle);
    VERTEX = r * (VERTEX - pivot) + pivot;
    NORMAL = r * NORMAL;
}

void fragment() {
    vec4 tex = texture(leaf_tex, UV);
    ALBEDO = tex.rgb * tint.rgb;
    ALPHA = tex.a;
    ALPHA_SCISSOR_THRESHOLD = alpha_cutoff;
}
```

**(added)** For toon lighting, many stylized-foliage setups also replace each card's
normal with the direction from the canopy centre to the vertex (a "spherical normal"), so
the crown shades like one soft ball instead of a scatter of flat cards. Pass the canopy
centre as a uniform and set `NORMAL` from it in `vertex()`.

### Shadow-flicker workaround

Problem: swaying cards move in and out of the toon shader's light/shadow thresholds, and
they shadow each other, so interior leaves **flicker** between bands.

Dylearn's fix:
1. Set the leaves' `MultiMeshInstance3D` **Cast Shadow → Off**.
2. Make the `CanopyProxy` visible again with **Cast Shadow → Shadows Only**.

The ground (and the leaves) now receive a stable, blob-shaped shadow from the proxy that
doesn't animate, and the moving cards no longer shadow each other. In code:
`$Leaves.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_OFF` and
`$CanopyProxy.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_SHADOWS_ONLY`.

### Variety and reuse

- Add a **second MultiMesh** on the same proxy (fewer instances) with another texture
  through the same shader: alternate leaf shapes, blossoms, pinecones, fruit. Different
  tints per instance (via `INSTANCE_CUSTOM` or a hash of the position) break up the
  uniform green.
- The **proxy-spawning trick is reusable**: scatter cards over a wall-hugging proxy for
  vines and ivy, over a low dome for bushes, or along a strip for hedges.

### Falling-leaf particles

- Use `GPUParticles3D` with a `ParticleProcessMaterial`: an emission box or sphere the
  size of the crown, gravity pulling down, low initial velocity, some angular velocity,
  and a lifetime long enough to reach the ground. Use the same white leaf texture and
  tint.
- A leaf spinning around its own centre looks like a flat coin. The trick (from a Reddit
  r/gamedev thread on "lazy falling leaves" in Godot) is to **offset the sprite from its
  rotation pivot**: the leaf then orbits that offset point while it spins, which reads
  as fluttering and drifting.
- **(added)** In Godot 4 you can do this by setting the QuadMesh's `center_offset` (e.g.
  `(0.3, 0, 0)`) so the mesh no longer sits on the particle's pivot. Randomize fall speed,
  spin speed and the offset per particle so no two leaves move the same way.

---

## 4. Composition and worldbuilding

- **Forest bulk**: keep most trees simple and consistent (a few variants of one
  species, scaled and rotated). Uniformity makes a forest read as one cohesive mass and
  keeps the draw cost predictable.
- **Landmarks**: save unusual, sculptural trees (a twisted pine on a cliff, a giant dead
  oak, a blossoming tree in a clearing) for **focal points**. Their contrast with the
  uniform forest draws the eye, helps navigation, and can tell a story about the place.

---

## Quick checklist

- [ ] Decided the species' growth habit (strong vs. weak apical dominance).
- [ ] Trunk tapers; a few big limbs only; secondary splits zeroed.
- [ ] Separate lower/upper branch zones for taper.
- [ ] Fake nebari from a 0.0–0.05 branch node, sunk into the ground.
- [ ] Decimated to budget and checked from the game camera.
- [ ] Joined, low-poly canopy proxy with outward normals, exported separately.
- [ ] Trunk uses the world toon shader.
- [ ] Leaves: MultiMesh of quads populated on the proxy; white texture, alpha scissor,
      tint, cull disabled.
- [ ] Per-instance sway with an offset pivot.
- [ ] Leaves cast no shadow; proxy set to Shadows Only.
- [ ] Extra cards for variety; falling leaves with offset pivot.
- [ ] Simple trees for forests, special trees for landmarks.

## Further reading (added)

- Video summary / chapter list: [Creating stylized trees in Godot for my 3D pixel art game](https://videohighlight.com/v/8pBMvbwhcwE)
- Mtree / Modular Tree extension: [extensions.blender.org/add-ons/modular-tree](https://extensions.blender.org/add-ons/modular-tree/)
- Godot docs, foliage shading: [Making trees](https://docs.godotengine.org/en/latest/tutorials/shaders/making_trees.html)
- Pivot-offset falling leaves: [r/gamedev "How to make lazy falling leaves as particles in Godot"](https://www.reddit.com/r/gamedev/comments/dznn5x/how_to_make_lazy_falling_leaves_as_particles_in/)
- Similar technique: [GameDev.net – An easy way to make falling leaves](https://gamedev.net/tutorials/programming/general-and-gameplay-programming/an-easy-way-to-make-falling-leaves-r5249)
- Shader alternatives: [Godot Shaders – Falling leaf shader](https://godotshaders.com/shader/falling-leaf-shader/), [Wind-driven falling particles](https://godotshaders.com/shader/wind-driven-falling-particles-leaves-petals-feathers/)
