## GLB Export Procedure

The following is the procedure for creating the glb file with UniGLTF included in UniVRM:

### 1. Create an empty scene.


### 2. Create an empty GameObject (topmost parent). No translation, rotation and scaling.

The topmost parent (root) should not be a GLTF GameObject, but a GameObject in the scene. 
Its translation, rotation and scale should be default values.

### 3. Select an object you want to export and add it to the created parent GameObject.

(In this example a Cube object is created. You can add arbitrary objects such as Prefab.)

<img src="images/root_cube.png" width=400>

### 4. Select the topmost parent GameObject and click `Export`(`UniGLTF-1.xx`->`Export`).

<img src="images/menu_unigltf_export.png" width=200>

### 5. Enter the file name and the selected GameObject can be exported as the `glb` file. 

## Notes on components to be exported 

* `MeshRenderer + MeshFilter` (Please attach them to the child other than the topmost parent)
* `SkinnedMeshRenderer` (Please attach it to the child other than the topmost parent)
* `Animation` (Please attach it to the topmost parent. For rotation, please input the keyframe of Quaternion. Translation, rotation and scaling are supported. BlendShape is not supported yet)

## Supported Shader
* `Standard`, `Unlit/Color`, `Unlit/Texture`, `Unlit/Transparent`, `Unlit/Transparent Cutout` and `UniGLTF/UniUnlit`
