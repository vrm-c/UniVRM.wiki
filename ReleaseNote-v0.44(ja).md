リリース準備中。`67a6` ~~`da2a`~~

## ※大切なお知らせ※
0.44で新シェーダー`UniGLTF/Unlit` を追加しました。

`UniGLTF/Unlit` を使ったVRMデータを 0.43 以前のバージョンでロードした場合の挙動

* 未知のShaderが指定されていた場合は、GLTFとして処理する
* GLTFは `KHR_material_unlit` フラグの有無で `Standard` と `Unlit/Color, Texture, Transparent, Transparent Coutout` に振り分ける

* 0.43の以前の `Unlit` で表現できない設定
    * TextureとColorの乗算
    * DoubleSided
    * VertexColor
    * ColorでTransparent

などの場合に表示が変わってしまう。

UniVRMを用いてVRMデータをエクスポートする際は、影響をご確認の上ご利用ください
VRMデータをインポートするためにUniVRMをご利用いただいているかたは、UniVRMの更新をお願いいたします。

## [GLTF]UniUnlitの導入
新規に `UniGLTF/Unlit` を導入しました。
既存のUnlit系シェーダーでできなかった、

* TextureとColorの乗算
* DoubleSided
* VertexColor
* ColorでTransparent

を設定できます。

## [VRM] UnlitとStandardのVRMマテリアルの出力をせずにGLTFマテリアルを使うように変更


## [VRM]正規化する時にDisableのGameObjectがあると失敗する場合があるのを修正

## [GLTF]NormalMap等のマテリアル対応関連

### NormalMap asset import

```cs
textureImporter.textureType = TextureImporterType.NormalMap;
```

### NormalMap runtime import

pack

```c
fixed4 frag(v2f i) : SV_Target
{
    half4 col = tex2D(_MainTex, i.uv);
    half4 normal;
    normal.x = 1.0;
    normal.y = col.y;
    normal.z = 1.0;
    normal.w = col.x;

    return normal;
}
```

### NormalMap export

unpack

* https://github.com/ousttrue/UniGLTF/issues/29

### MetallicRoughnessOcclusion import



### MetallicRoughnessOcclusion export


## [GLTF]Animation関連
GLTFのアニメーション対応を更新しました。

### import
Unityのlegacy AnimationClipとしてロードできます。
GameObjectに対する、 `localPosition`, `localRotation`, `localScale` とBlendShapeのキーフレームに対応しています。

### editor export
エクスポート対象のルートにアタッチされた `Animation` または `Animator` のヒューマノイドではない `AnimationClip`(legacy or generic) の、`localPosition`, `localRotation`, `localScale` 
を出力できます。BlendShapeは未対応です。

## [MToon]更新
* https://github.com/Santarh/MToon/releases/tag/v1.5

## [GLTF]Importerインタフェース整理
* https://github.com/dwango/UniVRM/wiki/Runtime-import

## [VRM] Auto指定のMeshRendererが一人称視点で非表示になるのを修正
