Instead of defining "issues" for everything, this is a list of possibilities and ideas. The issue list will be used for distinct tasks that are easy to classify as done or not done.

# Animated models
* The player itself is currently a frog model. Instead, it should be a humanoid.
* There are only two kinds of monster models. This should be extended to more types.
* It could be possible to have a better physical simulation. For example, when walking on ground that slopes, one leg should fall lower than the other.
* The models shown for other players is even worse than the frog.
* Monsters can have more variations, using colors and textures, for the same model.
* Investigate the use of [IQM files](http://lee.fov120.com/iqm/) for models instead of dae (Collada files).

# Sound
* There should be sound from monsters moving.
* Use echo from sound when in a cave.
* Support footstep sounds that depends on the material. Currently, there are only two sounds depending on being in water or not.

# Construction mode
* It would be possible to have a better "select-manipulate" way of working. A face on a block is selected, and then a command is requested that does something. E.g. deleting the block, adding another block, adding a copy of the same block type. It would allow for multiple face selection.
* Add a mechanism that allows activator blocks to be updated. Today, they have to be removed and replaced with a new one.
* Show chunk borders on the minimap and the full map.

# In-game dialogs
* The dialog for configuring an activation block need to be defined as an in-game dialog. Currently, an external dialog is popped up, which will sometimes not be visible to the player.

# Camera management
* Sometimes, the view will show things behind walls. This happens when the camera is too near walls. Either an algorithm can be used that prevents the camera from coming too near, or a mechanism that shows a replacement instead of what is behind the wall.

# Chunk drawing
* The borders between the chunks can be seen today. There is a mechanism to make the world smooth, which need to be improved.
* The underground look need to be improved. E.g. adding stalactites, wet surfaces.

# Magical portals
* There should be a tool tip with information that says a little about the destination.

# General graphical techniques
* Implement for [Screen Space Ambient Occlusion](http://en.wikipedia.org/wiki/Screen_space_ambient_occlusion). There is an attempt already, but it doesn't work.
* Use compressed textures. This will save GP memory, as well as speed up rendering.
* Use a [LOD](http://en.wikipedia.org/wiki/Level_of_detail) algorithm for chunks.
* The current use of billboarding is only basic. Trees far away are replaced, and shadows from trees are replaced. But it is too easy to notice the change. The technique can be extended to more types of objects.

# Combat
* The attack buttons should be shown in the UI, with tooltips.

# Installation
* Support distribution to Linux

# Resource allocation
* Chunks are not freed from RAM. Sooner or later, the game client will run out of RAM and crash. But it seems to take a while.
