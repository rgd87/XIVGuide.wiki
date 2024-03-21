## 1. Exporting from TexTools
---

## About the Guide
Obviously, you'll benefit from general Blender knowledge, but it's not exactly required, I briefly touch on the things as they relate to modding.  
As long as you know how to navigate, maybe did several parts of the donut tutorial you should be good.  
Written by d87, [(Discord)](https://discord.gg/uhWBCMGqJk)

### TexTools vs Penumbra
If you're relatively new to the game you may never have heard about TexTools (https://www.ffxiv-textools.net), but it was the original way of installing mods onto the game.
TexTools works with actual game client files, while Penumbra replaces them at runtime without ever touching those original client files.

For modding we'll need TexTools.


### Extracting the game models

In the simplest form just open TexTools, find the item you want, switch to Models tab, select the race/gender model you need and press Export to FBX

![TexToolsExport](https://github.com/rgd87/XIVGuide/assets/343331/cdb15fcf-fddf-4d1e-a98d-73d70d930b77)






### Understanding the game files
*This is boring stuff about XIV specifics you can skip for now, but it can clear up a lot of confusion eventually*

You'll often encounter names like **c0201e0937**, that means Midlander Female (c0201), item id 0937.

Here's a full list of prefixes for each race/gender:

c0101 - Midlander Male  
c0201 - Midlander Female  
c0301 - Highlander Male  
c0401 - Highlander Female  
c0501 - Elezen Male  
c0601 - Elezen Female  
c0701 - Miqo'te Male  
c0801 - Miqo'te Female  
c0901 - Roegadyn Male  
c1001 - Roegadyn Female  
c1101 - Lalafell Male  
c1201 - Lalafell Female  
c1301 - Au Ra Male  
c1401 - Au Ra Female  
c1501 - Hrothgar Male  
c1601 - Hrothgar Female  
c1701 - Viera Male  
c1801 - Viera Female

Racial models form sort of an ancestry tree. With clever math models can rescale on the fly to fit different races without requiring a separate unique model.  
Here's the full tree:

![RacialScalingTree](https://github.com/rgd87/XIVGuide/assets/343331/7c651766-1c7d-41e7-a5d3-d1b5b05b0a4c)

What that results in is that we have 4 families of bodies:

Females: MidlanderF -> MiqoF, AuRaF, ElezenF, VieraF, RoeF, HighlanderF  
Males: MidlanderM -> MiqoM, AuRaF, ElezenF, VieraM  
Huge Males: RoeM -> HrothM   
And Lalas  

### Where are my base body models?
Even when you wear nothing in the game you actually fallback to a special naked item called SmallClothes.
There's also another version of it called SmallClothes (NPC), as you might have guessed it's the same but for npcs.
And the third "naked" item is *The Emperor's New* set, these ones are actual real items in the game.

When you install Gen3/Bibo etc base bodies, what they do is replace those items with custom models.

### Ok, but where are the textures?
They aren't tied to SmallClothesn, but instead stored on another special mesh you can find at `Character > Body > (YourRaceTextureParent) > Textures`  
Body textures are also often shared, like models, but different.

On females there are 5 groups of body textures:  
Hyur Midlander Female -> Hyur Midlander Female, Miqo'te Female, Elezen Female  
Hyur Highlander Female -> Hyur Highlander Female, Roegadyn Female  
Au Ra Female (Raen, Body 0001) -> Au Ra Female (Raen)   
Au Ra Female (Xaela, Body 0101) -> Au Ra Female (Xaela)   
Viera Female -> Viera Female  

So if you want to edit Roegadyn Female's body textures, you should actually edit Highlander textures and so on.

### Hair
For each race the hair models are unique, their textures though are most often shared.
So If you can't find textures on the hair mesh for your race you'll most likely find them on Midlanders.

### About Textures
XIV uses several sets of texture types for different things like hair, skin and gear.  
All of them are described in TexTools reference doc, see Shader Reference Table
https://docs.google.com/spreadsheets/d/1kIKvVsW3fOnVeTi9iZlBDqJo6GWVn6K6BCUIRldEjhw/edit#gid=2112506802

But briefly, if you're new to 3D, the main two textures types you need to worry about are Normal and Diffuse.  
**Diffuse** is a base color texture. For body it's where you tattoos go, the color of your lips and skin.  
In the game diffuse body color then gets additionally shifted by your char's skin tone.  
**Normal Maps** - https://youtu.be/r0vwaqVF_V8

On gear instead of Diffuse, you'll also find mysterious "Multi" textures. But as you can see from the reference, they're literally multiple grayscale maps packed into R/G/B/A channels of an image.  
For gear it's usually just this:  

R - Ambient Occlusion  
G - Specular Intensity Multiplier  
B - Gloss Multiplier  

Ok, but what's in charge of color on gear then?
**ColorSets** on materials, probably another PS3 invention, it's a table of 16 possible *Paints* that can be applied to an item.
![ColorSets](https://github.com/rgd87/XIVGuide/assets/343331/6f830c96-80a7-408d-9e06-0787b1e6f85e)
They also control what gets dyed and how. Dyes in game basically override some of these rows recoloring the gear.

How the game knows which area is what then?  
Again, as you can see in the reference XIV normal maps are a bit special and multifunctional, they have additional Alpha channel.  
R - Normal Map R  
G - Normal Map G  
B - Opacity  
A - ColorSets  
So in the Alpha channel on the normal map you'll see areas painted with different shades of grey.
And that's how the game knows.
```
#000000 = Row 1
#AAAAAA = Row 2
...
#EEEEEE = Row 15
#FFFFFF = Row 16
```
![PummelerVestAlpha](https://github.com/rgd87/XIVGuide/assets/343331/08d4d0dc-9e8a-4460-8ca8-e82a5518f94a)  
_(Pic. Alpha channel of an item)_

Note that values between rows are interpolated, so with a color of \#F5F5F5 you'll get something midway between row 15 and 16.  
But that's not always possible and in those cases the transition between rows has to be sharp, that is the reason why a lot of gear in the game is painted with jaggies.  
![Jaggies](https://github.com/rgd87/XIVGuide/assets/343331/2c88dbaf-7d35-425b-8268-e306d75bca82)



### Why DDS is good and PNG is bad
1. Alpha channel, as previously demonstrated retaining that explicit Alpha channel in the normal maps is very important for editing.  
2. Compression, DDS format itself supports it, but when you import a PNG into TexTools it converts the image to an uncompressed DDS it seems. And game's *.tex* format is probably some kind of wrapper around DDS. But in short, when you import compressed DDS, textures are actually taking less space.  
Insane mod filesizes also happen because people don't use compression.  
3. MipMaps([?](https://en.wikipedia.org/wiki/Mipmap)), you really need them if you want to avoid horrible aliased look.  
![image](https://github.com/rgd87/XIVGuide/assets/343331/e4b4075c-6cb5-4123-ae6b-9e49484d9058)


DDS Plug-in for Photoshop: https://gametechdev.github.io/Intel-Texture-Works-Plugin/


