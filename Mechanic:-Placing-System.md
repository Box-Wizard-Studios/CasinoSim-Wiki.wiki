This is information is regarding the placement system:
The placement system allows players to design, order and build their casino as they wish. 

The placement system can be activated by opening the [Build Menu](https://github.com/Box-Wizard-Studios/CasinoSim-Wiki/wiki/UI:-Build-menu) Ui and selecting an object to place. When placed a "Ghost" of the object will be left in its place and a order for the item will be added to the next [Delivery](https://github.com/Box-Wizard-Studios/CasinoSim-Wiki/wiki/Mechanic:-Delivery-System) Once the delivery arrives, players and or AI workers (if unlocked) can pickup the box and deliver it to the "Ghost" location to build the object. 

***
**Ghost Mode:** Ghost mode is a state where a "fake" ghost version of the object is shown to the player, this is used to represent where the built item will sit, its size, color and more. Players can use this a reference.  

# Constraints:
* When moving the "Ghost" mode around, when it appears green it is within a placeable area. However, if the object overlaps with another item or is on top of a location not found within the bounds of the players casino it will turn red indicating that the player cannot place the item.  

# Finer Controls:
* **Free Form Mode:** The default placement mode, allows players to freely place objects where ever the center of their screen looks.    
* **Grid Mode:** Holding "Grid Mode" (Refer to controls page) allows placement based on a grid instead of freeform.
* **Grid Snap Size:** Pressing the "Grid Snap Size" (Refer to controls page) allows changing of the grid size to allow finer movement.   
* **Rotation:** Pressing the "Rotation Key" (Refer to controls page) allows rotation of items in full 360° based on a certain snapping.  

# Flowcharts
**Placement system:**

<img width="601" height="901" alt="CasionSimulatorPlacementSystem2 drawio" src="https://github.com/user-attachments/assets/3e546923-8b42-45d4-a081-bff3d2b3bc72" />
