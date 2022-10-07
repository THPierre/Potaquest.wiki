# **Summary**

The playable build is available at this link : https://thibautpierre.itch.io/potaquest

Potaquest is a school project made on Unity and running on android. This project was made by the Potateam, a team composed of me and 3 other students of the L3di degree, focused on video game creation. I was in charge of programming and asses integration. The team was made of Nino Intsaby, who was in charge of game design, Jade Brunea, who was in charge of 3D and 2D visuals in the game, and Gwen Le Beau, who was in charge of 3D and 2D Animations

Potaquest is a 2D puzzle game in a 3D scene to add depth to the levels, made in Unity and running on Android. 
The team was composed of one game designer, one programmer and two game artists/animators. 

# **Story**

The game retrace the story of Ambo, the King of the potatoes, in his quest of findings his friends and family, that were captured by a mysterious threat.
the character can manipulate objects with his telekinetic powers.

# **Gameplay**

The gameplay is a 2D puzzle game with plateformer elements. The Levels are composed of a grid of blocks, with different roles. The more important one are the nteractibles objects, that can be moved with the finger to make a path for your character. 

The player has a simple pathfinding script to make it move through the level. It can walk, jump over a hole of 1 block and can climb up 1 block. If there is a hole of more than two blocks, or a wall of more than 2 blocks, the player will stop itself from moving, and that means that you need to moves some objects or trigger something to advance forward in the level.

The most present block in the game are the statics block. Those blocks cannot be moved by player. However, the gravity static can fall, but cannot be interacted with.
There is several blocks you can interact with in the game. The most present are the blocks with a lighter color, so you can distinguish them from the blocks that can't be interacted with. You can move them by selecting them and then tap the grid that will appear to make the block move to that location. The most basic one does not have gravity, meaning it will float if you move it in the air, 

However, there is a movable block affected by gravity. That means if you move this block, it will fall off until it reaches the ground. This block can be used to triggers mushrooms, that act as buttons, that open doors when triggered (These doors can also act as bridges in some harder levels). You need to make the gravity blocks fall on the mushroom to trigger it.

There is two types of mushrooms. one that can be only activated once, meaning that even if you move away the gravity block, the mushroom will stay crushed and won't reopen/reclose its depending gates objects, and one that can be reactivated, meaning it will reopen or reclose its gates when its is no longer crushed by a gravity block.
