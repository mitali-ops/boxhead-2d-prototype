# BoxHead-Inspired 2D Top-Down Shooter Prototype

This project is a rapid gameplay prototype inspired by classic top-down shooters like BoxHead Zombies Must Die.
The focus of this prototype is on implementing core gameplay mechanics rather than visual polish.

---

## Core Requirements Implemented

- 8-direction player movement using keyboard input
- Mouse-based aiming with player rotation
- Projectile shooting towards the mouse cursor
- Enemies spawning in increasing waves from screen edges
- Enemies chasing the player
- Bullet–enemy collision and damage
- Enemy–player contact damage
- Player health system with Game Over condition
- Solid obstacles that block movement and bullets
- Game restart functionality

---

## Implementation Details

### Player Aiming and Shooting
The player rotates continuously to face the mouse cursor by calculating the direction vector from the player position to the mouse position in world space.
This direction is converted into an angle and applied to the player’s rotation.
Bullets are instantiated at a fire point and move in the player’s facing direction using normalized vectors.

---

### Enemy Spawning and Wave Logic
Enemies spawn from randomized positions along the edges of the game screen.
A wave manager increases the number of enemies per wave.
The next wave starts only after all enemies in the current wave are defeated.

---

### Damage Handling and Collision Detection
Damage is handled using Unity’s 2D collision system.
Bullets use trigger colliders to detect enemy hits and destroy enemies on impact.
Enemies damage the player when they collide with the player.
When the player’s health reaches zero, the game enters a Game Over state.

---

## Controls

- WASD – Move
- Mouse – Aim
- Left Click – Shoot
- R – Restart after Game Over

---

## Tools Used

- Engine: Unity (2D)
- Language: C#
