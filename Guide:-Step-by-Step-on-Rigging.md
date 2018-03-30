Here is a basic step-by-step guide from Jessie Contour about how to setup a rig in Maya

* Make your model
* Freeze Transformations, Delete all history
* Create Joints using Joint tool
* Create control curves using Nurbs Circles (Create > Nurbs Primitives > Circle, or in the Curves tab)
* Create hierarchies in controls as needed, depends on what you're doing. FK setups generally have the controls parented in the same order as the joints they control. 
* Freeze Transformations/delete history on Circles after positioning them
* Create offset groups to hold rotation information if you need to rotate your control to match the joint**
* Rename all joints and controls!
* Attach Control to Joints with Orient, Point, or Parent constraint (select control first, then joint)
* Attach geometry to Joints (In the animation menu, Skin > Bind Skin > Smooth Bind (in the options make sure normalize weights is set to interactive!!) 
* Paint skin weights
* Animate amazing things

### A useful master-rigging trick to orient controls to the joints properly:
1. Create nurbs circle, name it x_control, leave it at position (0,0,0) rotation (0,0,0)
2. Hit cmd+g to put in group, rename group x_offset
3. Snap x_offset to joint (with x_control inside of it) - now the group has position values but the control is still at (0,0,0).
4. Select joint, then x_offset, and create an orient constraint with maintain offset turned OFF in the options. This will rotate x_offset so that it matches the alignment of the joint exactly. 
5. Find x_offset in the outliner and delete the orient constraint underneath it. Now x_offset has translate and rotate values but the x_control should still be all zeros. Amazing!
6. Now you can select x_control and then the joint and make an orient constraint and everyone is happy and aligned perfectly. 
