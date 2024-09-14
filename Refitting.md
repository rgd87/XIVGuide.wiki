## 5. Refitting
----

After all the prep work we've done in the clean-up chapter, stretching the model to fit on another body is the easiest step, 
for that you should mostly use the sculpt mode, or just move in Edit Mode for some specific adjustments.

### Sculpt Mode

1) #### Grabbing
In Sculpt Mode your main workhorse will be the _**Grab**_ Brush (Hotkey: `G`). And just mouse works perfectly fine with it.  
When you use the Grab Brush in negative mode (Holding `Ctrl`) it pulls out the whole area in the direction perpendicular to the face you clicked on.  
That's just what we need.  
![GrabBrush](https://github.com/rgd87/XIVGuide/assets/343331/893a97bd-95f8-4772-964a-86fd6dad3722)

2) #### Inflating
**_Inflate_** brush is somewhat similar to Grab except it balloons the surface. It can potentially disrupt the edge flow more than you'd like so it's situational.

3) #### Smoothing
Smoothing in sculpting is so ubiquitous that you do it just by holding `Shift` while you have any other brush selected.  
Default strength of smooth brush is pretty high for our purposes, so directly select the brush and set it to something smaller, like 0.1.  
![BlenderSmoothStrength](https://github.com/rgd87/XIVGuide/assets/343331/a7109624-0338-4386-b27a-aa468fd19141)  
And as explained in the clean-up chapter be very careful smoothing over triangulated mesh.

4) #### Symmetry
Symmetry works great in sculpt mode, use it.  
![BlenderSymmetry](https://github.com/user-attachments/assets/a495b128-d674-4621-b7b7-23b4420c472a)  
Unlike the EDIT mode where the smallest deviations from symmetrical positions can lead to broken results, in sculpt mode symmetry works by simply applying brush from both sides

5) #### Masking
Often you'll need to protect some parts from unwanted modifications, like the seam edges.  
For that use one of the Masking brushes like **_Lasso Mask_** (Hotkey: `Spacebar > Ctrl+2`).  
Also there's Topological Auto Masking.  
![TopologyMasking](https://github.com/rgd87/XIVGuide/assets/343331/9d701d66-d58a-4545-ab0c-e650db1ecb12)  
_Pic. Masked Seam Edge_

### Edit Mode
Obviously you shouldn't forget the Edit Mode's Move Tool, [Proportional Editing](https://www.youtube.com/watch?v=FWZKwU5-u18) and all that, sometimes it's useful.