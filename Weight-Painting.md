# 6. Weight Painting / Skinning
---

Getting rid of clipping is by far the hardest step.  
You'll be working with [Vertex Groups](https://youtu.be/JH3jhewatEM) in _**Weight Paint Mode**_.  


Vertex Groups determine the influence each bone has over part of the mesh and our goal here is to very precisely align influences of clothes to those of underlying body so they would move in unison.

_Side note: In XIV weights are used not only for animation, but for racial scaling as well, meaning there are predetermined matrices for every given vertex group that transform it a certain way and that's how midlander female magically becomes femroe body without requiring it's own model._

## Transferring Weights
It's so precise in fact that main bulk of the work is done by just letting software project weights from body to clothes.
To do this properly in Blender select your destination object and go to Weight Paint Mode
