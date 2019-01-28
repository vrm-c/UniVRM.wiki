- commit: `077a` https://github.com/dwango/UniVRM/releases/tag/v0.49
- milestone: https://github.com/dwango/UniVRM/milestone/8?closed=1

# Bug fixes

- [**closed**] Fix same mesh but different material [#143](https://github.com/dwango/UniVRM/pull/143)
  - Fixed a bug that always export a mesh which references first material when some renderers which reference same mesh but different materials are exists.
- [**closed**] Add UniGLTF/UniUnlit to VRMShaders [#141](https://github.com/dwango/UniVRM/pull/141)
  - Fixed a bug that `UniGLTF/UniUnlit` which have already supported is not appended to `VRMShaders`.
- [**closed**] Fix normal maps are broken on Android(and also iOS) platforms [#139](https://github.com/dwango/UniVRM/pull/139)
  - Fixed a bug that normal maps are not interpreted correctly on Android and iOS environments.
- [**closed**] Always SkinnedMeshRenderer.updateWhenOffscreen is true for SkinnedMes… [#135](https://github.com/dwango/UniVRM/pull/135)
  - VRMFirstPerson.Setupにより生成される頭なしモデル(VRの一人称用)にデフォルトで updateWhenOffscreen=true を適用するようにしました。VRで自キャラの一部が出たり消えたりする問題の対策です。
- [**closed**] fixed BlendShapeProxy.OnDestroy [#132](https://github.com/dwango/UniVRM/pull/132)
  - BlendShapeProxyからMaterialを操作したときにOnDestroyで元に戻す処理を、EditorでMaterialアセットが見つかった時だけにしました。 ランタイムではマテリアル・デストロイ済みのエラーになる場合がありました。
- [**closed**] Fixed IFormatter.Clear that JsonFormatter.Clear dose not called. [#130](https://github.com/dwango/UniVRM/pull/130)
  - Bug fix.

# Improvements

- [**closed**] UniGLTF menu to VRM/UniGLTF. UniVRM menu to VRM/UniVRM [#131](https://github.com/dwango/UniVRM/pull/131)
  - Moved locations of `UniVRM` and `UniGLTF` to under `VRM`.
- [**closed**] Remove code using legacy VRMLookAt in exporter [#134](https://github.com/dwango/UniVRM/pull/134)
  - Deleted code because implementation of old versions were remained.
- [**closed**] Fix spec for fields which have indices, add minimum=0 for them [#129](https://github.com/dwango/UniVRM/pull/129)
  - [Internal changes] Changed not to export fields that `-1` have been exported as a value until now.
- [**closed**] Feature/fix schemas and use json schema instead of to json [#123](https://github.com/dwango/UniVRM/pull/123)
  - [内部]今まで2系統あったJSONのシリアライザを統一するための準備を行い、デフォルトで新実装を用いるようにしました。`v0.49`段階では両方選択可能ですが、次以降のバージョンで実装が統一される予定です。
- [**closed**] add execution order number (avoid order conflict with vrik) [#124](https://github.com/dwango/UniVRM/pull/124)
  - IK操作を行うようなその他コンポーネントの計算後に`VRMSpringBone`関連のコンポーネントが実行されるように、デフォルトの実行優先度を変更しました。計算順序の問題による`VRMSpringBone`の動作の違和感が発生する可能性を下げます。
- [**closed**] Feature/improve error checks for gltf [#119](https://github.com/dwango/UniVRM/pull/119)
  - Notify errors instead of ignoring when exporting unexpected values as GLTF. This makes bugs can be found earlier by not ignoring unexpected data.

# Others

- [**closed**] Added GenericCallUtility [#148](https://github.com/dwango/UniVRM/pull/148)
  - AOT対策にExpression.Compileを回避する準備を行いました。
- [**closed**] Pure C # Project for UniJSON [#147](https://github.com/dwango/UniVRM/pull/147)
  - Unityに依存していないUniJSONを通常のC#として開発するプロジェクトを追加しました。