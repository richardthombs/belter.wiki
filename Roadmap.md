```mermaid
graph LR;
    A1[Asteroids - Movement];
    A2[Asteroids - Collisions];
    A3[Asteroids - Fracturing];
    A4[Asteroids - Chunks];
    S1[Ships - Movement];
    S2[Ships - Collisions];
    S3[Ships - Damage];
    I1[Infrastructure - Basic Connectivity];
    I2[Infrastructure - Network Object Culling];
    I3[Infrastructure - Decompose Game Server];
    I4[Infrastructure - Multiple Game Service Instances];
    I5[Infrastructure - Internal Bandwidth Optimisation];
    I6[Infrastructure - Client Bandwidth Optimisation];
    G1[Gameplay - Basic UI];
    G2[Gameplay - Mining];
    A1 --> A2;
    A2 --> A3;
    A2 --> A4;
    A4 --> G2;
    I1 --> I2;
    I1 --> I3;
    I1 --> I5;
    I1 --> I6;
    I3 --> I4;
    S1 --> S2;
    S2 --> S3;
    G1 --> G2;
    I1 --> A1;
    I1 --> S1;
    I1 --> G1;
    S2 --> G2;
    style A1 fill:green;
    style A2 fill:green;
    style I1 fill:green;
    style S1 fill:green;
```

# Milestones

## A1 - Asteroids - Movement ️✅
- A field of asteroids of random shapes and sizes
- Moving with a variety of speeds
- Asteroids are 2D concave polygons with 12 points
- Game server updates positions
- Game server sends the position of all asteroids to all game clients
- Game client renders asteroids at the specified locations
- No collision detection

## A2 - Asteroids - Collisions ️✅
- Semi-elastic collisions between asteroids
- Collision detection based on the asteroids' radius (circles overlapping)
- Add a density property
- Size & density determines mass
- Speed & mass determines kinetic energy
- Each asteroid shrinks in proportion to the kinetic energy of the collision
- If an asteroid's size becomes zero or less it is destroyed

## A3 - Asteroids - Fracturing
- Add a fracture damage property
- When two asteroids collide the kinetic energy of the collision increases their "fracture damage"
- When an asteroid's fracture threshold is exceeded, it will be broken into 2-3 smaller pieces
- Each piece will be randomly sized and the total size will match the original asteroid's size
- Each piece will inherit the density of the original asteroid

## A4 - Asteroids - Chunks
- Chunks are small asteroids which never collide with each other or with asteroids
- When an asteroid shrinks during a collision the lost mass is used to create N asteroid chunks
- They will have an initial velocity based on the post-collision velocity of asteroid which spawned them, with a small random adjustment

## I1 - Infrastructure - Basic Connectivity ️✅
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

## I4 - Infrastructure - Multiple Game Service Instances
- Multiple instances of the game service

## I5 - Infrastructure - Internal Bandwidth Optimisations
- Optimise traffic between the game services and the entity service

## I6 - Infrastructure - Client Bandwidth Optimisations
- Optimise traffic between the game servers and the clients
  - Don't send asteroid shapes with every update
  - Don't send ship shapes with every update

## S1 - Ships - Movement ️✅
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

## G1 - Gameplay - Basic UI
- Player position, velocity & damage

## G2 - Gameplay - Mining V1
- When over an asteroid, player can press L to land
- Once landed player can start drilling
- Drilling causes chunks to break off
- Each chunk reduces the size of the asteroid by the size of the chunk
- Chunks are small - 1/2 the size of the ship
- Chunks will inherit the velocity of the original asteroid, with a very slight random element so that they start to drift away
- Chunks do not collide with each other or with asteroids
- When a ship collides with a chunk, it picks it up
- Each chunk is worth a point
- Chunk total displayed on UI
- Top 5 leaderboard added to UI

---

# Stretch goals

## Asteroid composition
- Asteroids can be composed of multiple materials, specified by volume. Eg 100m3 of iron, 500m3 of ice.
- Each material has its own density: mass = density x volume.
- Initial materials: iron, ice
- Mass of asteroid is sum of the masses of each material.
- When two asteroids combine, the mass of their materials are added together.
- When an asteroid breaks apart the materials will be randomly distributed between the pieces, so there is a chance that you might get a 100% iron asteroid breaking off from a 50/50 iron/water mixed asteroid.
- During mining, when a chunk breaks off it will always be 100% pure.
- The composition of the chunk is random based on the composition of the asteroid by volume. Eg a 100m3 of iron and 500m3 of ice means a 1/6 chance of getting an iron chunk and a 5/6 chance of getting an ice chunk.

## Ship Loadouts
- Hull size gives loadout points
- Spend loadout points to enhance various ship properties
  - Mining
  - Cargo
  - Power
  - Engine / Retro / RCS

## Player Accounts
- OAuth based
- Player picks a nickname

## Persistence
- Asteroid field persisted
- Chunks
- Player information
  - Ship position, velocity & state
    - What happens when you logout while landed and later the asteroid is destroyed?
  - Score
  - Credit balance