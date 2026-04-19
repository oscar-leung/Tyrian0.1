# Tyrian 0.1

> A vertical-scrolling shooter in Java + OpenGL, built as a two-person summer project.

A from-scratch implementation of a Tyrian-style arcade shooter, written in Java on top of JOGL (Java bindings for OpenGL). Built as a collaborative summer project in 2018 to learn game-loop architecture, OpenGL fundamentals, and classic game-programming patterns.

## Why we built it

Neither of us had written a real-time game before. Tyrian was a good target: complex enough to force us to think about sprite batching, collision, animation, and sound, but scoped small enough that two people could get something playable in a summer. Building it from raw OpenGL (no Unity, no libGDX) was deliberate — we wanted to understand what a game engine actually does.

## When

Summer 2018, with minor follow-up commits into early 2020.

## Authors

- **Ziwei Wu** — primary engine work (animation loading, enemy spawning, level loader, builder-pattern refactor)
- **Oscar Leung** — collaborator (me — pair-programmed core systems, contributed to player/projectile code and testing)

## Credits (assets)

- Sprites: original *Tyrian* arcade game
- Music and voices: *JoJo's Bizarre Adventure*
- Laser sound: YouTube

*(Assets are used for educational purposes; this project is not affiliated with or endorsed by the original copyright holders.)*

## What it does

- Vertical-scrolling shooter with a player ship, projectiles, stationary and moving enemies, bosses, and a scrolling parallax background
- Keyboard controls with pause/resume and menu navigation
- Sprite-based animation system with per-frame hitboxes
- AABB collision with damage + invulnerability frames
- TGA image loading for sprites and backgrounds
- Sound effects and background music

## Controls

| Key     | Action            |
|---------|-------------------|
| `W`     | Move up           |
| `A`     | Move left         |
| `S`     | Move down         |
| `D`     | Move right        |
| `L`     | Shoot             |
| `Enter` | Pause / unpause   |
| `Esc`   | Back / menu out   |

## Tech stack & patterns

- **Java** (pre-modules, Java 8 era)
- **JOGL** ([Java OpenGL bindings](https://jogamp.org/jogl/www/)) for rendering — `jogl.jar` is bundled in the repo
- **Custom asset loaders** for TGA images and animation frames
- **Builder pattern** for complex entity construction (`PlayerBuilder`, enemy builders)
- **AABB collision** via a `DamagableDrawableAABB` base class hierarchy
- **Level loader** reading definition files to spawn enemies, bosses, and backgrounds

## What I learned

- **Why game loops look the way they do.** A fixed-timestep update + a variable-timestep render, plus carefully passing `deltaTimeMS` through every entity, is non-negotiable once you have collision and physics.
- **OpenGL is a state machine, and that's a footgun.** Leaving a texture bound or a blend state wrong silently breaks rendering several frames later; we ended up with strict "push state, draw, pop state" discipline everywhere.
- **The builder pattern earns its keep** when you have entities with ten-plus construction parameters — constructors become unreadable quickly.
- **Premature optimization vs. real optimization.** Early on we tried to optimize projectile spawning; profiling showed the actual bottleneck was sprite loading. We ended up precomputing animation frames at load time.
- **Collaborative Java on a single codebase.** Dividing work cleanly along class boundaries, resolving merge conflicts in large generated XMLs, and agreeing on formatting — all boring, all important.

## Repo layout

```
src/                  # All Java source (23 files)
  AnimationLoader.java, AnimationData.java, AnimationDef.java, FrameDef.java
  AABB.java, DrawableAABB.java, DamagableDrawableAABB.java
  Player.java, Enemy.java, StationaryEnemy.java, SideSweeper.java
  Boss.java, Projectile.java, Camera.java, Level.java, LevelLoader.java
  Sound.java, BackgroundDef.java, BackgroundLoader.java, BGTile.java
  Letter.java, JavaTemplate.java
Player/               # Player sprites (TGA)
Enemies/              # Enemy sprites
Boss/                 # Boss sprites
Projectiles/          # Projectile sprites
BGTGA/ + TGA/         # Background + misc TGA assets
Sounds/               # Sound effects + music
jogl.jar              # JOGL runtime (bundled)
```

## Running

This repo was originally run from Eclipse on 64-bit Windows with `jogl.jar` on the classpath. To run today you'd need a matching JOGL build for your OS and a JDK that still supports it — JOGL has not kept pace with modern JDKs, so expect some fiddling.

## Status

Archived as a learning artifact. Kept here as an honest record of what a first serious game-programming project looks like.

---

Co-maintained historically with **Ziwei Wu**. Repo hosted by **Oscar Leung** — [github.com/oscar-leung](https://github.com/oscar-leung)
