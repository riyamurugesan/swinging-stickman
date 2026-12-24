# Swinging Stickman



https://github.com/user-attachments/assets/aba91462-2ef9-4803-911b-ced1ac75dee7


An interactive 2D animation built from scratch using HTML5 Canvas and JavaScript for UNC Chapel Hill's COMP 590 (VR and Game Development). It implements a deterministic game loop with user interaction and hierarchical transformations to bring a simple swinging game to life!

### Game Setup

Clone the repository:

```
git clone https://github.com/riyamurugesan/swinging-stickman.git
```
Open `index.html` and prepare to swing!

### Controls

• ↑ / ↓ Arrows: Increase or decrease the stickman's swing speed to adjust the difficulty.

• Spacebar: Hit right at the top of his forward swing to make him smile BIG — miss the timing and he frowns :( .

### What It Demonstrates

• **Fixed-Timestep, Variable-Rendering Loop:** Decouples physics/animation updates from frame rendering for smooth, consistent motion across different refresh rates.

• **Hierarchical Transformations:** Nested rotations and translations (`save()`/`restore()`) so limbs and facial expressions move together naturally.

