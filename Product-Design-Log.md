# Vision
A multi-player asteroid game built to explore the technical challenges of a dynamically scaled backend.


# Design log

## 1 - Graphics and fidelity are secondary to the technology
This is intended to be a learning exercise, not a polished game. It is OK to look rubbish, to have a poor user interface and be generally crappy so long as the game demonstrates the necessary ability to scale.

## 2 - Dumb game clients
All entity updates, physics and collision detection will be performed by the game servers. Clients will be simple relay devices - sending keypresses to the server and rendering the entities streamed to them. There might be some entity culling - deleting entities which have not received updates recently or entities which are no longer in the viewport.