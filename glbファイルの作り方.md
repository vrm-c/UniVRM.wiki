UniVRMに含まれるUniGLTFでglbファイルを作成することが出来ます。
以下、手順を説明します。

1. 空のシーンを用意します。


2. 一番親になるemptyを原点に作成します。


3. エクスポートしたいオブジェクトをemptyの子にします。
(この例ではCubeを作成しました。Prefab等任意のオブジェクトを追加できます)

> GLTFで使うことのできるシェーダーは `Standard` と `Unlit/Color`, `Unlit/Texture`, `Unlit/Transparent`, `Unlit/Transparent Cutout`, `UniGLTF/UniUnlit` です。

![シーン](images/root_cube.png)

4. 一番親のオブジェクトを選択して、エクスポートメニューを起動します。

![メニュー](images/menu_unigltf_export.png)

5. ファイル名を選択して `glb` ファイルを書き出せば完了です。

# アニメーション
* オイラー角のキーフレームに未対応です
