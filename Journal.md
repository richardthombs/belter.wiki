
## 29-Mar-24
Game client subscribes to a visible rectangle of space, meaning the game server can send a far smaller update to each game client. Size of an update has dropped from megabytes to a few Kb.

Some issues with recalculating the rectangle when the browser window resizes via the fullscreen button on macOS. Workaround: Refresh the page or drag the window to cause a resize.