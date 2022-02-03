## Links

- [Tutorial Video](https://youtu.be/TKt_VlMn_aA)
- [Source Code](https://github.com/zigurous/unity-pacman-tutorial)
- [Discord](https://discord.gg/DdYyWVb)

## FAQs

- [The ghosts are running into the wall instead of turning](#the-ghosts-are-running-into-the-wall-instead-of-turning)

---

### The ghosts are running into the wall instead of turning

If the ghosts are not turning, this implies a problem with the node system since the ghosts only change direction when touching a node. First, make sure you don't have any missing nodes on any of the corners. Double check your Node prefab has a collider component with the `Is Trigger` property checked on.

One of the easiest ways to cause this problem is by turning off the "Nodes" game object entirely instead of disabling only the `Tilemap Renderer` component. The tilemap is only used as a visual debugging aid for the nodes, so we disable it for the actual game. However, if you disable the entire game object, this also disables the `Node` scripts from running which is needed for the ghosts to move properly.