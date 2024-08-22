# 6. Exporting from Blender
---

Alright, your mod is finished and ready to be exported back into the game.
Our goal with exporting from Blender is this:
1. Select objects to be exported
2. Apply all the custom shape keys you may wish to apply
3. Apply all the modifiers (except Armature)
4. Don't lose any of the special _shp_XXX_ shape keys
5. Triangulate the mesh

Start with going into object mode and hiding all the objects you don't want to be exported
![SceneLayout](https://github.com/rgd87/XIVGuide/assets/343331/e73f4868-ec24-4ecb-86ea-ee4b76fd0a92)

Then press _File > Export > FBX_

Turn on the checkbox to export only _Visible Objects_.  
Also check the _Apply Modifiers_ and _Triangulate Faces_ boxes.
![FBXExportSettings](https://github.com/rgd87/XIVGuide/assets/343331/d433eb64-041e-4b11-8984-f675e5bf428f)  

And if your mod didn't have any Shape Keys along with Modifiers _**you should be good to go.**_  

### However, if it did, it's not that simple unfortunately.  
Because Blender is too dumb to apply modifiers to objects with shape keys.  

\<Reserved\>

Another weird issue is that TexTools tries to apply all the non-special shape keys on import and I think does a bad job at it, keeping normals from basis when it does. I'm not entirely sure, but if you can help it apply what you need while in Blender.
