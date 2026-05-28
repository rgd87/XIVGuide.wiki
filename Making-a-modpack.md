When it comes to packing you have two way of doing it: TexTools and Penumbra.

## TexTools
TexTools would be easier when you're very new to it.  
In TexTools you go `Mods > Create Modpack > Advanced` and it's pretty self-explanatory from there, you create an option group and add files for each option.  
<img width="510" height="317" alt="image" src="https://github.com/user-attachments/assets/449fbfa2-6d81-4369-ab97-d6712dd7a053" />   
If you don't want any actual choices, just create a single choice group.


The downsides of this method is that your modpack will be growing over time, and every time you'll want to make changes you'll need to load the previous version into memory, search and re-add updated files, it all takes time.  
And another thing is that TexTools makes a very verbose nested folder structure mimicking the game file tree, which isn't easily human readable.  
So saving directly into a penumbra mod directory could be preferrable.

## Penumbra
I'll explain this method in more detail

1. Create a new mod in penumbra   
   <img width="342" height="197" alt="image" src="https://github.com/user-attachments/assets/ca1d7672-98e5-4870-ab15-abaf2c8b2875" />

2. Add a new option group  
   <img width="851" height="716" alt="image" src="https://github.com/user-attachments/assets/bf4bbcfe-abaa-481e-b27c-60f2a03f33e3" />
3. Populate it with at least one option   
   <img width="548" height="174" alt="image" src="https://github.com/user-attachments/assets/86131359-8d3f-42e8-938a-d4edb81b1a15" />
4. In TexTools save your modded model as `.mdl` or textures as `.tex` (these are game formats) into this new mod's folder, but don't save directly into directory's root, create at least one folder inside first, for example path would `<PenumbraModFolder>/TestMod/models/modded_pants.mdl`  
   <img width="975" height="367" alt="image" src="https://github.com/user-attachments/assets/66f1965c-b88a-4e9a-8b1c-3318c88825e4" />  

4. Go to **Advanced Editing** tab on top and into **File Redirections**  
   <img width="717" height="146" alt="image" src="https://github.com/user-attachments/assets/aafe3980-323c-40d8-a7ea-83e68d6768d6" />
5. Select your newly created option in the dropdown in the top right corner, then click Reload Files button below and you should see your `models/modded_pants.mdl` file appear if it's not already there, it'll be red which means it's unassigned in any of the options.  
   <img width="1319" height="228" alt="image" src="https://github.com/user-attachments/assets/9c29c86d-e05c-40fa-93f3-0b8fd7b48707" />
6. So we need to assign it to a game model which we're replacing, and to get that path return to TexTools and just copy it from there
   <img width="977" height="168" alt="image" src="https://github.com/user-attachments/assets/c31c7693-ecb1-47c9-b478-d205c60ab19a" />
7. Paste that path into penumbra and hit **APPLY CHANGES** or it won't save
   <img width="1296" height="255" alt="image" src="https://github.com/user-attachments/assets/3b3ad3d1-ec7d-4b05-b135-45206a282915" />
8. Done, now in similar fashion add your textures, materials or even metadata changes for your options.  
   You can use single choice option groups purely for organization purposes, they'll be hidden from the users.
9. Export your mod as `.pmp` by hitting the **Export Mod** button, it'll make a TestMod.pmp in your penumbra directory.  
   And `.pmp` is just a zipped up version of your mod directory.  
   <img width="794" height="259" alt="image" src="https://github.com/user-attachments/assets/187c1b37-2b2c-4721-bf18-6d4f58fb11b8" />


### IMC Groups
If you've setup any [attributes](https://github.com/rgd87/XIVGuide/wiki/Importing-into-TexTools#variants) in your model you probably want to make them toggleable in any order by an IMC group. These require you to specify a an item type, ID and its variant number to create (but they can work across all variants). To get those look at the file name, in `c0201e0107_dwn.mdl` the item ID would be 107, and for exact variant look it up in Variant List in TexTools.  
<img width="492" height="332" alt="image" src="https://github.com/user-attachments/assets/0c840b15-cdf8-40fd-97dd-a595588a531d" />

Then just assign checkboxes for each attribute.  
<img width="579" height="621" alt="image" src="https://github.com/user-attachments/assets/733d45dd-b29f-448e-9d78-bf7ccd7e46c4" />


