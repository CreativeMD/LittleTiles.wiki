## Configuration
> [!WARNING]
> **This page is still being written, the data may not be complete.**

# What is the Little Blueprint <img src="https://github.com/user-attachments/assets/e2f0628d-baa4-442e-8f61-a3e764869a2d" alt="Little Blueprint" width="32" height="32">

The **Little Blueprint** will become a familiar tool that you'll use often. Its primary use is to save your tiles as a structure or a copy of the tiles. A **Structure** is a tile(s) grouped by a Little Blueprint that acts as a block rather than individual tiles. Being able to place copies of your tiles and structures will help to speed up your builds. Additionally, you can assign a specific **Structure Type** to each structure. These include, but are not limited to, a ladder, a door, a bed, and storage. We cover all of these and other structure types in further detail in this wiki. 

# How to use?

Most of the Little Tools use only the left or right mouse button, but the Little Blueprint uses both mouse buttons. They are used to select the first and second points that will define the cubed area that the blueprint will save. Currently, the blueprint can choose only a cubed area at a grid size of 1. Once two points are selected, press the **Configure Tool Key** to open the first settings interface, as seen in Figure A.
<p align="center">
<img src="https://github.com/user-attachments/assets/a73a852a-2af4-42b6-9251-64fdf4955c8c" alt="Little Blueprint Save Configure" width="510">
<br /><b>Figure A: Little Blueprint Save Configure</b>
</p>

* At the top is a drop-down menu that only lists "_**Area**_" at the moment. Below that are four checkbox options. 
* When the first option, "_**Include Vanilla Blocks**_," is selected, the blueprint will save any whole, non-tile entity block. This excludes blocks such as slabs, chests, furnaces, and stairs. 
* The second option, "**_C&B Blocks_**," will be locked unless you have the mod Chisel & Bits installed and there are bits within the selected save area. When checked, it converts those bits into tiles. 
* The "_**LittleTiles Blocks**_" option will save any tiles within the save area. 
* Lastly, when the "**_Remember Structures_**" option is selected, the blueprint will retain the structure type of any structure it has. When unselected, it will save the structure as tiles instead. For example, an Advanced Door structure needs to be modified. In that case, unchecking this option will cause the door to become tiles that can be modified once saved and placed as a copy. 

Under all of those options is a slide bar to control the scale of the tiles. In Figure A, it is saving tiles made in a grid size of 16. We can make it shrink to the largest grid size enabled. In this case, the grid size is 32. Therefore, it will reduce the structure to half its original size if set to 32. This is also true but in reverse, for a grid size of 8, where the structure is doubled in size. Clicking **_"Clear"_** will wipe the two points that have been saved, and they will have to be selected again. Clicking "_**Save**_" will open the next interface for controlling the structure's behavior, as seen below.

## The Blueprint Recipe Interface

The Little Blueprint's structure recipe interface has undergone significant changes since its initial introduction. It may not look familiar if you've used it in previous versions, but it still performs all the same functions and more. 
<p align="center">
<img src="https://github.com/user-attachments/assets/cbe12981-1098-4f2c-b1ac-754d222a6dd7" alt="Little Blueprint Recipe Interface" width="1280">
<br /><b>Figure A1: Little Blueprint Recipe Interface</b>
</p>

### Hierarchical Structure List

In Figure A1, the panel on the left, where "<fixed 0>" is highlighted in yellow, is the "_**Hierarchical Structure**_" tree list of structures. It will display the order of "_**parent-child**_" relationships for all structures in the blueprint. The order in which the structures appear in the hierarchical list is only necessary to pay attention to when working with doors, as parent doors will move all their child structures. Each structure will be labeled with either its user-set name or its "_**Child ID**_", along with its structure type. Figure A2 illustrates how the hierarchy displays names when custom names are applied.

<p align="center">
<img src="https://github.com/user-attachments/assets/83ccc0c4-7722-42f0-a8b3-63a78ac3bedd" alt="" width="510" >
<br /><b>Figure A2: Structures Named</b>
</p>

