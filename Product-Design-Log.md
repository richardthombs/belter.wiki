# Vision
A multi-player asteroid game built to explore the technical challenges of a dynamically scaled backend.


# Design log

## 1 - Graphics and fidelity are secondary to the technology
This is intended to be a learning exercise, not a polished game. It is OK to look rubbish, to have a poor user interface and be generally crappy so long as the game demonstrates the necessary ability to scale.


# Roadmap

```mermaid
graph LR;
    A1[Asteroid field];
    A2[Asteroid collisions];
    A3[Asteroid composition];
    P1[Player ship];
    P2[Ship controls];
    P3[Projectile weapons];
    P4[Ship collisions]
    P5[Shields];
    H[Client streaming];
    I1[Infrastructure V1];
    I2[Infrastructure V2];
    I1 --> A1;
    A1 --> A2;
    A2 --> A3;
    A2 --> F;
    P1 --> P2;
    P2 --> P3;
    P4 --> P5
    I1 --> H;
    H --> I2;

```

# Milestones

## A1 - Asteroid field
- A field of asteroids of random shapes and sizes
- Moving and rotating with a variety of speeds
- Game server updates positions and rotations
- Game server updates game clients with all positions (not just those visible)
- Game client renders asteroids at the specified locations and rotations
- No collision detection

## A2 - Asteroid collision
- Collision between asteroids - collision detection based on the asteroids' radius (circles overlapping)
- Asteroids below a certain threshold will be fully destroyed on impact
- Size & density give mass
- Speed & mass give kinetic energy
- KE determines how much mass will be vapourised, which in turn decreases the size of the asteroid
- KE also increases the asteroid's "fracture energy" and when a threshold is reached, the rock will split into N pieces
- TODO: How to calculate the post-impact velocities of all asteroids?
- TODO: Will collision detection have to be disabled for these rocks for a small amount of time to allow them a chance to separate?

## A3 - Asteroid complex composition
- Asteroids can be composed of multiple materials, specified by volume. Eg 100m3 of iron, 500m3 of water
- Each material has its own density: mass = density x volume
- Mass of asteroid is sum of the masses of each material
- When two asteroids combine, the mass of their materials are added together
- When an asteroid breaks apart the materials will be randomly distributed between the pieces, so there is a chance that you might get a 100% iron asteroid breaking off from a 50/50 iron/water mixed asteroid.

## Client streaming
- Game client subscribes to entity updates for a given volume of space
- As player moves through space the game client updates the subscription
- Server update contains entities within that volume only
- Not technically a stream as each update is a full dump of the entities in the region rather than those which have changed since the last update

## I1 - Infrastructure V1
- Single dedicated game server
- All game clients connect to it
- Dumb broadcast of all entities to all clients
- Clients send keypresses to game server

## I2 - Infrastructure V2
- The dedicated game server is broken apart into separate, networked components implemented as container instances
- Game service
  - Implements the game rules for a given volume of space (initially all space as there will only be 1 instance)
  - As entity state is updated, sends those updates to the State service
  - Subscribes to updates for the volume of space it is responsible for (plus some overlap so collision detection works at the edges?)
  - THINK: This would mean a constant stream of updates between GS and SS even though the GS technically knows everything about the entities already
- State service
  - Receives updates from game servers
  - Responsible for tracking entity subscriptions and sending updates as appropriate
  - Ultimately will be responsible for persisting data, but not at T0
- Proxy service
  - Responsible for communicating with game clients
  - Proxies keypresses and sends them to the appropriate game service
  - Proxies entity subscriptions between the game client and the state service

## Player login
- Some form of obtaining a user identity prior to launching the game client
- In future this will allow the ship to be associated with the player and persisted across game sessions
- For now it will be just a way of providing a unique identifier for each game server connection

## P1 - Player ship
- Ship created when player connects
- Ship positioned randomly
- Ship associated with player connection
- Ship destroyed after a delay when player disconnects

## P2 - Ship controls
- W & S for main engine and retros
- A & D for rotational thrusters
- No automatic deacceleration, must use thrusters (rotational too?)
- Main engine thrust > retro thrust > rotational thrust
- Faster to use main engine to slow down, but you have to take into account the time it would take to rotate

## P3 - Projectile weapons
- Spacebar to fire
- Bullets inherit velocity of ship
- Bullet + Asteroid collision detection
- Impacts build up some sort of "fracture energy" inside the asteroid
- Once a fracture threshold has been reached, the asteroid will split into N pieces, each 1/Nth the size of the original

## P4 - Ship collisions
- Colliding with asteroid
- Colliding with projectile
- Both kinetic energy based

## P5 - Shields
- Shield can absorb a certain amount of kinetic energy
- Energy must be radiated back to space over time
- If shield threshold is exceeded, shield fails
- Remaining kinetic energy damages ship

---

## Ship customisation V1
- Colour
- Pick between a few ship types (fast, agile, low DPS, small shield vs slow lumbering, high DPS, large shield?)
- Parameterise ship characteristics
  - Main / Retro / Rotational thruster power
  - Bullet damage
  - Shield capacity
  - Energy radiators

## Ship customisation V2
- Earn credits for each asteroid split or destroyed
- Spend credits on boosting ship stats
  - Main / Retro / Rotational thruster power
  - Bullet damage
  - Shield capacity
  - Energy radiators

## Persistence V1
- Asteroid field persisted
  - Position & velocity
  - Rotation & rotational speed
  - Fracture energy
- Player information not persisted

## Persistence V2
- Player information persisted
  - Ship position & velocity
  - Ship rotation & rotational speed
  - Ship customisation
  - Credit balance
- Bullets persisted
  - Position & velocity
  - Damage
  - Owner
