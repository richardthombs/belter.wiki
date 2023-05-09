# Vision
A multi-player asteroid game built to explore the technical challenges of a dynamically scaled backend.


# Design log

## 1 - Graphics and fidelity are secondary to the technology
This is intended to be a learning exercise, not a polished game. It is OK to look rubbish, to have a poor user interface and be generally crappy so long as the game demonstrates the necessary ability to scale.


# Roadmap

```mermaid
graph LR;
    A[Asteroid field T0];
    B[Asteroid field T1];
    C[Asteroid collision T0];
    D[Player ship T0];
    E[Ship controls T0];
    F[Projectile weapons T0];
    G[Shields T0];
    A --> B;
    A --> C;
    C --> B;
    C --> F;
    D --> E;
    E --> F;

```

# Milestones

## Asteroid field T0
- A field of asteroids of random shapes and sizes
- Moving and rotating with a variety of speeds
- Game server updates positions and rotations
- Game server updates game clients with all positions (not just those visible)
- Game client renders asteroids at the specified locations and rotations
- No collision detection

## Asteroid collision T0
- Collision between asteroids - collision detection based on the asteroids' radius (circles overlapping)
- Asteroids below a certain threshold will be fully destroyed on impact
- Size & density give mass
- Speed & mass give kinetic energy
- KE determines how much mass will be vapourised, which in turn decreases the size of the asteroid
- KE also increases the asteroid's "fracture energy" and when a threshold is reached, the rock will split into N pieces
- TODO: How to calculate the post-impact velocities of all asteroids?
- TODO: Will collision detection have to be disabled for these rocks for a small amount of time to allow them a chance to separate?

## Player ship T0
- Ship created when player connects
- Ship positioned randomly
- Ship associated with player connection
- Ship destroyed after a delay when player disconnects

## Ship controls T0
- W & S for main engine and retros
- A & D for rotational thrusters
- No automatic deacceleration, must use thrusters (rotational too?)
- Main engine thrust > retro thrust > rotational thrust
- Faster to use main engine to slow down, but you have to take into account the time it would take to rotate

## Projectile weapons T0
- Spacebar to fire
- Bullets inherit velocity of ship
- Bullet + Asteroid collision detection
- Impacts build up some sort of "fracture energy" inside the asteroid
- Once a fracture threshold has been reached, the asteroid will split into N pieces, each 1/Nth the size of the original

## Shields T0
- Shield can absorb a certain amount of kinetic energy
- Energy must be radiated back to space over time
- If shield threshold is exceeded, shield fails
- Remaining kinetic energy damages ship

## Ship customisation T0
- Colour
- Pick between a few ship types (fast, agile, low DPS, small shield vs slow lumbering, high DPS, large shield?)
- Parameterise ship characteristics
  - Main / Retro / Rotational thruster power
  - Bullet damage
  - Shield capacity
  - Energy radiators

## Ship customisation T1
- Earn credits for each asteroid split or destroyed
- Spend credits on boosting ship stats
  - Main / Retro / Rotational thruster power
  - Bullet damage
  - Shield capacity
  - Energy radiators

## Persistence T0
- Asteroid field persisted
  - Position & velocity
  - Rotation & rotational speed
  - Fracture energy
- Player information not persisted

## Persistence T1
- Player information persisted
  - Ship position & velocity
  - Ship rotation & rotational speed
  - Ship customisation
  - Credit balance
- Bullets persisted
  - Position & velocity
  - Damage
  - Owner
