# Setting up your map's folder
In your `Maps` folder, create a new folder for your map.
# Making the map
Every custom map is an obj file containing a 3d model of the map. I suggest using [Blender](https://www.blender.org/) to model your map but you can use any 3d modelling program you want.
# Exporting the map
When you are done modelling, export your map as a .obj file. Put it in the map folder you just made and name it `map.obj`.
# Extras
Extra info related to map making
### object values
some objects have options you can modify, you do this by putting something that looks like this in the object name: `optionName[value]`
### Ladders
Adding `ladder` to the name of any object in blender will make it a ladder.
Ladders in Crab Game only go in one specific direction, and this direction is based on the rotation of the ladder. Unfortunately, rotating objects in blender does not change this, as rotation in blender is separate from rotation in unity. to fix this, you need extra keywords in the object's name to specify how much to rotate the ladder once it gets placed ingame. These are: `flip` to rotate 180 degrees, and `rot90` to rotate 90 degrees. `rot90` is used to make sure the ladder is on the right axis, and you use `flip` if the ladder controls are backwards.
### Tires
Adding `tire` to the name of any object in blender will make it a tire ingame. You can make these any size but I suggest making them at least 1 unit tall so that the player can tire jump.
the `tforce[]` option adjusts the strength of the tire.
### Boom
"Boom" objects are the ones that push you back when you touch them, you can make one by putting `boom` in any object's name.
the outward force can be modified with `bforce[]` and an extra upward force can be modified with `upforce[]`
### Spinners
You can make a spinner by adding `spinner` to the name of an object. By default they rotate 3 degrees every frame but you can change this with `rot[]`
### nocol
if you add the `nocol` keyword to an object, it will not get a collider, and will ignore all other keywords.
### Custom Materials
as long as you have "material groups" selected in the blender export window, solid color materials will be exported to map.mtl 
### Thumbnail
By default your map will have a simple white rectangle as it's button in the map selection menu. you can change this by adding a `map.png` to the map's folder.

### an Example
There is an example map that uses all the features of the mod, you can get the .blend file [here](https://github.com/o7Moon/CrabGame.MapMod/blob/main/Examples/testmap.blend) and the exported map folder [here](https://github.com/o7Moon/CrabGame.MapMod/tree/main/Examples/TestMap).