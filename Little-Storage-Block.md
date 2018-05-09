# This post is super WIP. Information is incomplete and images are still being edited. While you're waiting for the full version, please reflect on this marvelous quote:


"Little kids have it so easy... Cuz they can put Li'l in front of their name, and right off the bat everyone thinks they're cute! Well fine then! I want everyone to start calling me Li'l Tiles! See? Just by adding that, my cuteness goes up by at least like, 10%. Right? Yeah, the world doesn't have nearly enough "Li'l"s! More "Li'l"s would lead to the salvation of the world! Just imagine... "Li'l Arsonist," "Li'l War Criminal," "Li'l Destruction of the Environment"...! "Li'l Hit and Run," "Li'l Death Tax," "Li'l Great Depression"! Even the darkest subject can suddenly become brighter! Our dreams are expanding-ding-ding!"

# Little Storage Block

![](https://i.imgur.com/WNMXJQK.png)

## About

**[EXAMPLE GIF HERE]**

**[MOVING GIF HERE]**

## The GUI

**[IMAGE HERE]**

## Setting up a Storage unit

**[TUTORIAL GIFS HERE]**

## Calculating the space

One storage tile is equivalent as 1 item space in your Storage Structure. Meaning 64 storage tiles are necessary to fit a full item stack (64 items).

Therefore, the amount of storage slots that will be available in the Storage Structure will be determined according to the following formula:

SS = Tiles/64

Where:

SS = Number of Storage Slots

Tiles= Amount of tiles put, considering the grid used (a full vanilla block in grid 16 is 16x16x16, or 4096 tiles, while in grid 32 it's 32*32*32, or 32768 tiles)

As an example, the following structures are physically identical, expect the left one is grid 32 and the right one is grid 16:

**[IMAGE HERE]**

Naturally, while the amount of tiles for the 16 grid one is 14*3*1=48, for the 32 grid one it's double, 28*6*2=336.

**[IMAGE HERE]**


For the 16 grid one, the calculation of Slots would be 48/64 = 0,75 slot, which means one slots that allow for 48 items.

For the 32 grid one, the calculation of Slots would be 336/64 = 5,25 slots, which means 5 full 64 items slots and one 12 item slot.

