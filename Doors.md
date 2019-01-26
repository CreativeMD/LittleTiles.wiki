# 1. About

_Door_ and _Sliding Door_ are Structure types for the Little Recipe. With these function it's possible to not only create door, but all kinds of rotating and sliding structures. Comparing to Minecraft doors, there are a few advantages:

   * Any Little Tiles structures can be used as a door.
   * There is no size limit for doors.
   * They rotate in a axis that can be set in a X, Y or Z position. 
   * The door is animated, which means it won't just change between a open and closed state. 
   * As of pre100, rotating and sliding doors have collision boxes and will push all entities during animation.

## 1.1 Rotating Door

When creating a rotating door you are able to select the axis in which the door will rotate. This means that, unlike vanilla Minecraft doors, you can create doors in a variety of shapes and movements. This rotation movement can be done in all three axis. There's also two types of rotation: orientated and fixed.

### 1.2 Sliding Door

When creating a sliding door you are able to select the direction in which the door will slide. This direction can be in all three axis, towards positive and negative values.

### 1.3 Advanced Door

This door combines both door types, allowing you to create a timeline of events in order to make complex door movements.

# 2. GUI


## 2.1 Rotating Door

![2018-05-17_16 49 06](https://user-images.githubusercontent.com/29471180/40274665-e48c724c-5bb2-11e8-8edc-bab20ba60e1a.png)

### 2.1.1. Structure Type 
Allows you to select the type of Structure.  
### 2.1.2. Swap Axis 
Allows you to change which axis will be rotated.  

Here are a few example of how the axis swap looks, and how the same door behaves in each of them:

**CASE 1:**

![2018-05-19_21 53 08](https://user-images.githubusercontent.com/29471180/40274668-ec088574-5bb2-11e8-8142-e363fd1da798.png)

![door axis 1](https://user-images.githubusercontent.com/29471180/40274751-aac013f4-5bb5-11e8-83ae-0f072ed05d8f.gif)

**CASE 2:**

![2018-05-19_21 53 11](https://user-images.githubusercontent.com/29471180/40274669-ed6a954c-5bb2-11e8-9bb4-0bf84d38cc52.png)

![door axis 2](https://user-images.githubusercontent.com/29471180/40274752-aadd888a-5bb5-11e8-84f8-9196c18f8b35.gif)

**CASE 3:**

![2018-05-19_21 53 03](https://user-images.githubusercontent.com/29471180/40274666-e715a768-5bb2-11e8-96ab-26472387950a.png)

![door axis 3](https://user-images.githubusercontent.com/29471180/40274753-aafb1ada-5bb5-11e8-8207-e40632e7af2c.gif)

### 2.1.3. Reset View 
Resets the view to the original point of view.
### 2.1.4. Flip View 
Flips the view to the opposite side.

![door flip view](https://user-images.githubusercontent.com/29471180/40274767-db5fe980-5bb5-11e8-8178-2fd979278ada.gif)

### 2.1.5. Swap Normal 


### 2.1.6. Axis Control 
Use these arrow keys to control where the axis will be located. Holding CTRL while clicking the arrow keys will make you move the axis by one block (16 pixels) instead of 1 pixel.

![door ctrl](https://user-images.githubusercontent.com/29471180/40274762-d8cc1a9a-5bb5-11e8-8411-29f60ef3fa4e.gif)

### 2.1.7. Even Selection 
Allows you to set the axis in a point between pixels (whatever the grid is).

![door even](https://user-images.githubusercontent.com/29471180/40274765-da8a55cc-5bb5-11e8-89e6-18e9b37c08ec.gif)

### 2.1.8. Save 
Saves the Settings

### 2.1.9. Duration 

Allows you to select the duration in which the door will perform their animation.

The duration in seconds is **[(Number in the Settings)/20]**, meaning the default 50 duration takes 2,5 seconds to open.

Here's and example of different animation times (10, 50, 180);

![door duration](https://user-images.githubusercontent.com/29471180/40274764-d971a000-5bb5-11e8-96a8-e8ea1422e25b.gif)

### 2.1.10. Preview Window
Previews the block in the selected view point. This will allow you to select the exact spot to put the axis in. You can move the preview by holding left mouse button and dragging around the preview area. Also shows the side the door is facing relative to the X Y Z coordinates.
### 2.1.11. Axis
This green dot represents the axis. It will always show the axis as if it were going through the preview window, instead of showing it's length. Imagine like it will rotate that pixel while staying in place. Put it wherever you want the axis to be.
### 2.1.12. Door Preview
This represents the door you're making. In this case, it's viewed from the upper position.


## 2.2 Sliding Door

![2018-08-12_19 59 30](https://user-images.githubusercontent.com/29471180/44007457-1fb0e1cc-9e6c-11e8-9af3-e7b4cfc2fe7e.png)

### 2.2.1. Structure Type 
Allows you to select the type of Structure.  
### 2.2.2. Slide Direction
Allows you to change the direction the door will slide to. There are six options: Up, Down, North, South, West and East.

**UP**

![door up](https://user-images.githubusercontent.com/29471180/44007460-263960aa-9e6c-11e8-8575-e07782cfcf20.gif)

**DOWN**

![door down](https://user-images.githubusercontent.com/29471180/44007461-2743f884-9e6c-11e8-8d82-ee893a4f9d42.gif)

**NORTH**

![door north](https://user-images.githubusercontent.com/29471180/44007462-283b16b4-9e6c-11e8-86e7-f699c39e034b.gif)

**SOUTH**

![door south](https://user-images.githubusercontent.com/29471180/44007463-291c3784-9e6c-11e8-9258-1a8d1e70bdd3.gif)

**WEST**

![door west](https://user-images.githubusercontent.com/29471180/44007464-2a93a020-9e6c-11e8-96f9-7fa0b2da37a4.gif)

**EAST**

![door east](https://user-images.githubusercontent.com/29471180/44007465-2b9bb322-9e6c-11e8-8074-1e974465105e.gif)

### 2.2.3. Movement Distance
Allows you to set how much the door will move. The following gif shows the difference between distances of 32, 16 and 8 pixels. 

![door distance](https://user-images.githubusercontent.com/29471180/44007459-23cded86-9e6c-11e8-8295-c29c8e4bc7df.gif)

Note that this distance is relative to the grid the door is made of: if the door is 32 grid, a setting of 32 would move it one block, the equivalent of a setting of 16 for a 16 grid door. Also, the animation speed is the same regardless of distance.

### 2.2.4. Reset View 
Same as the rotating door.

### 2.2.5. Change View
Same as the rotating door.

### 2.2.6. Flip View 
Same as the rotating door.

### 2.2.7. Preview Window
Previews the door on a top down view.

### 2.2.8. Duration 
Allows you to set the duration of the door animation.    

### 2.2.9. Save Settings 
Allows you to save the changes made in your door.    

# 3. Setting Up a Rotating/ Sliding Door

The set up for both door types is very similar, aside from the settings in the Recipe. You can learn more about these settings in the GUI section for each type.

Here's how to make a basic door:

3.1. Make a door using Little Tiles. In this case, we'll be using this simple door:

![2018-05-17_16 43 02](https://user-images.githubusercontent.com/29471180/40274833-8f0219da-5bb7-11e8-8ce5-84106b73dd8b.png)

3.2. Put the door in a recipe by right clicking on both corners of the door (in our case, the bottom and upper part). Select your preferred settings and click Save:

![door recipe](https://user-images.githubusercontent.com/29471180/40274769-ddcad716-5bb5-11e8-9aac-2667ea8f3a13.gif)

3.3. Now, using the Wrench, extract the door from the recipe. 

![door recipe craft](https://user-images.githubusercontent.com/29471180/40274772-e84f2656-5bb5-11e8-97f5-6dc639a7cd78.gif)

This method is the same for both rotating and sliding doors. All that changes are the settings described in the GUI section.

# 4. Setting up an Advanced Door

# 5. Tips and Tricks

## 5.1 Rotating Door


## 5.2 Sliding Door


## 5.3 Advanced Door

