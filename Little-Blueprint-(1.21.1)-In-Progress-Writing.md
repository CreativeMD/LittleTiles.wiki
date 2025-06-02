# What is the Little Blueprint <img src="https://github.com/user-attachments/assets/e2f0628d-baa4-442e-8f61-a3e764869a2d" alt="Little Blueprint" width="32" height="32">

The **Little Blueprint** will become a familiar tool that you'll use often. Its primary use is to save your tiles as a structure or a copy of the tiles. A **Structure** is a tile(s) grouped by a Little Blueprint that acts as a block rather than individual tiles. Being able to place copies of your tiles and structures will help to speed up your builds. In addition to this, you can set each structure with a specific **Structure Type**. These include but are not limited to a ladder, door, bed, and storage. We cover all of these and other structure types in further detail in this wiki. 

# How to use?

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

## The Blueprint Recipe Interface

The Little Blueprint's structure recipe interface has undergone significant changes since its initial introduction. It may not look familiar if you used it in previous versions, but it still does all the same and more. 
<p align="center">
<img src="https://github.com/user-attachments/assets/cbe12981-1098-4f2c-b1ac-754d222a6dd7" alt="Little Blueprint Structure Interface Save" width="1280">
</p>

### Hierarchical Structure List

In the image above, the panel on the left, where "<fixed 0>" is highlighted in yellow, is the hierarchical tree list of structures. It will show the order of the parent-child relationships for all structures in the blueprint. The order structures are placed inside the hierarchy is only important to pay attention to when working with doors, as parent doors will move all of their child structures. Each structure will be labeled with either its user-set name or its Child ID, along with its structure type. The following example illustrates how the hierarchy displays names when custom names are applied.

<p align="center">
<img src="https://github.com/user-attachments/assets/83ccc0c4-7722-42f0-a8b3-63a78ac3bedd" alt="" width="510" >
</p>

In the image above, the "Sign Post" is the root or top parent of all other structures saved inside the blueprint. It will always have a child ID of zero. In this instance, each structure has a child ID of zero because it is the first child of its parent. Continuing to reference the image above, the "Chains" structure is the child of "Sign Post" and the parent of the "Sign" structure. 

### Structure Type List

The Structure Type List is located at the center top of the interface. In the image below, "Fixed", which is shown in the box at the top, indicates the type of the highlighted structure in the hierarchical list. Clicking it will list all the structure types you can select. To scroll, use the mouse's scroll wheel. Once selected, additional settings will appear below the type list, and the structure you have highlighted in the hierarchy list will become that type of structure.

<p align="center">
<img src="https://github.com/user-attachments/assets/36b5914c-39c7-417b-97a4-421dfd3be333" alt="Structure Type Menu" width="720">
</p>

### Structure Modify Controls
The series of square buttons under the hierarchical structure list helps to control the order, position, and even add or remove structures inside the blueprint. 
<p align="left">
<img src="https://github.com/user-attachments/assets/d33d8af7-f4c0-4017-b331-5345ccffb9dd" alt="Structure Modify Controls" >
</p>


### Add Structure 

<img src="https://github.com/user-attachments/assets/4be6f439-7483-4478-b7dd-c4b1e0b0692a" alt="Add Structure" width="32" >

Clicking the Add button will open an additional layer that lists the structures in the inventory. 