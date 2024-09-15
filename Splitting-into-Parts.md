# 7. Splitting into Parts
---

You may have noticed that the model wasn't initially joined together, but split into many different parts. Why?
When a character wears long gloves for example what happens is that the chestpiece model discards the wrist and elbow parts and shrinks down the remaining stump a little to better fit into a glove.
So if you want to preserve this functionality you will have to separate your model again in a similar way.  
But first duplicate your joined object, we may need it later.  
Then to separate go to **Edit Mode** and select the polygons you need and press _Mesh > Separate > Selection_ (Hotkey: `P`)
![UpperBodySplit](https://github.com/rgd87/XIVGuide/assets/343331/3d75cd3a-5209-472b-aec8-c445c047d924)  
_Pic. Split Upper Body_

![SplitLegs](https://github.com/rgd87/XIVGuide/assets/343331/9a983673-0a10-4f0c-b2a7-d78723a0401e)  
_Pic. Split Legs_

### Fixing the seams
Ok, splitting was easy, but here's the annoying part. If you remember vertex normals from the [clean-up chapter](https://github.com/rgd87/XIVGuide/wiki/Model-Clean%E2%80%90up#3-hard-edges-and-vertex-normals), it's them again.  
When you join and merge vertices of body parts the shading along the seams is smooth, but when you separate them into different parts, blender hardens the open seam edges.  
Blender doesn't allow directly editing the vertex normals, so what you have to do is transfer them, either from a donor duplicate object where the the seams are merged or from neighboring body part, preferably the former.  

But first we need to mark the area that we will transfer to:
1. Select the body part seam edge.
2. Add new empty vertex group, rename it to something like _SeamEdge_. 
3. Press Assign with Weight value of 1.0.  
   ![CreateSeamEdgeGroup](https://github.com/rgd87/XIVGuide/assets/343331/66ab3779-c54f-401c-a67c-248ef24f64bd)  
   _Vertex Group are used for more than just designating bone influence_

4. Add a new DataTransfer modifier in the Modifiers tab
5. Set Source Object to either joined donor object or next body part
6. Set Vertex Group to the one you just created
7. Turn on Face Corner Data and Custom Normals
8. Select Mapping method, not sure which one is best but Nearest Face works.
   ![DataTransferMod](https://github.com/rgd87/XIVGuide/assets/343331/4ee56563-a8ab-4670-8b48-e2aa4c7959cb)
9. Done, now do it for all other body parts  
   ![FixedSeam](https://github.com/rgd87/XIVGuide/assets/343331/188182e3-7246-477a-8d54-20761c058c48)
