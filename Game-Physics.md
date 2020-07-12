# Game Physics
## Basic game physics concepts:
**Materials** are the most basic level of inanimate object in the game. Materials are assigned physical properties such as durability, melting/boiling point, color (maybe override-able as needed?), density, flammability, and hardness(?). 

_Examples: wood, water, sand, carrot, flesh(?). Some materials are described by size (a block of wood); others are described by quantity (a handful of sand, a bucket of water)._

Entities are made out of materials. They have their own properties such as dimensions (or just general size), mass, and volume, and they also have a **composition**. The **composition** is a list of materials with weighted percentages (and some sort of homogeneity?); any physical properties of a material will be inherited by the **object**.

When a body executes an intent in the world, some sort of check is made to determine what action happens, involving any target objects.

_Example:_

You are in the alley next to the inn. There is a bird, a barrel, and a pile of trash.
>kick barrel

First, the game makes a **check** to see what force the player applies, using their base ability to perform actions such as a kick, the strength of their leg, any other stats which may modify a kick (special Boots of Kicking, high martial arts skill, etc), and possibly a randomness factor. The output of this check is a **force**(?). Second, the game makes a **check** to see how much force the barrel can withstand/what happens to it when this much force is applied.
>The barrel topples over, and you hear the sound of sloshing liquid inside.




(?) = Not sure whether to include, remove, or change to something else