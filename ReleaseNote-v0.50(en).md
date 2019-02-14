- commit: `9db7` https://github.com/dwango/UniVRM/releases/tag/v0.50
- milestone: https://github.com/dwango/UniVRM/milestone/9?closed=1

# What's New
- [**closed**] Add specVersion field to VRM extensions [#162](https://github.com/dwango/UniVRM/pull/162)
  - A new property `specVersion` has been added to VRM. It can show which version of VRM schema is used by the VRM file.
- [**closed**] Support Assembly Definition Files [#154](https://github.com/dwango/UniVRM/pull/154)
  - The Assembly Definition File is now available in the release page. Its file name is structured as `XXX.asmdef-XXX.unitypackage`.

# Resolved Issues
- [**closed**] Fix to restore Smoothness value when setting Metallic map [#185](https://github.com/dwango/UniVRM/pull/185)
  - Fixed a bug that the Smoothness value was forcibly set to 1.0.
- [**closed**] Calculate inverseBindMatrices(Mesh.bindposes) in SkinnedMeshRenderer.… [#173](https://github.com/dwango/UniVRM/pull/173)
  - For a VRM model to be imported, if it does not have `inverseBindMatrices` in `skins`, the system will provide default matrices to make the model work normally. 
- [**closed**] Set 'ExplicitIgnorableItemLength = 0' to glTF elements to export mode… [#158](https://github.com/dwango/UniVRM/pull/158)
  - Fixed an error when exporting a non-textured model.

# Improvements
- [**closed**] Add README.url [#180](https://github.com/dwango/UniVRM/pull/180) (by @nkjzm)
- [**closed**] Divide unity packages for asmdef files [#178](https://github.com/dwango/UniVRM/pull/178)
- [**closed**] Now some fields in meta are required [#160](https://github.com/dwango/UniVRM/pull/160)
  - **Fields such as allowedUserName, violentUssageName, etc. in `meta` are required. Empty or invalid values are not allowed.**
- [**closed**] Skip AssetPostProcessor when file in StreamingAssets folder. #166 [#171](https://github.com/dwango/UniVRM/pull/171)

# Others

- [**closed**] Fix adf error [#177](https://github.com/dwango/UniVRM/pull/177)
- [**closed**] fix KeyValue [#176](https://github.com/dwango/UniVRM/pull/176)
- [**closed**] Reduce Expression.Compile [#164](https://github.com/dwango/UniVRM/pull/164)
- [**closed**] Removed Expression.Compile [#165](https://github.com/dwango/UniVRM/pull/165)
- [**closed**] Remove unused meta files for specs [#163](https://github.com/dwango/UniVRM/pull/163)
- [**closed**] Remove an unused file [#159](https://github.com/dwango/UniVRM/pull/159)
- [**closed**] Prepare a version for next release v0.50 [#155](https://github.com/dwango/UniVRM/pull/155)
- [**closed**] Fix/suppress warnings [#151](https://github.com/dwango/UniVRM/pull/151)
- [**closed**] Fix unity 5 symbol [#150](https://github.com/dwango/UniVRM/pull/150)
