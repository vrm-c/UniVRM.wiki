# 目ボーンによる視線制御
https://dwango.github.io/vrm/univrm/components/univrm_lookat/
を参照してください。

# BlendShapeによる視線制御
https://dwango.github.io/vrm/univrm/components/univrm_lookat/
を参照してください。

# TextureのUV操作による視線制御
Textureを上下左右にスライドさせることで目線を移動させる方法です。
`Unityちゃん` がこのタイプです。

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
* 次にインスペクタの下の方のPreviewを見ながら `LookUp` な感じなるように `W` 値を操作します( `-0.2` )など
* インスペクタの上の方のスライダを動かして目の動き具合を確認できます。

### LookDown, LookLeft, LookRightも同様に設定してください

## VRMLookAtBlendShapeApplyerをセットする

* VRMLookAtBoneApplyerを削除します
* VRMLookAtBlendShapeApplyerを追加します

以上で完了です。

`ToDo: スクリーンショット`