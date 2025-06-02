# What is the Little Blueprint <img src="https://github.com/user-attachments/assets/e2f0628d-baa4-442e-8f61-a3e764869a2d" alt="Little Blueprint" width="32" height="32">

The **Little Blueprint** will become a familiar tool that you'll use often. Its primary use is to save your tiles as a structure or a copy of the tiles. A **Structure** is a tile(s) grouped by a Little Blueprint that acts as a block rather than individual tiles. Being able to place copies of your tiles and structures will help to speed up your builds. In addition to this, you can set each structure with a specific **Structure Type**. These include but are not limited to a ladder, door, bed, and storage. We cover all of these and other structure types in further detail in this wiki. 

## How to use?

Most of the Little Tools use only the left or right mouse button, but the Little Blueprint uses both mouse buttons. They are used to select the first and second points that will define the cubed area the blueprint will save. Currently, the blueprint can only select a cubed area at a grid size of 1. Once two points are selected, press the **Configure Tool Key** to open the first settings interface, as seen below.
<p align="center">
<img src="https://github.com/user-attachments/assets/a73a852a-2af4-42b6-9251-64fdf4955c8c" alt="Little Blueprint Save Configure" width="510">
</p>

At the top is a drop-down menu that only lists "_**Area**_" at the moment. Below that are four checkbox options. 
* When the first option, "_**Include Vanilla Blocks**_," is selected, the blueprint will save any whole, non-tile entity block. This excludes blocks such as slabs, chests, furnaces, and stairs. 
* The second option, "**_C&B Blocks_**," will be locked unless you have the mod Chisel & Bits installed and there are bits within the selected save area. When checked, it converts those bits into tiles. 
* The "_**LittleTiles Blocks**_" option will save any tiles within the save area. 
* Lastly, when the "**_Remember Structures_**" option is selected, the blueprint will retain the structure type of any structure it has. When unselected, it will save the structure as tiles instead. For example, an Advanced Door structure needs to be modified. In that case, unchecking this option will cause the door to become tiles that can be modified once saved and placed as a copy. 

Under all of those options is a slide bar to control the scale of the tiles. In the image above, it is saving tiles made in the grid size 16. We can make it shrink to the largest grid size enabled. In this case, the grid size is 32. Therefore, it will reduce the structure to half its original size if set to 32. This is also true but in reverse, for a grid size of 8, where the structure is doubled in size. Clicking **_"Clear"_** will wipe the two points that have been saved, and they will have to be selected again. Clicking "_**Save**_" will open the next interface for controlling the structure's behavior, as seen below.
<p align="center">
<img src="https://github.com/user-attachments/assets/cbe12981-1098-4f2c-b1ac-754d222a6dd7" alt="Little Blueprint Structure Interface Save" width="1280">
</p>

The Little Blueprint's structure recipe interface has undergone significant changes since its initial introduction. It may not look familiar if you used it in previous versions, but it still does all the same and more. 
* The dark gray box on the left side, where "<none 0>" is highlighted with yellow, is the hierarchical list of structures. It will show the order of the parent-child relationships for all structures in the blueprint. Each structure will be labeled with either its user-set name or its Child ID, along with its structure type. It will be displayed in a tree diagram.
* At the top center is the drop-down menu for selecting the structure type for the selected tiles. It will also show the structure type of the currently selected structure in the hierarchical list.
