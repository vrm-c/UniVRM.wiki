|エクスポート     |VRM/GLTFファイルに記録される内容    |GLTFアプリの見え方 |VRMインポートなど)|
|----------------|----------------------------------|------------------|------------|
|Stanard         |GLTF Material                     |〇                |Standard
|Unlit/Color     |GLTF Material + unlit拡張|〇(unlit拡張に対応していない場合Standardとして見える)|UniGLTF/UniUnlit|
|Unlit/Texture    |GLTF Material + 
|それ以外のシェーダー|VRMマテリアル + GLTF Material    |△(Standardとして見える)|Standard(0.43以前はunlit。gltfに準拠するため修正)|

GLTFのunlit拡張は、KHR_material_unlit です。