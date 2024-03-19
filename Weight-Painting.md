# 6. Weight Painting / Skinning
---

Getting rid of clipping is by far the hardest step.  
You'll be working with [Vertex Groups](https://youtu.be/JH3jhewatEM) in _**Weight Paint Mode**_.  


Vertex Groups determine the influence each bone has over part of the mesh and our goal here is to very precisely align influences of clothes to those of underlying body so they would move in unison.

_Side note: In XIV weights are used not only for animation, but for racial scaling as well, meaning there are predetermined matrices for every given vertex group that transform it a certain way and that's how midlander female magically becomes femroe body without requiring it's own model._

## Transferring Weights
It's so precise in fact that main bulk of the work is done by just letting software project weights from body to clothes.
To do this properly in Blender select your destination object and go to Weight Paint Mode.
Then Ctrl+Click on the source object to add it to selection and press **Weights > Transfer Weights**.  
![SelectingForTransfer](https://github.com/rgd87/XIVGuide/assets/343331/3cbd48fd-4f4c-4a40-9259-638cc53739a9)  
_Pic. Selection for Transfer_

Then select  
Vertex Mapping: **Nearest Face Interpolated**  
Source Layers Selection: **By Name**  
![VertexMapping](https://github.com/rgd87/XIVGuide/assets/343331/8357f388-4505-41d8-a17c-3e1f4148c627)  
And done, now your destination object should have all the weights projected transferred from source

### Fixing potential issues
For the most part transferring works surprisingly well, but two common problem areas are crotch and breasts.
For clothes that just loosely hang between breasts you wanna blur the center line, so influences from both breasts would overlap a little, smoothing the transition.  
Use either Blur **Brush** or **Smudge** with low strength and don't forget to enable Symmetry. Breast bones are called `j_mune_r` and `j_mune_l`.  
![BlurringInfluence](https://github.com/rgd87/XIVGuide/assets/343331/a4596515-da54-4f09-87be-f4594f2883db)  
You wanna do it because what breast slider does in-game is it scales the breast bones up and that leads to pinching in that area.  
And even when the slider is at 50% it's still gonna pinch from racial scaling.  
By the way, to simulate breast slider in blender scale the breast bones to  
`X:1.08 Y:1.2 Z:1.184` for _100_  
`X:0.922 Y:0.804 Z:0.82` for _0_  
