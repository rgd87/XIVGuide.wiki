# 10. Importing into TexTools
---

Select the race/gender for the model you want to replace, press LOAD and select your exported FBX.  
You'll see this dialog  
![LoadModelDialog](https://github.com/user-attachments/assets/c36012da-07a4-426d-b89e-3b1873af9f2f)

You normally should leave all the default checkboxes here, and then press OPEN EDITOR.  
![ModelImportEditor](https://github.com/user-attachments/assets/c42384a5-17d1-4e2c-99bb-cafab1c976c9)  
That's where you go through dropdowns and select materials for your mesh groups and attributes for parts.  

So let's say for skin group you select Bibo.  
TexTools provides a selection shortcut for Bibo, but if the material you need isn't on the list you need to select Custom and write it yourselft, e.g. _**/mt_c0201b0001_bibopube.mtrl**_ for Bibo pubes material.

Why we're always selecting midlander material (c0201 or c0101)? Because when the model is used on other races the game understands that it needs to use appropriate race's body material. In short, don't worry about it, just put in midlander materials.  

