# PrefabがImportされるタイミングと上書きの注意

`WIP`

Assets化のフォルダに対してVRMが

* 新規に作成されたとき
* ExporterでAssets下を指定したとき(能動的Importを呼び出しあり)
* ProjectのLibraryに該当するファイルが無い時(git等でcloneしたとき)

にImportされ付随するアセット(Mesh, Texture, Material, BlendShape, Prefabなど)が上書きされます。fbxインポーターのようにMaterialとTextureを上書きしないように変更を検討中です。その場合BlendShapeも上書きしない。

