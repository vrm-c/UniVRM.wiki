今回は、メンテナンスリリースです。  
リポジトリの構成を変更しました。加えて、typo修正や特定の処理系でビルドできない問題の解消などが含まれています。

> v0.46からの機能変更・バグフィックスはありません。

before

```
UniVRM
  + MToon(SubModule)
  + UniGLTF(SubModule)
     + DepthFirstScheduler(SubModule)
     + UniHumanoid(SubModule)
     + UniJSON(SubModule)
```

after

```
Assets/
  + VRM
    + MToon(SubModule)
    + UniGLTF(統合)
       + DepthFirstScheduler(統合)
       + UniHumanoid(統合)
       + UniJSON(統合)
```

* MToon以外のSubModuleをUniVRMリポジトリに統合しました
* 単体のUnityProjectとして使えるようになりました(変更前は、Assetsの中にcloneする必要があった)
