# Pixel Art Animation Tips

General tips for animating pixel art. These are general best practices. They are
**not** a summary of the video "The secrets to good Pixel Art animation! (Animation
tutorial)" (Pixel Overload), whose content couldn't be fetched.

See also: [pixel-art-guide-beginner-to-advanced.md](pixel-art-guide-beginner-to-advanced.md)
for drawing fundamentals and [godot-pixel-art-tips.md](godot-pixel-art-tips.md) for engine setup.

---

## 1. Plan before you draw

- **Decide the purpose**: an idle loop, a walk cycle and an attack each need different timing and frame counts.
- **Act it out or use reference**: film yourself or find reference footage. Real motion tells you where the weight goes.
- **Rough it first**: sketch the motion in one flat color (or as a stick figure) to get timing right before adding shading and detail. Fixing timing on a fully rendered sprite is slow.
- **Leave room on the canvas**: size the frame for the largest pose (weapon swings, jumps) so the sprite doesn't get clipped or need a different canvas size.

---

## 2. Key poses first, then in-betweens

- Draw the **key poses** (the frames that define the action: start, extreme, end) first.
- Add **in-betweens** only where the motion needs smoothing. In pixel art, fewer frames often look better and are cheaper to make.
- Typical frame counts:
  - Idle: 2–6 frames
  - Walk: 4–8 frames
  - Run: 6–8 frames
  - Attack: 3–6 frames (anticipation, strike, recovery)
  - Jump: separate rise, apex and fall frames (often 1–3 each)
  - Hit / hurt: 1–3 frames

---

## 3. Timing is the secret

- **Vary frame durations**. Holding every frame for the same time looks mechanical.
  - Hold **anticipation** and **impact** frames longer.
  - Make the fast part of a motion (the swing itself) just 1–2 short frames.
- **Ease in and ease out**: put more frames (or longer holds) near the start and end of a motion and fewer in the middle.
- A good starting point is 80–120 ms per frame for most actions, then adjust individual frames.
- Timing sells weight: heavy things accelerate slowly and stop hard; light things move quickly and settle softly.

---

## 4. Core animation principles, applied to pixels

### Anticipation
- Before a big action, move slightly in the opposite direction: crouch before a jump, pull back before a punch.
- Even 1 frame of anticipation makes an attack read much better.

### Squash and stretch
- Squash on landing or impact; stretch during fast movement.
- Keep the **volume** roughly constant: if it gets shorter, it gets wider.
- At small sizes, 1–2 pixels of squash is enough.

### Follow-through and overlapping action
- Loose parts (hair, capes, scarves, tails, ears) **lag behind** the body and keep moving after it stops.
- Offset them by 1–2 frames from the main motion.

### Arcs
- Most natural motion follows curved paths. Track a point (hand, head, weapon tip) across frames to check it moves in an arc, not a straight or jittery line.

### Smear frames
- For very fast motion, draw one frame where the object is stretched or blurred along its path (a smear, a streak or multiple copies).
- A weapon swing is often just: anticipation → smear → impact/hold → recovery.

### Secondary motion
- Small extra movements (blinking, breathing, a bobbing hat) make characters feel alive, especially in idles.

---

## 5. Common animations

### Idle
- Subtle breathing: the body moves up and down 1 pixel, the chest or shoulders rise.
- Add an occasional blink or look-around on a longer loop so it doesn't feel repetitive.
- Keep it subtle; a busy idle is distracting during gameplay.

### Walk cycle
- The basic poses: **contact** (both feet on the ground, legs apart), **down** (lowest point, weight on the front leg), **passing** (one leg passes the other), **up** (highest point).
- The head and body **bob** up and down: lowest on the down pose, highest on the up pose.
- Swing the arms opposite to the legs.
- Mirror the first half of the cycle for the second half (swap which leg is in front), changing colors so the near and far limbs stay distinct.

### Run cycle
- More forward lean, longer strides, bigger bob, and a frame where both feet are off the ground.
- Arms pump harder and bend more than in the walk.

### Attack
- **Anticipation → strike → follow-through → recovery.**
- Hold the impact frame slightly. Pair it with game feel (screen shake, hit-stop, flash) for extra punch.

### Jump
- Crouch (anticipation) → stretch on take-off → tucked or relaxed at the apex → stretch while falling → squash on landing.
- Often split into separate animations the game switches between based on vertical speed.

### Hit / death
- Flash white or red for 1–2 frames, and knock back or recoil the body.
- Death animations can be longer and more expressive since control is gone anyway.

---

## 6. Pixel-specific techniques

### Keep the sprite stable
- Anchor the character to the same point every frame (usually the feet or ground line) so it doesn't jitter.
- Keep shapes consistent between frames: the same head size, the same colors, the same outline thickness. Inconsistent pixels between frames look like flickering ("boiling").

### Sub-pixel animation
- Move something by **less than one pixel** by shifting colors instead of moving the shape: a midtone pixel gradually becoming highlight or shadow suggests a tiny shift.
- Great for breathing, blinking, gentle sways and slow rotation at low resolutions.

### Moving with color, not just shape
- Shading changes (a highlight sliding along a sword, a shadow growing) can carry motion without redrawing the whole silhouette.

### Readable silhouettes in motion
- Each key pose should read as a silhouette. If limbs overlap the body in a confusing way, adjust the pose.
- Distinguish near and far limbs with different shades.

### Loops
- For looping animations, make sure the last frame flows into the first. Preview on loop and watch for a hitch.

---

## 7. Workflow and tools

- Use **onion skinning** to see the previous and next frames while drawing.
- Use **layers** for separate parts (body, arms, weapon, effects) so you can retime or tweak them independently.
- Use **tags** for each animation (idle, walk, attack) in one file. Aseprite supports per-frame durations and tags that export directly into game engines.
- Preview at **1× scale** and at **game speed** often. What looks fine zoomed in can be too subtle or too busy in-game.
- Test in the actual game. Movement speed, camera and gameplay context change how animations feel, e.g. a walk cycle must match the character's movement speed to avoid sliding feet.

---

## Quick checklist

- [ ] Key poses read clearly as silhouettes
- [ ] Frame durations vary (anticipation and impact held longer)
- [ ] Anticipation before big actions
- [ ] Squash and stretch keep volume consistent
- [ ] Loose parts have follow-through
- [ ] Motion follows arcs
- [ ] Sprite anchored, with no jittering or boiling pixels
- [ ] Loops flow seamlessly
- [ ] Checked at 1× scale and game speed, in the actual game
