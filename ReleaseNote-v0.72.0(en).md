## [v0.72.0](https://github.com/vrm-c/UniVRM/tree/v0.72.0) (2021-04-13)

* commit: https://github.com/vrm-c/UniVRM/releases/tag/v0.72.0
* milestone: https://github.com/vrm-c/UniVRM/milestone/34?closed=1

[Full Changelog](https://github.com/vrm-c/UniVRM/compare/v0.71.0...v0.72.0)

# Major Changes

## Recommended settings: Linear Color Space

- "Recommended settings" window [\#867](https://github.com/vrm-c/UniVRM/pull/867) ([Santarh](https://github.com/Santarh))

<img width=400 src=https://user-images.githubusercontent.com/68057/114508088-f246e480-9c6e-11eb-8188-a42079b69643.jpg>

This window will pop up if the ColorSpace setting in your Unity project is not `Linear`.

## Bug Fix

- Removed `Resources` folder. https://github.com/vrm-c/UniVRM/issues/857

## T-Pose Button

<img width=400 src=https://user-images.githubusercontent.com/68057/114517305-2f17d900-9c79-11eb-9eec-03809b299fcd.jpg>

Added `Enforce T-Pose` option in the fbx humanoid setting.

<img width=500 src=https://user-images.githubusercontent.com/68057/114511732-4227aa80-9c73-11eb-84b1-4e4c80d14f34.jpg>

- T-Pose にするボタン2 [\#868](https://github.com/vrm-c/UniVRM/pull/868) ([ousttrue](https://github.com/ousttrue))

## Export Option: Divide Vertex Buffer

Before v0.72, multiple submeshes access Vertex indices in the same vertex buffer in a Mesh.  
Starting with v0.72, the vertex buffer can be divided so that each submesh can have its own vertex buffer (VRM-1 Standard).

- VertexBufferをSubMeshで分割してエクスポートするオプション [\#861](https://github.com/vrm-c/UniVRM/pull/861) ([ousttrue](https://github.com/ousttrue))

<img width=500 src=https://user-images.githubusercontent.com/68057/114509959-14d9fd00-9c71-11eb-8388-783bd65eb290.jpg>
<img width=400 src=https://user-images.githubusercontent.com/68057/114509964-160b2a00-9c71-11eb-890d-ab48d78732b4.jpg>

* Note that if this option is applied, importing the VRM model (BlendShape data contained) with the previous UniVRM versions may fail
  - BlendShapeの連結バグの修正 [\#860](https://github.com/vrm-c/UniVRM/pull/860) ([ousttrue](https://github.com/ousttrue))

# Other Changes

- vrm1 の Export インタフェースを整理 [\#866](https://github.com/vrm-c/UniVRM/pull/866) ([ousttrue](https://github.com/ousttrue))
- fix lookAtType migration [\#865](https://github.com/vrm-c/UniVRM/pull/865) ([ousttrue](https://github.com/ousttrue))
- UniVRM-0.72.0 [\#864](https://github.com/vrm-c/UniVRM/pull/864) ([ousttrue](https://github.com/ousttrue))
- GetBytesWithMime を VRMShaders に移動 [\#863](https://github.com/vrm-c/UniVRM/pull/863) ([ousttrue](https://github.com/ousttrue))
- Do not use the variadic max to avoid gc [\#862](https://github.com/vrm-c/UniVRM/pull/862) ([ousttrue](https://github.com/ousttrue))
- Feature10/vrm1 export [\#859](https://github.com/vrm-c/UniVRM/pull/859) ([ousttrue](https://github.com/ousttrue))
- Fix UPM submodule issue. [\#858](https://github.com/vrm-c/UniVRM/pull/858) ([Santarh](https://github.com/Santarh))
- asmdef をUnity-2018仕様に修正 [\#856](https://github.com/vrm-c/UniVRM/pull/856) ([ousttrue](https://github.com/ousttrue))
- Remove unused references from asmdefs in VrmShaders. [\#855](https://github.com/vrm-c/UniVRM/pull/855) ([Santarh](https://github.com/Santarh))
- Refactoring VRMShaders directory & asmdef [\#854](https://github.com/vrm-c/UniVRM/pull/854) ([Santarh](https://github.com/Santarh))
- implement MigrationVrmLookAtAndFirstPerson. fix MigrateVector3 [\#853](https://github.com/vrm-c/UniVRM/pull/853) ([ousttrue](https://github.com/ousttrue))
- Update readme [\#850](https://github.com/vrm-c/UniVRM/pull/850) ([PoChang007](https://github.com/PoChang007))
- meta, expressionAvatar, expression の extract を復旧 [\#849](https://github.com/vrm-c/UniVRM/pull/849) ([ousttrue](https://github.com/ousttrue))
- Feature/update readme [\#848](https://github.com/vrm-c/UniVRM/pull/848) ([ousttrue](https://github.com/ousttrue))
- add export test [\#841](https://github.com/vrm-c/UniVRM/pull/841) ([ousttrue](https://github.com/ousttrue))
