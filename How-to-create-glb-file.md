The following is the procedure for creating the glb file with UniGLTF included in UniVRM:

1. Create an empty scene.


2. Create an empty GameObject (topmost parent).


3. Select an object you want to export and add it to the created parent GameObject.
(In this example a Cube object is created. You can add arbitrary objects such as Prefab.)

> The shaders that can be used in GLTF are `Standard`, ` Unlit / Color`, `Unlit / Texture`, `Unlit / Transparent`, `Unlit / Transparent Cutout` and `UniGLTF / UniUnlit`.

![Scene](images/root_cube.png)

4. Select the topmost parent GameObject and click `Export`(`UniGLTF-1.24`->`Export`).

![Menu](images/menu_unigltf_export.png)

5. Enter the file name and the selected GameObject can be exported as the `glb` file. 
