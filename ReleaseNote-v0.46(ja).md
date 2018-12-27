準備中

# APIの変更

```cs
ImporterContext.Destroy(bool destroySubAssets)
```

が名前から期待される動作をしていないので `Obsolete` にして用途を明確にした関数を用意しました。

* ImporterContext.DestroyRootAndResources: runtimeインポーター向けのリソース解放
* EditorDestroyRoot: editorインポート時のprefabの元になったGameObjectをシーンから削除。旧Destroy(destroySubAssets=false)
* EditorEditorDestroyRootAndAssets: editorインポート時にエラーが発生した場合などに作ったアセットを削除する。旧Destroy(destroySubAssets=true)
