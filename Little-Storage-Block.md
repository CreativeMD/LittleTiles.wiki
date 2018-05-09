
![WIP](https://user-images.githubusercontent.com/29471180/39798048-47525ca6-5335-11e8-831e-44512823da40.png)

# This post is super WIP. Information is incomplete and images are still being edited. While you're waiting for the full version, please reflect on this marvelous quote:


"Little kids have it so easy... Cuz they can put Li'l in front of their name, and right off the bat everyone thinks they're cute! Well fine then! I want everyone to start calling me Li'l Tiles! See? Just by adding that, my cuteness goes up by at least like, 10%. Right? Yeah, the world doesn't have nearly enough "Li'l"s! More "Li'l"s would lead to the salvation of the world! Just imagine... "Li'l Arsonist," "Li'l War Criminal," "Li'l Destruction of the Environment"...! "Li'l Hit and Run," "Li'l Death Tax," "Li'l Great Depression"! Even the darkest subject can suddenly become brighter! Our dreams are expanding-ding-ding!"




***


# Little Storage Block

![](https://i.imgur.com/WNMXJQK.png)

## About

**[EXAMPLE GIF HERE]**

**[MOVING GIF HERE]**

![moving](https://user-images.githubusercontent.com/29471180/39797864-802ca564-5334-11e8-8112-f2b6e6243e5d.gif)



## The GUI

**[IMAGE HERE]**

**[INVISIBLE GIF HERE]**

![invisible](https://user-images.githubusercontent.com/29471180/39797866-80d949b8-5334-11e8-8708-1605d36122f8.gif)

## Setting up a Storage unit

1. First, take the structure you wish to turn into a Storage Structure. Let's use this crate as an example:

![2018-05-09_01 38 07](https://user-images.githubusercontent.com/29471180/39797730-dd9b6b64-5333-11e8-99cf-6613f96add69.png)

![2018-05-09_01 38 09](https://user-images.githubusercontent.com/29471180/39797733-df098cba-5333-11e8-8c7f-b37f4008c020.png)

2. Next, we'll fill the bottom of it with storage block tiles. In this case we filled a 12x12x1 area using the Chisel in the 16 grid setting.

![2018-05-09_02 01 03](https://user-images.githubusercontent.com/29471180/39797739-e54cdc44-5333-11e8-8eac-5519457573ec.png)

3. Next, using the Recipe, put the structure inside the recipe, select the Storage type and press Save.

![setting1](https://user-images.githubusercontent.com/29471180/39797851-71ea7e9a-5334-11e8-869d-92210f285937.gif)



**[TUTORIAL GIFS HERE]**

## Calculating the space

One storage tile is equivalent as 1 item space in your Storage Structure. Meaning 64 storage tiles are necessary to fit a full item stack (64 items).

Therefore, the amount of storage slots that will be available in the Storage Structure will be determined according to the following formula:

                          **SS = Tiles/64**

Where:

SS = Number of Storage Slots

Tiles= Amount of tiles put, considering the grid used (a full vanilla block in grid 16 is 16x16x16, or 4096 tiles, while in grid 32 it's 32x32x32, or 32768 tiles)

As an example, the following structures are physically identical, expect the left one is grid 32 and the right one is grid 16:

![2018-05-09_02 29 36](https://user-images.githubusercontent.com/29471180/39797636-72ccb6f8-5333-11e8-8a63-bf0a5a5465be.png)

Naturally, while the amount of tiles for the 16 grid one is 14*3*1=48, for the 32 grid one it's double, 28*6*2=336.

![2018-05-09_02 28 09](https://user-images.githubusercontent.com/29471180/39797641-7a4099f4-5333-11e8-8a7a-1ecad694fde0.png)

![2018-05-09_02 28 13](https://user-images.githubusercontent.com/29471180/39797639-779c82d0-5333-11e8-880e-45f3d9c0358d.png)


For the 16 grid one, the calculation of Slots would be 48/64 = 0,75 slot, which means one slots that allow for 48 items.

For the 32 grid one, the calculation of Slots would be 336/64 = 5,25 slots, which means 5 full 64 items slots and one 12 item slot.

