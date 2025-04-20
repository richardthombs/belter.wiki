```mermaid
graph LR;
    A1[Asteroid field];
    A2[Asteroid collisions];
    S1[Player ship];
    S2[Ship controls];
    S3[Projectile weapons];
    S4[Ship collisions];
    S5[Shields];
    I1[Infrastructure V1];
    I2[Infrastructure V2];
    I3[Infrastructure V3];
    I4[Player login];
    I1 --> A1;
    A1 --> A2;
    I1 --> S1;
    S1 --> S2;
    S2 --> S3;
    S2 --> I2;
    S3 --> S4;
    S4 --> S5;
    I1 --> I2;
    I2 --> I3;
    S1 --> I4;
    I1 --> I4;
```

# Milestones

## A1 - Asteroid field
- A field of asteroids of random shapes and sizes
- Moving and rotating with a variety of speeds
- Asteroids are 2D concave polygons with 12 points
- Game server updates positions and rotations
- Game server sends position updates to all game clients with all positions (not just those visible)
- Game client renders asteroids at the specified locations and rotations
- No collision detection

## A2 - Asteroid collision
- Collision between asteroids - collision detection based on the asteroids' radius (circles overlapping)
- Size & density give mass
- Speed & mass give kinetic energy
- KE determines how much mass will be vaporised (removing mass from the asteroid and reducing its size)
- If an asteroid loses all its mass it will be destroyed
- KE also increases the asteroid's "fracture energy" and when a threshold is reached, the asteroid will split into N smaller pieces, the total mass equaling the original asteroid's mass.

## I1 - Infrastructure V1
- Single dedicated game server
- All game clients connect to it
- Dumb broadcast of all entities to all clients
- Clients send keypresses to game server

## I2 - Infrastructure V2
- Game client subscribes to entity updates for a given volume of space
- As player moves through space the game client updates the subscription
- Server update contains entities within that volume only
- Not technically a stream as each update is a full dump of the entities in the region rather than those which have changed since the last update

## I3 - Infrastructure V3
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

## I4 - Player login
- Some form of obtaining a user identity prior to launching the game client
- In future this will allow the ship to be associated with the player and persisted across game sessions
- For now it will be just a way of providing a unique yet persistent identifier for each game server connection

## S1 - Player ship
- Ship created when player connects
- Ship positioned randomly
- Ship associated with player connection
- Ship destroyed after a delay when player disconnects

## S2 - Ship controls
- W & S for main engine and retros
- A & D for rotational thrusters
- No automatic deacceleration, must use thrusters (rotational too?)
- Main engine thrust > retro thrust > rotational thrust
- Faster to use main engine to slow down, but you have to take into account the time it would take to rotate

## S3 - Projectile weapons
- Spacebar to fire
- Bullets inherit velocity of ship
- Bullet + Asteroid collision detection
- Impacts build up some sort of "fracture energy" inside the asteroid
- Once a fracture threshold has been reached, the asteroid will split into N pieces, each 1/Nth the size of the original

## S4 - Ship collisions
- Colliding with asteroid
- Colliding with projectile
- Both kinetic energy based

## S5 - Shields
- Shield can absorb a certain amount of kinetic energy
- Energy must be radiated back to space over time
- If shield threshold is exceeded, shield fails
- Remaining kinetic energy damages ship

## P1 - Physics V1
- Collision detection between two polygons
- Is point inside polygon?

---

# Stretch goals

## Asteroid complex composition
- Asteroids can be composed of multiple materials, specified by volume. Eg 100m3 of iron, 500m3 of ice.
- Each material has its own density: mass = density x volume.
- Initial materials: iron, ice
- Mass of asteroid is sum of the masses of each material.
- When two asteroids combine, the mass of their materials are added together.
- When an asteroid breaks apart the materials will be randomly distributed between the pieces, so there is a chance that you might get a 100% iron asteroid breaking off from a 50/50 iron/water mixed asteroid.
- During mining, when a chunk breaks off it will always be 100% pure.
- The composition of the chunk is random based on the composition of the asteroid by volume. Eg a 100m3 of iron and 500m3 of ice means a 1/6 chance of getting an iron chunk and a 5/6 chance of getting an ice chunk.

## Asteroid mining V1
- Mining an asteroid causes small "chunks" to break off
- Chunks will inherit the velocity of the original asteroid, with a very slight random element so that they start to drift away
- Chunks do not collide with each other
- Chunks do not collide with ships (maybe only particularly high-speed collisions)
- Chunks can be retrieved by a ship by flying over it

## Ship loadout V1
- Hull size gives loadout points
- Spend loadout points to enhance various ship properties
  - Mining
  - Cargo
  - Power
  - Engine / Retro / RCS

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
