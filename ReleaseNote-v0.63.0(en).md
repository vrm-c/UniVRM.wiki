Bug fix update: [v0.63.2](https://github.com/vrm-c/UniVRM/releases/tag/v0.63.1)

## [v0.63.0](https://github.com/vrm-c/UniVRM/tree/v0.63.0) (2021-01-04)
* commit: https://github.com/vrm-c/UniVRM/releases/tag/v0.63.0
* milestone: https://github.com/vrm-c/UniVRM/milestone/25?closed=1

[Full Changelog](https://github.com/vrm-c/UniVRM/compare/v0.62.0...v0.63.0)

# Major Changes

## UniGLTF

`UniGLTF` has been separated from `Assets/VRM` folder.
Refer to https://vrm.dev/en/docs/univrm/gltf/unigltf/ for more information.

`MeshUtility` now is included in `Assets/UniGLTF` (`v0.63.1`).

- Separate unigltf [\#625](https://github.com/vrm-c/UniVRM/pull/625)
- fix unitypackage [\#648](https://github.com/vrm-c/UniVRM/pull/648)

The upm package name for `Assets/UniGLTF` is `com.vrmc.unigltf`

## import

- [Fixed GLB import error](https://github.com/vrm-c/UniVRM/issues/642) [\#644](https://github.com/vrm-c/UniVRM/pull/644)

## export dialog

Update: screenshot can only be exported as .png format (v0.63.1~)

- [Make screenshot export as png or jpg format](https://github.com/vrm-c/UniVRM/issues/639) [\#646](https://github.com/vrm-c/UniVRM/pull/646)

# Others

- version 0.63.0 [\#647](https://github.com/vrm-c/UniVRM/pull/647)
- fix version check [\#645](https://github.com/vrm-c/UniVRM/pull/645)
- gltfのAnimationImporterをインターフェース化 [\#641](https://github.com/vrm-c/UniVRM/pull/641)
