# 7. Splitting into Parts
---

You may have noticed that the model wasn't initially joined together, but split into many different parts. Why?
When a character wears long gloves for example what happens is that the chestpiece model discards it's wrist and elbow parts and shrinks down the remaining stump a little to better fit into a glove.
So if you want to preserve this functionality you will have to separate your model again in a similar way.  
To do that go to **Edit Mode**, select the polygons you need and press _Mesh > Separate > Selection_ (Hotkey: `P`)
![UpperBodySplit](https://github.com/rgd87/XIVGuide/assets/343331/3d75cd3a-5209-472b-aec8-c445c047d924)  
_Pic. Split Upper Body_

![SplitLegs](https://github.com/rgd87/XIVGuide/assets/343331/9a983673-0a10-4f0c-b2a7-d78723a0401e)  
_Pic. Split Legs_

### Fixing the seams
Ok, splitting was easy, now comes the annoying part. If you remember I touched upon vertex normals in the [Clean-up chapter](https://github.com/rgd87/XIVGuide/wiki/Model-Clean%E2%80%90up#3-hard-edges-and-vertex-normals)