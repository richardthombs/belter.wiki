# Decisions

## 1. Dimensions

### Coordinates and lengths
- 64 bit unsigned world coordinates, measured in mm. 
- 2^64mm = 18,446,744,073,709km = 18x10<sup>12</sup>km
- Solar system is approximately 9x10<sup>9</sup>km wide
- Largest asteroid is approximately 940km in diameter

### Velocity
- 64 bit unsigned in mm/s
- 2^64mm/s = 1.8x10<sup>19</sup> = 1.8x10<sup>16</sup>m/s
- Speed of light is 2.998x10<sup>8</sup>m/s = 2.998x10<sup>11</sup>mm/s
- Should be able to represent a speed 6.3x10<sup>7</sup> times faster than the speed of light

---

# Tentative

## Game Service
- Responsible for running the simulation within a given rectangle of the game world
- Subscribes to an entity stream that is somewhat larger than the simulation rectangle so that large entities that overlap simulation boundaries have a change to interact with entities within the simulated area.
- The state of a Game Service is ephemeral as it will be sending a constant stream of entity updates to the State Service.
- A stretch goal optimisation would be to decrease the frequency of State Service updates in proportion to the entity's distance to the nearest player. Eg, changes to an entity very close to a player would be sent to the State Service very frequently, but changes to an entity extremely far from the nearest player would be sent far less frequently. This would decrease the load on the State Service.

## State Service
The State Service is responsible for storing the state of the entire game world. It receives updates from Game Services and stores the ones it deems to be authoritative. This is determined using information received from the Mesh Director regarding which Game Service is responsible for which region of the Game World. The State Service allows a Game Service to subscribe to a stream of entity updates for a given region of the Game World.

## Mesh Director
The Mesh Director divides the game world into regions to be simulated by Game Service instances. It communicates with Kubernetes to scale-up and scale-down the availability of Game Services, always keeping a certain percentage in reserve. As a stretch goal it should monitor the health of instances and perform a suitable recovery action if an unhealthy service is detected.
- Subscribes to performance updates from Game Service instances
- Uses something like a quad tree measuring simulation fps to decide when to split a node into four or to merge 4 child nodes pack into their parent.
- Each leaf node in the quad tree would be a Game Service instance
- Changing the number of leaves would cause a Kubernetes deployment scaling event
- When a new Game Service instance comes online it will register its availability with the Mesh Director
- The Mesh Director will assign each child simulation area to a fresh Game Service. Once all four have acknowledged, the Game Service running the parent node is signalled to terminate.
- In the event of a scale-down, the Mesh Director assigns a vacant Game Service to the larger parent simulation area and once confirmation is received, signals the Game Services simulating the four child areas to shutdown.
- Scaling events would be infrequent, perhaps no more frequent than every 15 minutes
- The number of Kubernetes replicas would be a configurable percentage higher than the actual number of Game Services required in order to provide a buffer of hot stand-bys.
- Horizontal scaling of Kubernetes nodes might occur during a scaling event