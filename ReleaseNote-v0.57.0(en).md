* commit: https://github.com/vrm-c/UniVRM/releases/tag/v0.57.0
* milestone: https://github.com/vrm-c/UniVRM/milestone/16?closed=1

[Full Changelog](https://github.com/vrm-c/UniVRM/compare/v0.56...v0.57.0)

# Major Changes

## Exporter

- [**closed**] ボーン名重複と、RootのTRSを警告に下げてエクスポートできるようにした [\#478](https://github.com/vrm-c/UniVRM/pull/478)
  * A VRM model is allowed to export if there are bones with the same name in this model. Only the warning message will be given in Export dialog. Those bones will be renamed automatically
  * A VRM model is allowed to export if Root's translation, rotation and scale are not Default values. However, those values will be lost
- [**closed**] Experimental Exporterでjsonに空の配列が含まれglTF違反になってしまうことがあるのを修正 [\#486](https://github.com/vrm-c/UniVRM/pull/486) ([saturday06](https://github.com/saturday06))
  * Fixed invalid glTF syntax regarding empty array being included in Json when `Experimental Exporter` is used
- [**closed**] 空のモーフターゲットが出力されglTF違反になってしまうことがあるのを修正 [\#487](https://github.com/vrm-c/UniVRM/pull/487) ([saturday06](https://github.com/saturday06))
  * Fixed invalid glTF syntax regarding empty morph target being exported
- [**closed**] Sparse機能(BlendShapeの容量削減)のデフォルトをオフに変更。UniVRM以外のローダーで読み込めないエラー
  * In Export dialog, `UseSparseAccessor` is defaulted to false
[\#490](https://github.com/vrm-c/UniVRM/issues/490)
[\#491](https://github.com/vrm-c/UniVRM/pull/491)

# Others

- [**closed**] UnitTestが通らなくなったのを修正 [\#495](https://github.com/vrm-c/UniVRM/pull/495)
  * fixed an issue that UnitTest failed
- [**closed**] Fix warning [\#489](https://github.com/vrm-c/UniVRM/pull/489)
- [**closed**] Fix unitypackage [\#488](https://github.com/vrm-c/UniVRM/pull/488)
- [**closed**] Add upm documentation [\#483](https://github.com/vrm-c/UniVRM/pull/483)
- [**closed**] component that has reference to self hierarchy may cause freeze editor [\#482](https://github.com/vrm-c/UniVRM/pull/482)
- [**closed**] Version番号更新ダイアログ [\#481](https://github.com/vrm-c/UniVRM/pull/481)
  * For updating UniVRM's version number
- [**closed**] 別管理になった JsonSchema を削除 [\#473](https://github.com/vrm-c/UniVRM/pull/473)
  * JsonSchema is available in https://github.com/vrm-c/vrm-specification/tree/master/specification/0.0