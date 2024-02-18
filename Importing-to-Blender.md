
Open up Blender

Select *File > Import > FBX*, point it to the file you exported from TexTools.
It's location is `Documents/TexTools/Saved/<BodySlot>/<ItemName>/c0201eXXXX_<slotname>.fbx`

### Properly displaying the model
To start, enable Viewport Shading to show textures  
![ViewportShading](https://github.com/rgd87/XIVGuide/assets/343331/0f9b4daa-7d81-4aee-b63c-135b32632987)


Usually when you just imported the model there could be some minor issues with how opacity is displayed.
In that case go to Material settings and switch the Blend Mode to *Alpha Blend*  
![AlphaBlend](https://github.com/rgd87/XIVGuide/assets/343331/1d552d17-86f3-45d2-9506-51a7f80cb457)


And in case you model is just so dark that you can't see anything on it, you can go to the Shading tab and unplug the Base Color link, leaving only the Normal Map
![RemoveBaseColor](https://github.com/rgd87/XIVGuide/assets/343331/4c922da0-f346-417f-83a5-35b0a1c64dff)


Also understand that these .png textures are just what TexTools generated for convenience of editing the model in 3D software, baking color sets down into a proper Diffuse texture, separate opacity texture and so on.
How texturing actually works in-game is explained in the previous chapter.




### Model Clean-up
----

### 1. Split Polygons
When you first import model into 3D software out first hurdle will be that for whatever reason its polygons will be split, that is not connected when they seemingly should be. You can usually check which parts are connected to each other by pressing Ctrl+L in Blender (Select > Select Linked)   
![SplitPolygons](https://github.com/rgd87/XIVGuide/assets/343331/13178aa8-b339-4832-8bea-6e3c6fcc9749)  
_Pic. Only this part is continuous_  

And a fix for that is a simple merge. Select All (Hotkey: A) and Merge By Distance (Hotkey: M) or Mesh > Merge > By Distance  
![MergeByDistance](https://github.com/rgd87/XIVGuide/assets/343331/fb3767df-05cd-44e2-8d40-6af178ac006c)

But don't do that just yet because...

### 2. Backfaces and Face Normals
Polygons oftentimes not only split by also overlapping with their backface, usually on belts, ribbons etc. To visualize that go to Viewport Overlays settings and temporarily enable **Face Orientations** checkbox  
![FaceOrientations](https://github.com/rgd87/XIVGuide/assets/343331/a20e28ec-b2ed-43ea-acd8-44e88ed549ee)

> A face normal is a theoretical line, perpendicular to the surface of a polygon. In 3D graphics normals are used to determine the orientation of a polygon face. Game engine then can opt not to draw backfaces, it's called backface culling.

You'll see all polygons change their colors into blue/red/purple-or-pink.  
**Blue** - Forward facing polygons (relative to the camera)  
**Red** - Backface  
**Purple/Pink** - Overlapping polygons, one forward and one backward facing.  
To flip a polygon, select it and press Alt+N > Flip or (Mesh > Normals > Flip)

Ok why do they even exist? For the record, it's possible to just turn on rendering faces from both sides in material settings in XIV, but game models typically use these actual overlapping flipped faces instead to paint the underside with a darker color and to have manual control over it I assume.  
So how do they paint it a darker color? Let's see, turn off Face orientations and switch Blender to Vertex Paint mode.  
![VertexPaint](https://github.com/rgd87/XIVGuide/assets/343331/0661befb-ff44-48cb-a4f2-423cfd9dc867)  
_Pic. Backfaces are painted yellow_  

I don't know how it works exactly, but things that are vertex painted yellow will appear darker in-game.  

So make a mental of where your double-sided overlapping faces were, or better yet keep a backup of the original mesh to check back.  
And now that you know about backfaces you see why if you'll just merge everything without a little prep you risk ending up with randomly facing polygons, some of them could be painted yellow, some not.  
So what I recommend doing is removing backfaces while you're editing the model and restoring them when you're done. Restoring them is very simple, just select forward polygons, duplicate (Shift+D) and Flip (Alt+N>Flip).  
Or you could just fix any merge issues (flip stray polys, paint everything back to white)

Ok, now that we dealt with backfaces we can finally **MERGE**

### 3. Hard Edges and Vertex Normals
So you finally merged and now there's a bunch of shading issues on the model.

![ShadingIssues](https://github.com/rgd87/XIVGuide/assets/343331/200f2e8b-22a4-4bc5-8bab-7515804f1f33)

TLDR what to do:
1. Clear Custom Split Normals Data  
![FixSmoothing](https://github.com/rgd87/XIVGuide/assets/343331/be98c125-5f29-4b82-be96-debce8704b65)
2. Change Auto Smooth Degree to 120
3. Select Edges you want to harden and press Edge > Mark Sharp (Hotkey: Ctrl+E).
![FixSmoothingProgress](https://github.com/rgd87/XIVGuide/assets/343331/64a4e37e-286c-4733-93b3-1493c324a665)




