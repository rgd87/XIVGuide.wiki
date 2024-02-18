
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



