`準備中`

# バグ修正

* 法線マップ、MettalicRoughnessなどのテクスチャが無変換でエクスポートされる(最後のマテリアル以外変換・コピー前をエクスポートするバグ)
* プロジェクトのカラースペースがLinearの時に、エクスポートしたテクスチャの色が変わる

# 更新

* Mtoon更新(1.6)
* Glbのブレンドシェイプアニメーション
* BlendShapeClipに2値フラグ(値を四捨五入することで中間状態にならない)を追加

* BlendShapeClipのMaterial適用ロジックを修正

v0.44: 一番最後の値で上書き
```
Base + (Target - Base) * Weight
```

v0.45: 重み付き加算
```
Base 
    + (TargetA - Base) * WeightA 
    + (TargetB - Base) * WeightB 
    + ...
```
