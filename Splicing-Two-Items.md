## 3. Splicing two items
---

Let's say we want to port street jacket to Bibo. How to replace default body with bibo?

1. We start with this, just freshly imported Street Jacket. Next we can just immediately hide or delete the default body objects, Parts 0.0 - 0.3.  
![StreetJacketClean](https://github.com/rgd87/XIVGuide/assets/343331/0c4a1c85-fa73-4c33-b1e8-3b6e8fae5d78)

2. Then we import bibo upper body into the scene from another .fbx or .blend file and end up with two object hierarchies for two items and we need to transfer mesh objects from one skeleton to the other. *(To get a naked body model of your choice just install it into TexTools and then export Smallclothes as FBX, same as everything. Or you can use an official devkit, if that's provided by the author.)*  
![StreetJacketBibo](https://github.com/rgd87/XIVGuide/assets/343331/25f760dd-5a74-45e9-9138-4bd9622caf01)

4. Select Bibo body parts and run Object > Parent > Clear and Keep Transformation (Hotkey: `Alt+P`) 
![StreetJacketClearParent](https://github.com/rgd87/XIVGuide/assets/343331/8557ddf6-5443-4f97-b91e-a5a48b67c5cd)

5. Parent them to `n_root` Armature Object of Street Jacket by`Shift+DragNDropping` them onto it.
6. Delete the original Bibo body root object hierarchy.  
![DeleteHIerarchy](https://github.com/rgd87/XIVGuide/assets/343331/30368a64-a50b-43c6-8846-66432a5d25d0)

7. Now we just need to hook these body parts to the Street Jacket armature. Select them one by one and go to modifiers tab > Armature Modifier > Object, set it to `n_root` object of Street Jacket.  
![ArmatureRedirection](https://github.com/rgd87/XIVGuide/assets/343331/7bf92b58-334e-4bba-9423-f6574dcc3735)
8. Done.  
There's still a lot of work ahead, but already you can try importing this back into the game and it will work, even if with horrible clipping all over.
Just don't forget to assign a bibo material _**mt_c0201b0001_bibo.mtrl**_ for our new bibo body mesh group 0

Now we need to tweak the Jacket to cover our new body and redo the weights but that's for another chapter.