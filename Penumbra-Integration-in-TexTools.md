## Penumbra Integration in TexTools
----

I'll just quickly explain what you need to do to use a penumbra mod as container for all your TexTools changes.

1. In game, create a new empty Penumbra mod, name it something like noticable, like _**111_TexToolsStage**_  
![NewPenumbraMod](https://github.com/user-attachments/assets/c526146e-313a-4c29-899e-75c5feb2921c)  

2. In TexTools open up Transaction Manager on the top right  
![image](https://github.com/user-attachments/assets/53d8a865-7d01-471a-b895-126fe56b02f2)  

3. Click **Attach to Penumbra** and select ```<Penumbra Mod Folder on Your PC>/<Your Newly Created Mod Folder>```, e.g. `D:\PenumbraMods\111_TexToolsStage`
4. Done, now the Transaction Status should go green and whatever you install into TexTools will be stored inside that mod.  
Don't forget to enable it and give a high prio.

Every time you'll change something inside TexTools now, you will see the changes appear in game after a redraw.

And this is a "dumb" mod, it has no options to select, it merely stores all your changes to game files inside of this mod.
"Transaction" is like a file system layer on top of client's game files, so we wouldn't touch them.
At any moment you can wipe this mod and make a new one. You should think of it as a scratchpad or staging area.


More in-depth explanation: https://youtu.be/9nr_PvEJAp0
