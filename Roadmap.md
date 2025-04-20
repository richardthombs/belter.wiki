```mermaid
graph LR;
    A1[Asteroids - Movement];
    A2[Asteroids - Collisions];
    S1[Ships - Movement];
    S2[Ships - Collisions];
    S3[Ships - Damage];
    I1[Infrastructure - Basic Connectivity];
    I2[Infrastructure - Network Object Culling];
    I3[Infrastructure - Decompose Game Server];
    A1 --> A2;
    I1 --> I2;
    I2 --> I3;
    S1 --> S2;
    S2 --> S3;
    I1 --> A1;
    I1 --> S1;
```

# Milestones

## A1 - Asteroids - Movement
- A field of asteroids of random shapes and sizes
- Moving with a variety of speeds
- Asteroids are 2D concave polygons with 12 points
- Game server updates positions
- Game server sends the position of all asteroids to all game clients
- Game client renders asteroids at the specified locations
- No collision detection

## A2 - Asteroids - Collisions
- Collision between asteroids
- Collision detection based on the asteroids' radius (circles overlapping)
- Add a density property
- Size & density determines mass
- Speed & mass determines kinetic energy
- When two asteroids collide the kinetic energy of the collision increases their "fracture damage"
- Add a fracture damage property
- When an asteroid's fracture threshold is exceeded, it will be broken into 2-3 smaller pieces
- Each piece will be randomly sized and the total size will match the original asteroid's size
- Each piece will inherit the density of the original asteroid

## I1 - Infrastructure - Basic Connectivity
- Single dedicated game server
- All game clients connect to it
- Dumb broadcast of all entities to all clients
- Clients send keypresses to game server

## I2 - Infrastructure - Network Object Culling
- Game server sends each client a customised set of entity updates based on the ship's position and the client's viewport size

## I3 - Infrastructure - Decompose Game Server
- The game server is broken apart into separate networked components implemented as container instances.
- This tier is all about getting the separation working.
- Performance is likely to be worse because of all the data being sent back and forth between the services.
- Game service
  - Implements the game rules and physics
  - Receives current entity state from the state service
  - Sends updated entities back to the state service
- State service
  - Receives entity updates from game service
  - Receives player keypress information from proxy service
- Proxy service
  - Only part of the system exposed to game clients
  - Receives keypresses from game clients and sends them to the state service
  - Receives entity updates from the state service and sends them to the game clients

## S1 - Ships - Movement
- Ship created when client connects
- Ship positioned randomly
- Ship destroyed when player disconnects
- W & S for main engine and retros
- A & D for rotational thrusters
- No automatic deceleration
- Main engine thrust > retro thrust
- Faster to use main engine to slow down, but you have to take into account the time it would take to rotate

## S2 - Ships - Collisions
- Colliding with asteroids
- Colliding with ships
- At low relative velocities no collision occurs and ships can pass through asteroids and other ships
- At higher velocities the ship is destroyed

## S3 - Ships - Ship Damage
- During collisions, the kinetic energy of the impact is calculated
- The rest is transferred as damage to the ship
- Once the ship's damage threshold is exceeded, the ship is destroyed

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
