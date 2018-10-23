# Control the Eye Gaze with the Eye Bone
Please refer to https://dwango.github.io/en/vrm/univrm/components/univrm_lookat/.

# Control the Eye Gaze with the BlendShape
Please refer to https://dwango.github.io/en/vrm/univrm/components/univrm_lookat/.

# Control the Eye Gaze with the UV Texture
A method that can move the model's eyes by sliding Texture up, down, left, or right.
`Unity chan` belongs to this type.

> Currently GUI is underprepared and hard to understand 🙇
https://github.com/dwango/UniVRM/issues/51

Please finish up VRM and material settings first.

## Search the eye material

Please search and select the eye material in the Project view. The `Tiling Offset` setting will be displayed in the Inspector window.   
![tilling offset](images/tiline_offset.png)

The values should be `1, 1, 0, 0` (if the values are different, the followings are for reference only).

Now you can try to change the values of `Offset` X and Y. X value is left or right movements for the eyes. Y value is for moving the eyes up and down.
Since we have found where the eye materials are, we set the X and Y values back to `0` and proceed to the next step.

## Create BlendShape to manipulate the eye texture
Double click the BlendShapeAvatar box in BlendShapeProxy. The BlendShapeClip interface can be shown.

### LookUp
Please select `LOOKUP`.
Double click the `Current clip` in gray and you can then see the setting interface. Another way is directly click BlendShape.LookUp in the Project window.

Create a setting for manipulating texture Offset in `MaterialValueBinds`.

* click `+` to add a setting item
* In the pulldown menu, find out the eye material we checked before (e.g. left eye, right eye)
* Next, select the property name (`_MainTex_ST`) for the eye texture
* Please set the Target Value to `1, 1, 0, 0` since the X, Y, Z and W values ​​are `Tiling X`, `Tiling Y`, `Offset X` and `Offset Y`, respectively
* Adjust and set `W` value for the model's `LookUp` (e.g. `-0.2`)

Then, we need to do additional settings to make `Offset X` and` Offset Y` move separately:
* Click the icon in the upper right of the Inspector window to switch from Normal Mode to Debug Mode ![debug_mode](images/debug_mode.png)
* Search the location where `_MainTex_ST` is put (`MaterialValues` -> `Value Name`)
* Change `_MainTex_ST` to `_MainTex_ST_T`

### LookDown
* Change `_MainTex_ST` to `_MainTex_ST_T`

### LookLeft, LookRight
* Change `_MainTex_ST` to `_MainTex_ST_S`.

## Add VRMLookAtBlendShapeApplyer in the model's Inspector window

* Remove VRMLookAtBoneApplyer
* Add VRMLookAtBlendShapeApplyer

You are all set.

`ToDo: Screenshot`