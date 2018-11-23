`0c49` https://github.com/dwango/UniVRM/releases/tag/v0.45

# Bug Fixes

* Textures such as Normal Map and MettalicRoughness were exported without the conversion. This was a bug that only the last material was exported correctly. The others were exported before the conversion and copy.
* Fixed an issue when specifying sRGBWrite was insufficient. This might be because sRGB was output as Linear and the texture color became dark. The Color Space was set to Linear in the Unity project (`Edit` -> `Project Settings` -> `Player` -> `Other Settings`), etc.

* Fixed BlendShapeProxy.SetValues. When multiple BlendShapeClips refer to the same BlendShape with different weights, the output value was not determined by merging all the weights but the last one.

# Update

* [Mtoon-1.7](https://github.com/Santarh/MToon/releases)

* GLB animation (BlendShape keyframe) export

* Added a binary flag in BlendShapeClip. A given value between 0 and 1 will be rounded off to 0 or 1
<img src="https://raw.githubusercontent.com/wiki/dwango/UniVRM/images/binary.png" width="200">

* Fixed BlendShapeClips that materials were applied

v0.44: the output is overwritten by the last Target in the material list
```
Base + (Target - Base) * Weight
```

v 0.45: the output is the weighted addition of multiple Targets in the material list
```
Base 
    + (TargetA - Base) * WeightA 
    + (TargetB - Base) * WeightB
    + ...
```

* Updated the Inspector of BlendShapeAvatar. The list interface is added
<img src="https://raw.githubusercontent.com/wiki/dwango/UniVRM/images/list.png" width=200>

* Updated the Inspector of BlendShapeClip
<img src="https://raw.githubusercontent.com/wiki/dwango/UniVRM/images/clip.png" width=200>

* In the BlendShape's preview image, you can click the middle mouse button and drag the mouse pointer to different locations so you can view the character model from different angles

* High speed importer