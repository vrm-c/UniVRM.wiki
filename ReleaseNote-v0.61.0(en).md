* commit: https://github.com/vrm-c/UniVRM/releases/tag/v0.61.0
* milestone: https://github.com/vrm-c/UniVRM/milestone/20?closed=1

[Full Changelog](https://github.com/vrm-c/UniVRM/compare/v0.60.0...v0.61.0)

# Major Changes

## Exporter

- BoneWeightの無いBlendShapeは正規化必用 [\#573](https://github.com/vrm-c/UniVRM/pull/573)
  * Normalization is required if the Mesh contains BlendShape without BoneWeight

### Vertex Color

- UniUnlitでMultiply設定の時以外に自動で頂点カラーを落とす変更 [\#569](https://github.com/vrm-c/UniVRM/pull/569)
  * Vertex Color is only effective if UniUnlit's Vertex Color Blend Mode is `Multiply`
  * Vertex Color data will not be exported if `Standard` shader or `MToon` shader is selected. `UniUnlit` shader with Vertex Color Blend Mode set as `None` will not export vertex color, neither.

### Mesh Size Information

The export mesh size can be estimated as shown in the image below. Based on your export settings, the new estimated mesh size will be reflected.

<img width=400 src=https://user-images.githubusercontent.com/68057/94888324-ab07bc00-04b3-11eb-9232-ea3bfde2d371.jpg>

## Serializer

- 生成シリアライザをデフォルトにする [\#564](https://github.com/vrm-c/UniVRM/pull/564)
  * Changed default serializer to `SerializerTypes.Generated` due to AOT compilation issue

## Runtime

- Scaleが含まれていてもSpringBoneがある程度動く [\#570](https://github.com/vrm-c/UniVRM/pull/570)
  * Make SpringBone functional to a certain extent if RootBones' scales are not default

## Others

- fix warning CS0649 [\#572](https://github.com/vrm-c/UniVRM/pull/572)
- fix warnings [\#568](https://github.com/vrm-c/UniVRM/pull/568)
- テクスチャサンプラ適用処理を ITextureLoader が持つ [\#561](https://github.com/vrm-c/UniVRM/pull/561)
  * Modified the interface of ITextureLoader to process gltf TextureSampler internally
