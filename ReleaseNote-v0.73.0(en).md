## [v0.73.0](https://github.com/vrm-c/UniVRM/tree/v0.73.0) (2021-04-21)

* commit: https://github.com/vrm-c/UniVRM/releases/tag/v0.73.0
* milestone: https://github.com/vrm-c/UniVRM/milestone/35?closed=1

[Full Changelog](https://github.com/vrm-c/UniVRM/compare/v0.72.0...v0.73.0)

# Major Changes
## Fixed "other permission url" in Meta

from `v0.59.0`
- Fix/other permission url [\#897](https://github.com/vrm-c/UniVRM/pull/897) ([ousttrue](https://github.com/ousttrue))
  * Fixed an issue where the field `other permission url` wasn't displayed in Meta

## Exporter

- Feature/tpose button [\#895](https://github.com/vrm-c/UniVRM/pull/895) ([ousttrue](https://github.com/ousttrue))
- 正規化するときにBlendShapeを使うLookAtがExportされない [\#894](https://github.com/vrm-c/UniVRM/pull/894) ([ousttrue](https://github.com/ousttrue))
- 同一のMeshとMaterialを参照しているNodeをExportする場合に、重複をチェックして同じMeshIndexを参照するように変更 [\#899](https://github.com/vrm-c/UniVRM/pull/899) ([hiroj](https://github.com/hiroj))

## Preference

- Added language localization for VRM, UniGLTF export dialog and so on. The setting can be found in `Edit - Preference` - `UniGLTF`.  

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
