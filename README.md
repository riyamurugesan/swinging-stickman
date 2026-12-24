# Swinging Stickman

<img width="493" height="318" alt="Screenshot 2026-12-24 at 3 13 10 PM" src="https://github.com/user-attachments/assets/01a4d52c-2ee5-48c4-af5c-1cd0f4d13ee1" />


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

