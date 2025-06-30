# Outfit Studio
_This panel is only available if you have installed [Yet Another Addon](https://github.com/Arrenval/Yet-Another-Addon)._

You can choose from several categories, combine and remove them freely by holding _Ctrl/Shift_ while selecting.

## Shapes
This menu will let you transfer and link shape keys between objects. The _Source_ dropdown has three options:

[image]

### Selected

Transfers and links shape keys from the selected object to the active one. Does not transfer deforms.

### Chest

_Only available while working in the devkit._

Transfers, links and deforms active mesh based on the three chest size categories. You select the base size of the mesh you’re working on and then select the sizes you want to target for the deforms. It works by applying a Surface Deform modifier alongside Smooth Corrective and optionally a Shrinkwrap modifier. It also assumes you’ve already fitted the mesh to one of the available base sizes.

* **Sub Keys:**  Transfers all minor chest size shape keys. Does not include deforms.
* **Shrinkwrap:**  Enables a shrinkwrap modifier to adjust the final deform. Not always necessary, but recommended.
* **Overhang:**  This tries to compensate for meshes that hang off of the breasts to give a better deform. Recommended to pin areas under the breasts you don’t want affected from this.
* **Base:**  This is the current base size of the mesh you are deforming. Will also change the size of the deform mesh when previewing adjustment values.
* **Pin:**  This vertex group will be pinned and ignored by the deform and shrinkwrap. It’s recommended to pin the area under the breasts for better results, as well as other areas that don’t need the deform. Buff and Rue deforms will ignore the pin, this is intentional.
* **Exclude:**  This vertex group will be ignored by the shrinkwrap. Only available when shrinkwrap is enabled. Use this to mark areas that clip into the body mesh or solidified parts to avoid having the shrinkwrap break the mesh.

The adjustment sliders should match your body mesh sliders. Click the eye icon to show/hide the mesh used for mesh deformation to see how the adjustments line up. Keep in mind that 30% squeeze on Large equals to 0% on the squeeze adjustment. Small will not be affected by the adjustment sliders. You can use the Base dropdown to change the default size of the deform mesh.

The size options are the deforms that will be applied. Shape keys will always be transferred irrelevant of if you are transferring the size itself. 

Because the difference between chest shapes is quite big, don’t expect the result to be perfect. It’s meant as an aid to remove most of the tedium before you finalise the size.


### Legs

_Only available while working in the devkit._

This works similarly to the Chest option, but as deforming legs is a lot simpler it only contains the sizes you want to target


## Mesh

[image]

_Backfaces_ lets you tag faces in edit mode by adding them to a vertex group. This vertex group will be read by the [exporter](https://github.com/Arrenval/Yet-Another-Addon/wiki#export) and automatically generate backfaces for you if you enable the option. If you don’t intend to generate them on export you can click CREATE to create the backfaces immediately. The faces that have been added to the group will also be assigned their own material in blender without backface culling to simulate how it would look ingame. If the mesh already has two materials this extra will not be added.

_Modifiers_ give you an overview of the shape keys on the active object. You can select a shape key and a _Deform_ modifier from the dropdown to immediately apply this modifier to the selected shape key. If you want to keep the modifier after applying, enable the pin. The deform modifier list is based on the modifiers already on the mesh. Keep in mind that the _Mirror_ modifier does not work with this function. This makes it a lot easier to work with certain modifiers on a mesh with shape keys. _Data Transfer_ modifiers also have special handling in this menu. By default Blender only considers the active shape key when applying them, which is an issue when your mesh has a mix of several shape keys. This menu makes sure the transfer is always applied to the current mix of shape keys.


## Weights

This is a specialised weight menu that will show you an overview of the vertex groups on your active mesh as well as a translation of any XIV related bones. You can filter it to show either all groups, or just ones related to _Yet Another Skeleton_.

[image]

_Remove Selected_ will remove the active vertex group and add its weights to the parent bone. It automatically finds the parent bone based on a skeleton linked to your object either via parenting or an _Armature_ modifier. This is meant as a quick aid when you want to remove something like an IVCS/YAS physics bone from loose fitting gear or skirts/dresses where it wouldn’t make sense to have them. 

_Remove Empty_ will check all the vertex groups on your active mesh and remove any empty ones. It will ignore any locked groups.


## Armature

This menu has the ability to apply a pose and/or scaling to your armature or work as a simplified animation playback menu. 

[image]

You can select a pose file on your computer to instantly apply it to the selected armature. The button next to the _Apply_ button enables scaling application instead. The rightmost button will reset either pose/animation or scaling depending on which toggle is enabled.

The addon has specific handling for animations in the devkit that should increase the performance considerably.
You can use this menu to play, seek through, and change animations. Also works outside of the devkit if your blend has animations, but the performance optimisations will not take effect.

**Note:** If you have an animation selected Blender might revert any pose you load if you make any changes to any objects. Set Animation to None if you want to avoid this. This is because Animations are also considered poses and will take precedence.


***

# File Manager
_This panel is only available if you have installed [Yet Another Addon](https://github.com/Arrenval/Yet-Another-Addon)._

## Import

This is a simple menu for importing FBX or GLTF files. After importing your files you can use the cleanup button and its options to quickly update and rename the imported files. The files you imported should automatically be selected for cleanup. This is what the options do:

[image]

* **Armature:**  This parents the meshes to the selected armature.
* **Non-Mesh:**  This removes the unused lattices from TT imports and removes the n_root.
* **Update Material:**  Fixes rendering method of the material and removes backface culling.
* **Reorder Mesh ID:**  This places the usual X.Y number at the end of object names from TexTools to the front of the names.
* **Rename:**  Rename the prefix of the files to whatever you want. Leave empty to ignore.


## Export
This menu lets you choose what body part you are exporting as well as the sizes you want. The devkit’s exporter has a lot of checks and verifications to make sure the body meshes are exported as intended. As long as you work within the appropriate collection, everything should be handled for you. [Batch Export](https://github.com/Arrenval/Yet-Another-Addon/wiki#batch-export) will automatically toggle the collections for you, but you can hide specific objects yourself that you want the exporter to ignore. _Simple Export_ will export what is currently visible for you. Both will respect the settings you choose in _Advanced Options_, except _Body Names_, _Rue Export_ and _Subfolder_ which are exclusive to batch exporting.

[image]

Both export options have an export preset made for what TT expects of FBX and Penumbra of GLTF. **Exporting is only available while in Object Mode.**

### Simple Export
Will export your currently visible scene to your selected export folder. Enter the file name of your export in the pop-up when you click export. When not working in my devkit you’ll have a more simplified export menu.

### Batch Export
_Only available while working in the devkit._

This will export specific collections based on what body part you have selected. Selecting _Chest_ will export anything visible in the _Chest_ collection. It will then export all valid combinations of the options you have selected. It will do so by applying the various shape keys on the controller meshes in each collection. If you want your gear to match these sizes you need to link them to the controller mesh via shape keys and drivers. The [Shapes](https://github.com/Arrenval/Yet-Another-Addon/wiki#shapes) menu can do this for you.

A UI showing the progress will replace the export buttons. You can’t use Blender while this process is ongoing as Blender’s export operators freeze the UI. If the progress UI is stuck after an export finishes or fails, please go to the [Settings](https://github.com/Arrenval/Yet-Another-Devkit/wiki#settings) menu in the _Overview_ and click _Reset Export_.

**Advanced Options**

* **Force YAS:**  This will force enable YAS on the controller model you are exporting and prefix the exported files with Yiggle. Use this if you want to separate your Yiggle models by name. If you already enabled YAS manually it simply works as a name toggle.
* **Body Names:**  This setting will either prepend body names based on if you’re exporting more than one body, or always append them. The conditional setting will not prepend YAB due to how I pack my own mods.
* **Rue Export:**  Because Rue can be added as a variant to other bodies and is its own standalone one, you can toggle this off to not export base Rue models if you’re only looking to export Lava/Masc standalone with the belly.
* **Check Tris:**  This checks if the meshes you’re trying to export are triangulated and prevents export if not. The error message will show a list of objects that are not triangulated.
* **Shape Keys:**  If you have any shape keys compatible with XIV’s attribute system this will keep them when exporting. These are shape keys that start with shp and are responsible for making gear fit boots/gloves and similar. Export will take a bit longer if these are detected.
* **Backfaces:**  This will automatically create backfaces from meshes that you have tagged with the Outfit Studio operator.
* **Subfolder:**  This creates a subfolder in your export directory for the body part you are exporting, i.e. “Chest”, “Legs”, “Hands”. Useful when packing models.


## Modpack
This menu gives you a quick way to convert and pack multiple models into their own options. There are two main functions of this menu, converting FBX and packaging MDL files into a modpack. There is currently no support for GLTF. FBX conversions are handled via ConsoleTools, a function of TexTools.

[image]

Except when converting to MDL, if the Status ever gets stuck this is an indicator that the modpacker failed. Report what part it got stuck on if you run into errors.

**Any modpack created will be output in the main FBX folder, a rolling backup of the previous five modpacks will also be saved.**

**Note:** This converter does not work with TT’s transaction system. It will require you to run TT on a separate copy of your game install in **UNSAFE** mode. This is because ConsoleTools checks the currently loaded attributes and materials of your game files when converting an FBX to MDL. 

### Quick Guide
* Click Check to search for a valid install of TexTools and ConsoleTools.
  * If the check fails, please use the file browser to find your TT install and select ConsoleTools.exe.
* Input the game path to the MDL you are replacing.
  * You can find this path by going to a model in TT and copying the path below the model viewport.
* Select the location of your FBX files. The menu integrates directly with the export folder and any subfolder generated by [Batch Export](https://github.com/Arrenval/Yet-Another-Addon/wiki#batch-export).
* Choose if you want to Create a new mod or Update an existing one.
* You can either convert, pack or do both at the same time. The name of each option will be based on the file’s name.

### Updating
Creating a new mod is relatively simple and just creates a mod with a single group with the info you have provided. Updating has a lot more features explained here:

[image]

When updating a mod you can either create a new group and name it whatever you want, or update an existing group.

Creating a new group lets you decide which page you want it to be on if the mod has several pages. You can select existing groups to see what their page currently is.

[image]

Updating an existing group either lets you keep its name or rename it. Beware that if you have a deduplicated modpack and two of your options share models, like Emperor’s and Smallclothes. You will need to update both individually.

