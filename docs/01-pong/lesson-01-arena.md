# Lesson 1 — Editor tour + arena

**Goal:** See a static Pong court (background, top/bottom walls, center line) when you press Play.

**No scripts yet.** This lesson is only about the **Scene Tree** and **nodes**.

## Concepts (read once)

- A **scene** is a tree of nodes saved as a `.tscn` file.
- **Node2D** is a 2D position in the world (good root for a game level).
- **ColorRect** draws a colored rectangle. We use it as temporary art (no sprites needed).
- The **Inspector** (right) edits the selected node’s properties.
- Coordinates: `(0, 0)` is the **top-left** of the game window. X goes right, Y goes down.

Our window size is **960 × 540** (set in Project Settings).

## Steps in Godot

### A. Open the project

1. Start **Godot 4.7.2**.
2. **Import** → browse to this repo’s folder `Pong` → select `project.godot` → Import & Edit.
3. In the FileSystem dock you should see `scenes/main.tscn`.
4. Double-click `scenes/main.tscn`. The root node should be named `Main` (type Node2D).

### B. 30-second editor map

| Area | What it is |
| --- | --- |
| Center | 2D viewport (what the game looks like) |
| Left (Scene) | Node tree for this scene |
| Left (FileSystem) | Project files |
| Right (Inspector) | Properties of the selected node |
| Top Play button / F5 | Run the main scene |

### C. Add a background

1. Select `Main`.
2. Click the **+** (Add Child Node) → search `ColorRect` → Create. Rename it to `Background`.
3. In the Inspector:
   - **Layout → Transform → Position:** `x = 0`, `y = 0`
   - **Layout → Transform → Size:** `x = 960`, `y = 540`
   - **Mouse → Filter:** `Ignore` (so it never steals clicks later)
   - **Color:** dark gray/blue, e.g. `#1a1f2b`
4. Press **F5** (or Play). Godot may ask to confirm the main scene — choose `scenes/main.tscn`.
5. You should see a solid dark rectangle. Close the game window.

### D. Add top and bottom walls

1. Add another `ColorRect` under `Main`. Name it `WallTop`.
   - Position: `(0, 0)`
   - Size: `(960, 16)`
   - Color: light, e.g. `#e8ecf4`
2. Add `WallBottom`:
   - Position: `(0, 524)`  ← 540 − 16 = 524
   - Size: `(960, 16)`
   - Color: same as top
3. Run again (**F5**). You should see a dark court with a light bar at the top and bottom.

### E. Add the center divider

1. Add `ColorRect` named `Divider`.
   - Position: `(478, 20)`  ← roughly centered (960/2 − 2)
   - Size: `(4, 500)`
   - Color: `#e8ecf4` with alpha ~0.35 if you like a softer line
2. Run again. This is your arena sketch.

### F. Save

- **Ctrl+S** to save `main.tscn`.

## Checkpoint (reply in chat)

Answer in your own words (short is fine):

1. What is the difference between the **Scene** dock and the **FileSystem** dock?
2. Why is the bottom wall’s Y position `524` and not `540`?
3. Screenshot or describe what you see when you press Play.

When those feel clear, say **“Lesson 1 done”** and we start **Lesson 2: first paddle + movement**.