In Figure A2, the "Sign Post" is the "**_Root_**" or top parent of all other structures saved inside the blueprint. It will always have a child ID of zero. In this instance, each structure has a child ID of zero because it is the first child of its parent. Continuing to reference Figure A2, the "Chains" structure is the child of the "Sign Post" and the parent of the "Sign" structure. If the hierarchical order of the structures were not correct for the build in the past, the order would have to be corrected by placing them back in the proper order and saving them again. However, the structures in the hierarchical list can now be rearranged within the structure by either dragging or using the Structure Modify Controls located below the list. As shown in Figure A3, you can change the child ID of a structure, swap a child structure with its parent, or move a child structure from one parent to another by dragging the structures.

<p align="center">
<img src="https://github.com/user-attachments/assets/76e7e0ab-b377-4964-9329-bf3a5aac3e69" alt="Click and Drag" width="255" >
<br /><b>Figure A3: Click and Drag</b>
</p>

In Figure A3 above, the "Sign" structure is going from the child of "Chains" to the second child of "Sign Post."

### Structure Type Menu

The Structure Type menu is located at the center top of the interface. In Figure A4, "Fixed," which is shown in the box at the top, indicates the type of the highlighted structure in the hierarchical list. Clicking it will list all the structure types you can select. To scroll, use the mouse's scroll wheel. Once selected, additional settings will appear below the type list, and the structure highlighted in the hierarchy list will be converted to that type of structure.

<p align="center">
<img src="https://github.com/user-attachments/assets/36b5914c-39c7-417b-97a4-421dfd3be333" alt="Structure Type Menu" width="720">
<br /><b>Figure A4: Structure Type Menu</b>
</p>

## Structure Modify Controls

The series of square buttons under the hierarchical structure list helps control the order and position, as well as add or remove structures within the blueprint. 

<p align="center">
<img src="https://github.com/user-attachments/assets/d33d8af7-f4c0-4017-b331-5345ccffb9dd" alt="Structure Modify Controls" width="155">
<br /><b>Figure B: Structure Modify Controls</b>
</p>

### Add Structure <img src="https://github.com/user-attachments/assets/4be6f439-7483-4478-b7dd-c4b1e0b0692a" alt="Add Structure" width="32" >

Before selecting the "_**Add**_" button, choose an existing structure from the Hierarchical Structure List to be the parent of the added structure. Clicking the Add button will open the additional layer, shown below, where structures in the inventory can be added to the blueprint. The panel on the left side shows the list of structures in the inventory. After selecting a structure, the middle panel will display the hierarchical structure list for that structure. Additionally, in the middle panel, structures can be unchecked to prevent them from being added to the blueprint. The panel on the right is identical to the Camera View panel in the blueprint's recipe interface, excluding the animation play controls.
At the bottom of this layer, there are three buttons. "_**Cancel**_," as its name implies, will end the structure-adding process. "_**Reload**_" will refresh the list of structures in the inventory. And lastly, "_**Import**_" will add the selected structures to the blueprint.

<p align="center">
<img src="https://github.com/user-attachments/assets/e13231ac-e6ad-4489-92e5-d78a6c02ce04" alt="Add Structure" width="720">
<br /><b>Figure B1: Add Structures</b>
</p>

### Duplicate Structure <img src="https://github.com/user-attachments/assets/377d424f-f568-4845-86cc-627b89ca267b" alt="Duplicate Structure" width="32" > 

Clicking the Duplicate Structure button copies and pastes the currently selected structure from the hierarchical structure list to the blueprint. It will appear as if nothing was added, as the original structure overlaps with it. Clicking save after duplicating will result in an error stating that there are overlapping tiles. To fix this, please review the "Move Structures" button under "Structure Modify Controls." Or click the Delete button if it was a mistake.

### Delete Structure <img src="https://github.com/user-attachments/assets/fddc6e7a-fb77-4a85-b96b-955cb1e3dc4a" alt="Delete Structure" width="32" > 

When the Delete button is pressed, a verification layer will appear, asking to confirm the deletion of the selected structure. The hierarchical structure list can be used to choose the structure to be deleted.

### Move Structure Up / Down <img src="https://github.com/user-attachments/assets/6bdd1a6c-6810-4fb1-bf13-9cd11b7959c8" alt="Move Structure Up" width="32" > <img src="https://github.com/user-attachments/assets/556b480f-6869-4e59-a47b-83b0957b52cd" alt="Move Structure Down" width="32" > 

