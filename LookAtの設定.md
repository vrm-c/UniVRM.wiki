# 目ボーンによる視線制御
https://dwango.github.io/vrm/univrm/components/univrm_lookat/
を参照してください。

# BlendShapeによる視線制御
https://dwango.github.io/vrm/univrm/components/univrm_lookat/
を参照してください。

# TextureのUV操作による視線制御
Textureを上下左右にスライドさせることで目線を移動させる方法です。
`Unityちゃん` がこのタイプです。

> GUIが未整備でわかりにくいです🙇
https://github.com/dwango/UniVRM/issues/51

先にVRM化とマテリアル設定を済ませておいてください。

## 目のマテリアルを探す

マテリアルのインスペクタの目のテクスチャの `Tiling Offset` の設定に注目してください。
![tilling offset](images/tiline_offset.png)

`1, 1, 0, 0` になっているはずです(なっていない場合は特殊なので以降を適切に読み替えてください・・・)。

試しに、`Offset` Xの値を増減させてみてください。目が左右に動きます。Yの値では上下に動くはずです。
目的の設定が見つかったので `0` に戻して次に進みます。

## 目のテクスチャを操作するBlendShapeを作成する
BlendShapeProxyのBlendShapeAvatarをダブルクリックして設定画面に入ります。

### LookUp
`LOOKUP` を選択してください。
灰色になっている `Current Clip` ダブルクリックしてさらに設定画面に入ります。

`MaterialValueBinds` にテクスチャOffsetを操作する設定を作ります。

* `+` を押して項目を追加します
* プルダウンから先ほど探し出した目のテクスチャがセットアップされたマテリアルを探します
* 次に目のテクスチャを指すプロパティ名(`_MainTex_ST`)を選択します
* X, Y, Z, W値がそれぞれテクスチャの `Tiling X`, `Tiling Y`, `Offset X`, `Offset Y` に相当するので `1, 1, 0, 0` に設定してください
* `LookUp` な感じなるように `W` 値を操作します( `-0.2` )など

`Offset X` と `Offset Y` を別々に動かすために追加の作業を行います
* インスペクタをデバッグモードにします ![debug_mode](images/debug_mode.png)
* MaterialValuesの `Value Name` に `_MainTex_ST` と書いてあるところを探します
* `_MainTex_ST` を　`_MainTex_ST_T` に書き換えます。

### LookDown
* `_MainTex_ST_T` を設定します。

### LookLeft, LookRight
* `_MainTex_ST_S` を設定します。

## VRMLookAtBlendShapeApplyerをセットする

* VRMLookAtBoneApplyerを削除します
* VRMLookAtBlendShapeApplyerを追加します

以上で完了です。

`ToDo: スクリーンショット`