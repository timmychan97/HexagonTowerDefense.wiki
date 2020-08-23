# Export From Blender
We need to export as FBX, as it is the community standard, and can be reimported into blender if needed.

## Preparations
Before we export, we will have to give the different elements proper names. Materials should have a global unique name before exporting.

1. Go to you Outliner Editor (basically the Hierarchy, which you see a list of objects)
2. Change the _Display Mode_ to "Blender File". (The second button on the header bar)
3. Rename the materials, and remove unwanted materials.

## Static Models
1. Select the object you want to export.
2. Export > Fbx(.fbx), and configure the export settings as follows:
```
Include           	> Selected objects              	[✓]       	// Only export the selected objects
Transform         	> !Experimental! Apply Transform	[✓]       	// Prevent scaled up objects, and gives correct rotation in Unity
```
3. Leave all other settings as default, and export. (You can right click and _Reset to Default Value_)

## Objects with animations
To export animated objects, you will have to do some additional preparations and configurations.
### Additional Preparation
Actions (animations) that is not meant to be exported must be removed before exporting.
1. Rename the actions, and remove unwanted action. (in Outliner > Blender File _Display Mode_)
2. Select the armature object and enable _Pose Position_

### Export
1. Delete all objects in the scene which you don't want to be exported.
2. Export > Fbx(.fbx), and configure the export settings as follows:
```
Include           	> Selected objects              	[ ]       	// Export all objects on scene
Transform         	> Apply Scalings                	[FBX All] 	// Prevent scaled up Armature, which could raise errors to Cloth in Unity
Transform         	> !Experimental! Apply Transform	[✓]       	// Prevent scaled up objects, and gives correct rotation in Unity
Armature          	> Add Leaf Bones                	[ ]       	// Remove redundant bones which gives performances overhead in unity
[✓]Bake Animation 	> NLA Strips                    	[ ]       	// Remove memory overhead on animation data
```
3. Leave all other settings as default, and export. (You can right click and _Reset to Default Value_)

### Details:
Cloth simulations in Unity have bugs. Check the official bug tracking page [here](https://issuetracker.unity3d.com/issues/adding-cloth-component-to-skinnedmeshrenderer-changes-bounds). In order to get cloth simulations working, we need to get ALL children objects of the imported FBX model to be of scale (1, 1, 1). Using the default `Apply Scalings: [All Local]` configuration makes the Armature object scaled to (100, 100, 100). Thus `Apply Scalings                : [FBX All]` must be set.

---
# Import into Unity
Imported models should change its material configuration to "Use External Materials (Legacy)" and the materials need to be reconfigured manually in Unity. This is the result of the difference in material system used by Blender and Unity. The smoothness must be applied manually in Unity. And the same goes for textures.

For animated objects, you will need to do additional import configurations. Ask [@timmychan97](https://github.com/timmychan97) for details, before trying on your own. Else you will most likely waste a lot of time before figuring out how to get the desired outcome.
