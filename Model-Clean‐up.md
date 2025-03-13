## 4. Model Clean-up
----

### 1. Split Polygons
When you first import model into 3D software out first hurdle will be that for whatever reason its polygons will be split, that is not connected when they seemingly should be. You can usually check which parts are connected to each other by pressing Ctrl+L in Blender (Select > Select Linked)   
![SplitPolygons](https://github.com/rgd87/XIVGuide/assets/343331/13178aa8-b339-4832-8bea-6e3c6fcc9749)  
_Pic. Only this part is continuous_  

And a fix for that is a simple merge. Select All (Hotkey: A) and Merge By Distance (Hotkey: M) or Mesh > Merge > By Distance  
![MergeByDistance](https://github.com/rgd87/XIVGuide/assets/343331/fb3767df-05cd-44e2-8d40-6af178ac006c)

But don't do that just yet because...

### 2. Joining the parts
For the same reasons we're cleaning up random polygon islands we also need to join different parts of the mesh.
In the Object mode, select all the objects of your different body parts and press _Object > Join_  
![JoiningObjects](https://github.com/user-attachments/assets/29088676-a029-4fba-8f14-9559596bf483)  
Now the different meshes are combined into one object, but they still have seams between them and aren't continuous.  
Again we'll fix it with merging a bit later.  
_(This step isn't strictly necessary, but the idea is make sure connected parts of the mesh are actually connected, because in the refitting step we wouldn't want any unwanted holes opening up when we stretch the mesh)_

### 3. Backfaces and Face Normals
Polygons oftentimes not only split but also overlapping with their backface, usually on belts, ribbons etc. To visualize that go to Viewport Overlays settings and temporarily enable **Face Orientations** checkbox  
![FaceOrientations](https://github.com/rgd87/XIVGuide/assets/343331/a20e28ec-b2ed-43ea-acd8-44e88ed549ee)

> A face normal is a theoretical line, perpendicular to the surface of a polygon. In 3D graphics normals are used to determine the orientation of a polygon face. Game engine then can opt not to draw backfaces, it's called backface culling.

You'll see all polygons change their colors into blue/red/purple-or-pink.  
**Blue** - Forward facing polygons (relative to the camera)  
**Red** - Backface  
**Purple/Pink** - Overlapping polygons, one forward and one backward facing.  
To flip a polygon, select it and press Alt+N > Flip or (Mesh > Normals > Flip)  

Very unfortunately, **in Blender 4.2+ overlapping polygons are no longer shown as purple**, it was unintentional behavior.  
So another option would be to go here and enable Backface Culling in the viewport. Then you'll be able to see all the problem spots as well as you would in-game.  
![BackfaceCulling](https://github.com/user-attachments/assets/bf81bf6d-f9a6-40d0-b027-d96ef82c9bdd)  
I actually use Blender 4.1 when doing upscales just for the sake of this feature.  

Ok why do they even exist? For the record, it's possible to just turn on rendering faces from both sides in material settings in XIV, but game models use these actual overlapping flipped faces instead to paint the underside with a darker color and to have manual control over it, backface culling is an optimization technique.  
So how do they paint it a darker color? Let's see, turn off Face orientations and switch Blender to Vertex Paint mode.  
![VertexPaint](https://github.com/rgd87/XIVGuide/assets/343331/0661befb-ff44-48cb-a4f2-423cfd9dc867)  
_Pic. Backfaces are painted yellow_  

Things that are vertex painted yellow will appear darker in-game.  
Why? I'm not 100% on this but VertexColor1 translates to  
R - Ambient Occlusion Multiplier  
G - Roughness/Gloss multiplier  
B - Specular Multiplier  
So when it's yellow the mask is #FFFF00, making specular intensity black or zero

So make a mental note of where your double-sided overlapping faces were, or better yet keep a backup of the original mesh to check back.  
And now that you know about backfaces you see why if you'll just merge everything without a little prep you risk ending up with randomly facing polygons, some of them could be painted yellow, some not.  
So what I recommend doing is removing backfaces while you're editing the model and restoring them when you're done. Restoring them is very simple, just select forward polygons, duplicate (Shift+D) and Flip (Alt+N>Flip).  
Or you could just fix any merge issues (flip stray polys, paint everything back to white)

Ok, now that we dealt with backfaces we can finally **MERGE**

### 4. Hard Edges and Vertex Normals
So you finally merged and now there's a bunch of shading issues on the model.

![ShadingIssues](https://github.com/rgd87/XIVGuide/assets/343331/200f2e8b-22a4-4bc5-8bab-7515804f1f33)

TLDR what to do:
1. Clear Custom Split Normals Data  
![FixSmoothing](https://github.com/rgd87/XIVGuide/assets/343331/be98c125-5f29-4b82-be96-debce8704b65)
2. Change Auto Smooth Degree to 120 (Blender 4.1+ doesn't have this)
3. Select Edges you want to harden and press Edge > Mark Sharp (Hotkey: Ctrl+E). (Another step where having backup of the original will be useful)
![FixSmoothProgress](https://github.com/rgd87/XIVGuide/assets/343331/123bbe1e-4f48-44e8-8785-b6d13cdd4783)

To explain what we did more in-depth, shading is based on [Vertex Normals](https://youtu.be/hkTjreiookM?t=26), they determine the visual softness or hardness between polygon faces.  

- Normally they're auto-computed and kept under the hood, but when we imported the model it contained specific data about where they should point.  
And when that's the case then blender sticks to using that data instead of auto-computing.
- Then we messed with it by merging
- So we delete that data, it's called Custom Split Normals Data. Blender goes back to auto-computing vertex normals.
- We raise the auto-smoothing threshold to avoid unnecessary hard edges (I think 180deg will be default behavior in blender 4.1)
- We then manually mark edges that should be hard

At least that's a way of dealing with it for gear.  
When it comes to body parts it'll be very important to retain those original vertex normals at the seams or sharp transition between parts will be noticeable in-game.  
![VisibleSeam](https://github.com/rgd87/XIVGuide/assets/343331/aac91e78-7c1b-4cec-be08-d6730bee1a07)

### 5. Quadrangulation (Optional)
In 3D there two types of polygons used mainly, quads and tris. Quads are preferred because they're easier to work with, deform better and can be predictably subdivided.  
Our models imported from the game are in triangles, and even for our purposes sometimes it's advantageous if the model is in quads for a couple of reason.
1. It's just easier to add edge loops in places where you need more geometry.
2. If you're going to use Smooth brush in sculpting mode it tends to relax the mesh, and quad mesh better retains original edge flow.  
![QuadsVSTris](https://github.com/rgd87/XIVGuide/assets/343331/6fb54813-8639-4ed4-969f-f25a77a392e4)

So how to restore a model to quads?  
Unfortunately there only the bad way and the painful way.  
**Painful way:** Manually select the diagonal edges on the obvious ex-quads and press `Del` and Dissolve Edge  
![DissolveEdge](https://github.com/rgd87/XIVGuide/assets/343331/7eadf7ec-29ad-4430-b2a5-7df11aec1a92)

**Bad way:** Select a bunch of faces and run Face > Tris to Quads (Hotkey: `Alt+J`).  
Be careful though, this method can do more harm than good by ruining the edge flow when it guesses incorrectly.

### 6. Increasing the polygon count (Optional)
Vanilla models are quite low poly, and chances are you'll need more polygons to keep your round forms round.
There're several tools to help with that:
 - Loop Cut (Hotkey: `Ctrl+R`) - Subdividing poly loops
 - Knife Tool (Hotkey: `Spacebar > K`) - Manually splitting polygons
 - Edge Slide (Hotkey: `G+G`) - Sliding the edges/vertices within bounds of existing geometry without warping textures

![EdgeLoop](https://github.com/rgd87/XIVGuide/assets/343331/2f848c63-7f0c-4bcd-a587-44587a2db873)


If you didn't bother with coverting to quads you can still use _Edge > Subdivide_ to add more polygons. But note that this function doesn't smooth anything by itself