This journal is a stream of unstructured thoughts to help me pick up on the project after the inevitable quiet periods when life gets in the way.

# Belter v2
## 18-Apr-25
1. Picking this up again after a long break.
1. Quite interested in departing from simple shoot-the-asteroids gameplay into something a bit more sophisticated around mining & economy and ship upgrades. Eg, small ships are good at mining small asteroids. Mine asteroids, refine material, sell material or use it to construct hulls and components for a larger ship which is better at mining larger asteroids, etc etc.

# Belter v1 (Abandoned)
## 19-Apr-24
1. Probes. Probes can be sent to a site where they will then send back nav and composition data to the player. 
1. Claim markers. A claim marker could be attached to an asteroid, allowing it to be tracked and notifying the owner if somebody else starts mining it.

## 16-Apr-24
1. Was thinking about a cartography store. As you travel around the game world, your computer records the size and velocities of all the asteroids it encounters. That information could be sold to a store. Divide the world into grids and let people buy the latest data for a given grid. Data might be out of date. For example if asteroids have collided or been broken apart by a player which has not sold their map data to the store.
1. Maybe this map data can be used for plotting hyperspace routes. If your data is out of date, there's a chance the plotted route will intersect with an unknow asteroid.
1. Scouts could specialise in exploring and miners could buy the data. Maybe have separate layers for nav data and composition. Composition data requires a closer scan, would be of way more value to miners than basic nav data.
1. Ship equipment could include different quality levels of composition analysis, allowing for a wider scan radius.
1. A nice moonshot would be to have each players nav data independently simulated rather than relying on global state. Eg an asteroid which in reality has already been destroyed would continue to exist and move on a player's nav map until they visit the predicted location or buy updated data for the region.

## 15-Apr-24
1. Maybe a video on network object culling?

## 14-Apr-24
1. Researched ZeroMQ as a solution to providing communication channels between hub and server.
1. One additional problem to solve is how the two services discover each other's IP addresses to that they can communicate.
1. Researched ZeroMQ beacons, which looks like it would be a perfect solution, only then discovered that most Cloud Kubernetes providers don't allow IP broadcasts.
1. Researched multicasting only to discover that many Cloud providers don't allow that either!
1. Settled on DNS queries as a likely solution. On development machines, either /etc/hosts or docker-compose will provide name lookups, whereas on Kubernetes, the internal DNS server will provide them. There's an easy way to obtain a list of all the IP addresses associated with a service name, allowing one to many channels.

## 13-Apr-24
1. Refactored to separate the game hub from the game server. The code is now separated into two different executables, but they lack any way of communicating.

## 2-Apr-24

### Changes
1. Upgraded to pixi.js 8.


## 1-Apr-24

### Changes
1. Made subscription handling a little more robust. There is still at least one oddity where no matter how many times the browser is refreshed, the subscription request doesn't make it to the server. Logging shows the request leaving the browser, but the server never receives it. Hard to reproduce.
1. Average FPS logging once per minute at the debug level.
1. Upgraded to webpack 5, typescript 5.4 and signalr 8.

### Known issues
1. Moving in and out of full screen doesn't send the correct subscription to the game server. Browser log indicates that the correct area is requested, but server log shows a different region.
1. The polygons of asteroids are calculated randomly on the client, so each client shows different shapes.


## 31-Mar-24

### Changes
1. Extracted client-side subscription handling into a new SubscriptionService. Correctly handles connections breaking and reconnecting by re-subscribing. Correctly detects when subscription area has changed and sends a new subscription request to the game server.
1. Minimise client -> server traffic by only sending keypress information when key states have changed.

### Next
- Possible that keys could get "stuck" during a disconnect / reconnect cycle. Need to only update current state after having successfully sent an update.


## 29-Mar-24

### Changes
1. Game client now subscribes to a visible rectangle of space, meaning the game server can send a far smaller update to each game client. Size of an update has dropped from megabytes to a few Kb.
1. Game client resubscribes after a disconnect, so if the game server has restarted it will be made aware of the client's subscription again.

### Known issues
1. Some issues with recalculating the rectangle when the browser window resizes via the fullscreen button on macOS. Workaround: Refresh the page or drag the window to cause a resize.

### Next
- ~~Refactor client and server to clean up code.~~
- Investigate separating game state from game engine. A new state server would be created. Game server would subscribe to updates from the state server and tell the state server about entities it has updated itself. Optimisation would be for state server to not bother telling the game server about updates that the game server caused itself. When a game server starts up it would need a way to request updates for the entire area it is responsible for. After that the state server will send incremental updates only.
-  ~~Upgrade client to pixijs 8 and webpack 5.~~

### Later
- Investigate separating game hub from game engine. Player keypresses would be sent to the game server containing the player's ship. Game client subscriptions could be handled by the state server.