Selecting either the Move Structure Up or Move Structure Down buttons will move the currently selected structure inside the hierarchical structure list to be moved inside its parent. This will change the chosen structure's child ID.

### Move Structures <img src="https://github.com/user-attachments/assets/4a32fbd2-8b6b-4a0f-a987-fe65009d13b7" alt="Move Structures" width="32" >

The Move Structures button is used to move the physical location of the structures. When pressed, a new layer, shown below, will open, providing controls for moving one or more structures inside the blueprint. 

<p align="center">
<img src="https://github.com/user-attachments/assets/a1e633e1-a794-48a0-b361-17cfb242d1da" title="Move Structures" width="720">
<br /><b>Figure B2: Move Structures</b>
</p>

On the left side is the "_**Structure Select**_" panel that lists the hierarchical structures of the blueprint. This is where the structure(s) to be moved are selected. By default, it allows one structure to be moved at a time, but if the "_**Move selected**_" button at the bottom is pressed, it will switch to "_**Move checked**_." When Move Checked is active, any structure with a check next to it will be moved. You can see this change in Figure B2. Once the structure(s) are selected, the controls in the middle, "_**Structure Movement Controls**_," will move the selected structure(s). In the first text field that contains "0", the structure(s) will move by that many blocks. Next to it is the "_**Grid Size**_" drop-down menu, set to "16," which determines the grid size that the following text field will adhere to. The last text field, which contains "1," will move the structure 1/16 of a block. If the drop-down menu were set to "32," it would move the structure 1/32 of a block. Lastly, the compass direction will determine the direction of the movement previously spoken of. The panel on the right is identical to the Camera View panel in the blueprint's recipe interface, excluding the animation play controls. The "_**Cancel**_" button on the bottom left will exit the Move Structures layer without saving any changes you made. The "_**Test Overlap**_" button on the bottom right will verify that no structure's tiles are currently overlapping or intercepting with one another. If there are overlapping tiles, they will be highlighted in red in the Camera View. The "_**Save**_" button at the bottom right will save any changes made to the movement. However, it will not take effect fully unless you click the Save button within the Blueprint Recipe Interface as well.

### Merge 2 Structures <img src="https://github.com/user-attachments/assets/c06a6f7a-6f22-40ad-84c3-7d3dc05a7910" alt="Merge Structures" width="32" >

Before clicking the "_**Merge 2 Structures**_" button, select one from the structure hierarchical list that you want to merge into. After pressing the button, an additional layer will open, asking to choose a second structure from the hierarchical list. As shown in Figure B3, a drop-down menu displays all other available structures that are already part of the blueprint. Clicking "_**Cancel**_" will end the process and prevent the merge from taking place. Whereas pressing "**_Save_**" will apply the merge between the two structures. However, this will not fully take effect until the save button is clicked in the blueprint recipe interface.

<p align="center">
<img src="https://github.com/user-attachments/assets/17e8ed98-d1fd-4079-a531-4ce8760bc787" title="Merge Structures" width="360">
<br /><b>Figure B3: Merge Structures</b>
</p>

## Camera Viewport
On the right side of the blueprint recipe interface is the "_**Camera Viewport**_." This is where the current structure and any accompanying animation can be viewed. The viewport can also be used to assist in troubleshooting structures.

<p align="center">
<img src="https://github.com/user-attachments/assets/c9fdb468-24c9-4d22-a0c4-c21b3fa7ba0c" title="Move Structures" width="520">
<br /><b>Figure C: Camera Viewport</b>
</p>

### Change perspective mode <img src="https://github.com/user-attachments/assets/7dabba7d-dd81-4638-9f42-e4a86938412f" alt="Change perspective mode" width="32" >
By default, the camera in the viewport is focused on the center of the structure. To control the camera, use the WASD keys or hold the left mouse button and drag to rotate. With the Shift and Space key, or the scroll mouse wheel, the camera will zoom in or out. Then, when the right mouse button is held and dragged, the camera will move left, right, up, or down relative to the view.