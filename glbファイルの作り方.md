UniVRMに含まれるUniGLTFでglbファイルを作成することが出来ます。
以下、手順を説明します。

空のシーンを用意します。


一番親になるemptyを原点に作成します。


エクスポートしたいオブジェクトをemptyの子にします。
(この例ではCubeを作成しました。Prefab等任意のオブジェクトを追加できます)

GLBは `Standard` シェーダーと `Unlit/Color`, `Unlit/Texture`, `Unlit/Transparent`, `Unlit/Transparent Cutout`, `UniGLTF/UniUnlit` に対応しています。

![シーン](images/root_cube.png)

一番親のオブジェクトを選択して、エクスポートメニューを起動します。

![メニュー](images/menu_unigltf_export.png)

ファイル名を選択して `glb` ファイルを書き出せば完了です。

