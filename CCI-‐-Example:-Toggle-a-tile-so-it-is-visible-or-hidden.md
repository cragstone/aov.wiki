First, go the **Tile Controls** menu create the tile you want to be able to show/hide.

In this example I am going to create a tile for "outlaws" on a scene. Once created copy the UUID and note it down (Scene.WsYOp5YPavXWvLRT.Tile.2uCJ5fuqCiUbeuWe for my example).

<img width="735" height="496" alt="image" src="https://github.com/user-attachments/assets/9a83a92b-fdb2-465c-8eba-9f4170234669" />

Now create two more tiles - one for a green eye, and one for a red eye - the icons are in the systems/aov/art-assets folder (eye-green.svg and eye-red.svg) Make sure these tiles are set as "not visible" so player's don't see them

<img width="323" height="192" alt="image" src="https://github.com/user-attachments/assets/2d6d0e8c-e80b-489c-837e-14187aa44f79" />

Now move to the **Region Controls** menu.

* Create a shape (I'm using rectangle) and draw it over the green eye - you'll get a pop up box for the settings:
* On the Identity tab give it a name (e.g. Show Outlaws)
* On the Behaviours tab click the "+" icon to add a Region Behaviour. You can add multiple behaviours
* For the behaviour, select "CCI Tile Toggle" for the Type and give it a name (e.g. Visible)
* The system will only let GMs toggle these tiles on/off
* As we want to make the "outlaws" tile visible to the players tick the **Show** box
* Paste the UUID for the token you want to show in to the Select Title box and click the "add" icon to the right. The relevant tile reference will appear above the "Select Tile" box.
* We'll discuss the other input boxes below
* Click Update Region Behaviour to save the changes and then **Update Region**
* Repeat the above for the 'red eye' but don't tick the **Show** box

<img width="969" height="1106" alt="image" src="https://github.com/user-attachments/assets/86fe35e8-a93c-4234-b205-1569c0d3a47e" />

Now go back to the **Token Controls** menu and if you click on the green eye the "outlaws" tile goes a solid colour and is visible to players, and if you click on the "red eye" the "outlaws tile" fades and is no longer visible to the players.

As an alternative, you could ignore the red and green eyes and set one region behaviour up on the main tile with a behaviour to Toggle the tile on/off