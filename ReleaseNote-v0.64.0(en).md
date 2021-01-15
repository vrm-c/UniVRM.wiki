## [v0.64.0](https://github.com/vrm-c/UniVRM/tree/v0.64.0) (2021-01-14)

* commit: https://github.com/vrm-c/UniVRM/releases/tag/v0.64.0
* milestone: https://github.com/vrm-c/UniVRM/milestone/23?closed=1

[Full Changelog](https://github.com/vrm-c/UniVRM/compare/v0.63.2...v0.64.0)

# Major Changes

## exporter
- skip empty submesh [\#665](https://github.com/vrm-c/UniVRM/pull/665)
  * Submesh without any triangle contained will not be exported
- Feature/unique joints [\#668](https://github.com/vrm-c/UniVRM/pull/668)
  * Repeated joints in `SkinnedMeshRenderer.bones` will be removed when exporting the model. The warning message with regard to repeated joints issue will be displayed in the export dialog
- fix AlphaCutoff's \(UniUnlit\) import/export [\#667](https://github.com/vrm-c/UniVRM/pull/667)

## importer

- Fix/animation import [\#674](https://github.com/vrm-c/UniVRM/pull/674)
  * Fixed import errors (animation) in `v0.63.2`
- fix tiling import [\#660](https://github.com/vrm-c/UniVRM/pull/660)
  * Fixed import errors (material's tiling) in `v0.63.2`

## VRM-1.0 (Experimental)

- fix semicolon [\#677](https://github.com/vrm-c/UniVRM/pull/677)
- MeshUtilityファイルの移動、vrm10のpackage.json [\#676](https://github.com/vrm-c/UniVRM/pull/676)
- Feature/rename menu [\#672](https://github.com/vrm-c/UniVRM/pull/672)
  * Restructured menu layout

# Others

- update MToon-3.5 [\#671](https://github.com/vrm-c/UniVRM/pull/671)
- update README.md [\#670](https://github.com/vrm-c/UniVRM/pull/670)
- Update docs [\#669](https://github.com/vrm-c/UniVRM/pull/669)
- add VRMFirstPerson.SetVisiblity [\#662](https://github.com/vrm-c/UniVRM/pull/662)
- Importerが対応するまでの簡易な方法 [\#591](https://github.com/vrm-c/UniVRM/pull/591)
