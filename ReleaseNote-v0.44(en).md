`67a6` https://github.com/dwango/UniVRM/releases/tag/v0.44

## ※Important Information※

### When the new shader is imported with UniVRM-0.43 or earlier versions
The new shader `UniGLTF/Unlit` has been added in v0.44.

【UniGLTF/Unlit】
The following parameters are not working when using the existing `Unlit` shaders:
- The multiplication of Texture and Color
- DoubleSided
- VertexColor
- Transparent with Color<br>

Now these parameters are working in `UniGLTF/Unlit`. Since these parameters are saved as the unlit of GLTF standard, they can also be processed correctly in other GLTF-compatible viewers. However, they still cannot be performed correctly in earlier versions. <br>
Please wait for the application's library to be upgraded to v0.44 or later versions and then use these parameters.
Also, if you are using UniVRM to import VRM data, please upgrade UniVRM to the latest version. <br>

### Normal Map Import / Export
Normal Map can be exported / imported correctly from v0.44. <br>
Therefore, exported models containing normals from v0.44 or later versions can only be used in applications made by v0.44 or later. <br>
Please wait until applications are upgraded to v0.44 or later and then export your model again. Sorry for any inconvenience caused. <br>

## [GLTF] Introduction of UniUnlit
We introduced the new shader `UniGLTF/Unlit`. <br>
The existing Unlit-typed shaders are unable to perform the following features: <br>

* The multiplication of Texture and Color
* DoubleSided
* VertexColor
* Transparent with Color

The settings above are functional in the new introduced shader.

## [VRM] Specification Change for Saved Information in VRM
Regarding the Unlit and Standard materials: Duplicate information is not saved in VRM.
In previous versions, the information is saved twice in `/ materials` and` / extensions / VRM / materialProperties`.
From 0.44, `Unlit` and` Standard` that can be described in GLTF is only saved in `/materials`.

Material's information that cannot be utilized by GLTF: `VRM/MToon` and `VRM/UnlitTransparentZWrite`.

## [VRM] Model Normalization
Fixed the issue that disabled GameObjects that are specified as HumanBone caused the normalization process to be failed. 
* https://github.com/dwango/UniVRM/issues/36
* https://github.com/dwango/UniVRM/issues/31

## [GLTF] Material-Related Updates: NormalMap, Etc.
* https://github.com/dwango/UniVRM/issues/17
* https://github.com/dwango/UniVRM/issues/46
* https://github.com/dwango/UniVRM/issues/39
* https://github.com/dwango/UniVRM/issues/38
* https://github.com/dwango/UniVRM/issues/36

### NormalMap asset import

```cs
textureImporter.textureType = TextureImporterType.NormalMap;
```

### NormalMap runtime import

pack

```c
fixed4 frag(v2f i) : SV_Target
{
    half4 col = tex2D(_MainTex, i.uv);
    half4 normal;
    normal.x = 1.0;
    normal.y = col.y;
    normal.z = 1.0;
    normal.w = col.x;

    return normal;
}
```

### NormalMap export

unpack

* https://github.com/ousttrue/UniGLTF/issues/29

## [GLTF] Animation-Related Updates
Update GLTF's animation support.

### Import
Animation can be loaded as Unity's legacy AnimationClip.
It supports `localPosition`, `localRotation`, `localScale`and the keyframe of BlendShape for GameObject.

### Editor Export
The `Animation` attached to the root of export target and the `localPosition`, ` localRotation`, `localScale` of `AnimationClip` (legacy or generic, non-humanoid `Animator`) can be exported. BlendShape is not supported yet.

## [MToon] Update
* https://github.com/Santarh/MToon/releases/tag/v1.5

## [GLTF] Importer Interface Organization
* https://github.com/dwango/UniVRM/wiki/Runtime-import

## [VRM] MeshRenderer
Fixed a bug that MeshRenderer specified as Auto is not rendered in first person viewpoint.
* https://github.com/dwango/UniVRM/commit/b7ab741b16c9037b12defc6a34c885953635bd7c

## [GLTF] GLB Exporter
The GLB Exporter now is working.
* https://github.com/dwango/UniVRM/wiki/glb%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9

## Sample Fix

Fixed the parts where compiling errors occurred when using `.Net 4.6`.

* [dwango/UniVRMTest#4](https://github.com/dwango/UniVRMTest/pull/4)

Now `UniVRM-RuntimeLoaderSample_b7cb-0.44_67a6.unitypackage` is updated.
